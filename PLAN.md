# URL Shortener System — Production Design Plan

## Table of Contents
1. [Traffic & Capacity Planning](#1-traffic--capacity-planning)
2. [URL Shortener Core Design](#2-url-shortener-core-design)
3. [Architecture Design](#3-architecture-design)
4. [Redis Caching Strategy](#4-redis-caching-strategy)
5. [Database Design (MongoDB)](#5-database-design-mongodb)
6. [FastAPI Backend Design](#6-fastapi-backend-design)
7. [API Design](#7-api-design)
8. [Frontend Design (Vite + React)](#8-frontend-design-vite--react)
9. [Infrastructure & Deployment](#9-infrastructure--deployment)
10. [Scaling Strategy](#10-scaling-strategy)
11. [Design Patterns](#11-design-patterns)
12. [Cost Optimization](#12-cost-optimization)
13. [Final Recommended Architecture](#13-final-recommended-architecture)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Frontend | Vite + React |
| Database | MongoDB |
| Cache | Redis |
| Reverse Proxy | Nginx |
| Deployment | Docker Compose (scalable to cloud) |

---

## 1. Traffic & Capacity Planning

### Base Calculations

```
Average RPS:        50 req/s
Peak 3x:           150 req/s
Peak 5x:           250 req/s

Daily requests:    50 × 86,400 = 4,320,000 req/day (~4.3M)
Monthly:           ~130M requests
```

### Read vs Write Ratio

```
Writes (new short URLs):  ~2% of traffic  → ~1 write/s avg
Reads (redirects):        ~98% of traffic → ~49 reads/s avg

At peak 5x:
  Writes: ~5/s
  Reads:  ~245/s
```

### Storage Estimation

```
Per URL document (MongoDB):
  short_code:     7 bytes
  original_url:   ~100 bytes avg
  created_at:     8 bytes
  expires_at:     8 bytes
  click_count:    8 bytes
  user_agent:     ~50 bytes
  ip/country:     ~20 bytes
  padding/BSON:   ~50 bytes
  ─────────────────────────
  Total:          ~250 bytes

Daily new URLs:
  1 write/s × 86,400 = ~86,400 URLs/day
  86,400 × 250 bytes = ~21.6 MB/day

With TTL = 1 day → steady-state DB size ~21-25 MB
1 year without cleanup → ~7.9 GB (trivially small)
```

### Redis Memory Estimation

```
Cache entry:
  Key:   "short:url:abc1234" → ~20 bytes
  Value: original URL        → ~100 bytes avg
  Redis overhead per key:    ~60 bytes
  Total per entry:           ~180 bytes

Active URLs (86,400 with 1-day TTL):
  86,400 × 180 bytes = ~15.5 MB
  With 20% buffer:    ~19 MB

Conclusion: 25MB Redis instance handles this comfortably.
```

### Cache Hit Ratio

```
Assumption: 80/20 rule — 20% of URLs get 80% of traffic
Target cache hit ratio: 85-90%

At 49 reads/s:
  Cache hits:   ~42/s  (Redis, ~1-2ms)
  Cache misses: ~7/s   (MongoDB, ~10-20ms)
```

### Redirect Latency Budget

```
Target p99 redirect latency: < 50ms

Cache hit path:
  Network (client → Nginx):     5ms
  Nginx routing:                1ms
  FastAPI processing:           2ms
  Redis lookup:                 1-2ms
  Total:                        ~10ms ✓

Cache miss path adds:
  MongoDB query:                10-15ms
  Cache write-back:             1ms
  Total:                        ~25ms ✓
```

### Expected Bottlenecks by Scale

```
500 RPS:   Single FastAPI process CPU-bound → add workers/replicas
2000 RPS:  MongoDB single node read IOPS → add read replica
5000 RPS:  Redis single instance memory/throughput → Redis cluster
10000 RPS: Nginx single node → multiple Nginx + upstream LB
```

---

## 2. URL Shortener Core Design

### Short Code Generation — Three Approaches

**Option A: Sequential ID + Base62**
```
Auto-increment ID → encode to Base62
Base62 charset: [0-9][a-z][A-Z]
7 chars = 62^7 = 3.5 trillion unique URLs
Pros: No collisions, predictable, fast
Cons: Sequential = guessable (security concern), needs central counter
```

**Option B: Hashing (MD5/SHA256 truncated)**
```
MD5(original_url) → take first 7 chars → Base62 encode
Pros: Deterministic (same URL = same code), no DB lookup for dedup
Cons: Collision probability increases with scale
```

**Option C: Random string (RECOMMENDED for 50 RPS)**
```python
import secrets, string

CHARSET = string.ascii_letters + string.digits  # Base62
CODE_LENGTH = 7

def generate_short_code() -> str:
    return ''.join(secrets.choice(CHARSET) for _ in range(CODE_LENGTH))
```
```
Pros: Simple, unpredictable, secure
Cons: Must check DB for collision (rare: ~0.000000002% at this scale)
```

### Collision Handling

```python
async def create_short_code(db, original_url: str, custom: str = None) -> str:
    if custom:
        if await db.urls.find_one({"short_code": custom}):
            raise ConflictError("Alias already taken")
        return custom

    for _ in range(5):  # max 5 attempts
        code = generate_short_code()
        if not await db.urls.find_one({"short_code": code}):
            return code

    raise ServerError("Could not generate unique code")
```

### URL Validation

```python
from urllib.parse import urlparse

def validate_url(url: str) -> bool:
    try:
        result = urlparse(url)
        return result.scheme in ("http", "https") and bool(result.netloc)
    except:
        return False
```

- Enforce max length: 2048 chars
- Optionally block known malicious domains

---

## 3. Architecture Design

### ASCII Architecture Diagram

```
                    ┌─────────────────────────────────────────┐
                    │              CLIENT BROWSER              │
                    └──────────────────┬──────────────────────┘
                                       │ HTTPS
                    ┌──────────────────▼──────────────────────┐
                    │           NGINX (Reverse Proxy)          │
                    │     - SSL termination                    │
                    │     - Rate limiting                      │
                    │     - Static file serving (React build)  │
                    │     - Upstream load balancing            │
                    └──────┬───────────────────────┬──────────┘
                           │                       │
           ┌───────────────▼──────┐   ┌────────────▼─────────────┐
           │  FastAPI Instance 1  │   │  FastAPI Instance 2       │
           │  (uvicorn workers)   │   │  (uvicorn workers)        │
           └───────────┬──────────┘   └────────────┬─────────────┘
                       │                           │
                       └─────────────┬─────────────┘
                                     │
                ┌────────────────────▼────────────────────┐
                │              REDIS CACHE                 │
                │   short:url:{code} → original_url        │
                │   TTL = 86400s (1 day)                   │
                │   LRU eviction policy                    │
                └────────────────────┬────────────────────┘
                                     │ cache miss only
                ┌────────────────────▼────────────────────┐
                │              MONGODB                     │
                │   urls collection (TTL index)            │
                │   analytics collection                   │
                │   Indexes on short_code                  │
                └─────────────────────────────────────────┘
```

### Request Flows

**1. URL Creation**
```
POST /api/v1/shorten
  → Nginx → FastAPI
  → Validate URL
  → Generate short_code
  → Check Redis (custom alias conflict)
  → Write to MongoDB (expires_at = now + 1 day)
  → Write to Redis (TTL = 86400s)
  → Return short URL
```

**2. Redirect — Cache Hit**
```
GET /{shortCode}
  → Nginx → FastAPI
  → Redis GET short:url:{code}  ← HIT
  → Log analytics (background task, non-blocking)
  → Return HTTP 302 redirect
  Total: ~10ms
```

**3. Redirect — Cache Miss**
```
GET /{shortCode}
  → Nginx → FastAPI
  → Redis GET short:url:{code}  ← MISS
  → MongoDB find_one({short_code: code})
  → If not found or expired → 404/410
  → Redis SET short:url:{code} EX {remaining_ttl}
  → Log analytics (background task)
  → Return HTTP 302 redirect
  Total: ~25ms
```

**4. Analytics Logging (Background Task)**
```
FastAPI BackgroundTask (non-blocking):
  → Parse User-Agent (device/browser)
  → Extract IP → GeoIP lookup (optional)
  → MongoDB insert into analytics collection
  → Increment click_count via $inc
```

---

## 4. Redis Caching Strategy

### Cache-Aside Pattern

Application owns cache management. Redis is never the source of truth — MongoDB is.

```
Read:
  1. Check Redis
  2. Hit  → return immediately
  3. Miss → read MongoDB → write to Redis → return

Write:
  1. Write to MongoDB first
  2. Write to Redis (or invalidate existing key)
```

### Key Strategy

```
Pattern:  short:url:{shortCode}
Example:  short:url:aB3kR9z
Value:    plain string — "https://www.example.com/path?q=1"

Why plain string (not JSON)?
  - Redirects only need the URL
  - Smaller memory footprint
  - Faster serialization/deserialization
```

### TTL Strategy

```python
# On URL creation — full TTL
await redis.set(f"short:url:{code}", original_url, ex=86400)

# On cache miss repopulation — use REMAINING TTL, not full 86400
remaining_ttl = int((url_doc.expires_at - datetime.utcnow()).total_seconds())
if remaining_ttl > 0:
    await redis.set(f"short:url:{code}", original_url, ex=remaining_ttl)
# If remaining_ttl <= 0 → serve 410 Gone, do NOT cache
```

### Eviction Policy

```
maxmemory-policy: allkeys-lru

Why LRU over LFU?
  - URL access is time-based (new URLs get burst traffic, then die)
  - LRU naturally evicts old stale URLs
  - LFU keeps "historically popular" URLs even if now dead
  - At 50 RPS with ~19MB needed, eviction rarely triggers anyway
```

### What to Cache vs Not Cache

```
CACHE ✓:
  - short_code → original_url (core redirect path)
  - Custom alias → original_url

DO NOT CACHE ✗:
  - Analytics data (write-heavy, always fresh from DB)
  - Full URL documents (wasteful, only URL string needed)
  - 404 results (negative caching adds complexity, not worth it at 50 RPS)
  - Click counts (real-time accuracy matters)
```

### Cache Warming (Optional at 50 RPS)

```python
async def warm_cache():
    recent = await db.urls.find(
        {"expires_at": {"$gt": datetime.utcnow()}},
        sort=[("created_at", -1)],
        limit=1000
    ).to_list(1000)

    pipe = redis.pipeline()
    for doc in recent:
        ttl = int((doc["expires_at"] - datetime.utcnow()).total_seconds())
        if ttl > 0:
            pipe.set(f"short:url:{doc['short_code']}", doc["original_url"], ex=ttl)
    await pipe.execute()
```

---

## 5. Database Design (MongoDB)

### URLs Collection Schema

```javascript
{
  _id: ObjectId,
  short_code: "aB3kR9z",        // indexed, unique
  original_url: "https://...",  // destination URL
  created_at: ISODate,
  expires_at: ISODate,          // TTL index on this field
  click_count: 0,               // incremented via $inc
  is_custom: false,             // custom alias flag
  created_by_ip: "1.2.3.4"     // optional, abuse detection
}
```

### Analytics Collection Schema

```javascript
{
  _id: ObjectId,
  short_code: "aB3kR9z",       // indexed
  clicked_at: ISODate,         // indexed
  ip_address: "1.2.3.4",
  country: "US",               // from GeoIP
  device: "mobile",            // parsed from User-Agent
  browser: "Chrome",
  referrer: "https://twitter.com"
}
```

### Indexing Strategy

```javascript
// urls collection
db.urls.createIndex({ "short_code": 1 }, { unique: true })
db.urls.createIndex({ "expires_at": 1 }, { expireAfterSeconds: 0 })
// MongoDB TTL index — auto-deletes expired documents

// analytics collection
db.analytics.createIndex({ "short_code": 1 })
db.analytics.createIndex({ "clicked_at": 1 })
db.analytics.createIndex({ "short_code": 1, "clicked_at": -1 })  // compound for dashboard
```

### Design Decisions

```
- Separate analytics collection (not embedded) — click events grow unboundedly
- No $lookup in hot redirect path
- MongoDB TTL index handles expiry automatically (no cron job needed)
- $inc for click_count is atomic and fast
- Read replicas: NOT needed at 50 RPS
- Sharding: NOT needed (overkill by 100x at this scale)
```

---

## 6. FastAPI Backend Design

### Folder Structure

```
backend/
├── app/
│   ├── main.py                  # FastAPI app init, middleware, routers
│   ├── config.py                # Settings via pydantic-settings
│   ├── dependencies.py          # DI: get_db, get_redis, get_settings
│   │
│   ├── api/
│   │   └── v1/
│   │       ├── router.py        # include all v1 routers
│   │       ├── shorten.py       # POST /shorten
│   │       ├── redirect.py      # GET /{shortCode}
│   │       └── analytics.py     # GET /analytics/{shortCode}
│   │
│   ├── services/
│   │   ├── url_service.py       # business logic
│   │   └── analytics_service.py
│   │
│   ├── repositories/
│   │   ├── url_repository.py    # MongoDB operations
│   │   └── analytics_repository.py
│   │
│   ├── models/
│   │   ├── url.py               # Pydantic models (request/response)
│   │   └── analytics.py
│   │
│   ├── core/
│   │   ├── cache.py             # Redis client + helpers
│   │   ├── database.py          # MongoDB client
│   │   ├── rate_limit.py        # slowapi rate limiter
│   │   └── exceptions.py        # custom exceptions + handlers
│   │
│   └── utils/
│       ├── shortcode.py         # code generation
│       └── url_validator.py
│
├── Dockerfile
├── requirements.txt
└── .env
```

### Config (pydantic-settings)

```python
# app/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    mongodb_url: str
    redis_url: str
    base_url: str = "http://localhost:8000"
    code_length: int = 7
    ttl_seconds: int = 86400

    class Config:
        env_file = ".env"
```

### Dependency Injection

```python
# app/dependencies.py
from functools import lru_cache
from motor.motor_asyncio import AsyncIOMotorClient
import redis.asyncio as aioredis

@lru_cache
def get_settings() -> Settings:
    return Settings()

async def get_db():
    client = AsyncIOMotorClient(get_settings().mongodb_url)
    return client.urlshortener

async def get_redis():
    return await aioredis.from_url(get_settings().redis_url, decode_responses=True)
```

### Service Layer

```python
# app/services/url_service.py
class URLService:
    def __init__(self, url_repo: URLRepository, cache: RedisCache):
        self.url_repo = url_repo
        self.cache = cache

    async def create_short_url(self, original_url: str, custom_code: str = None):
        validate_url(original_url)
        code = custom_code or await self._generate_unique_code()
        doc = await self.url_repo.create(code, original_url)
        await self.cache.set_url(code, original_url, ttl=settings.ttl_seconds)
        return doc

    async def resolve_url(self, short_code: str) -> str:
        cached = await self.cache.get_url(short_code)
        if cached:
            return cached

        doc = await self.url_repo.find_by_code(short_code)
        if not doc or doc.expires_at < datetime.utcnow():
            raise URLNotFoundError(short_code)

        remaining = int((doc.expires_at - datetime.utcnow()).total_seconds())
        await self.cache.set_url(short_code, doc.original_url, ttl=remaining)
        return doc.original_url
```

### Background Analytics (Non-blocking)

```python
# app/api/v1/redirect.py
@router.get("/{short_code}")
async def redirect(
    short_code: str,
    request: Request,
    background_tasks: BackgroundTasks,
    url_service: URLService = Depends(get_url_service),
    analytics_service: AnalyticsService = Depends(get_analytics_service),
):
    original_url = await url_service.resolve_url(short_code)

    # Fire-and-forget — response returns immediately
    background_tasks.add_task(
        analytics_service.record_click,
        short_code=short_code,
        ip=request.client.host,
        user_agent=request.headers.get("user-agent"),
    )

    return RedirectResponse(url=original_url, status_code=302)
```

### Rate Limiting

```python
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address)

@router.post("/shorten")
@limiter.limit("10/minute")  # 10 URL creations per minute per IP
async def shorten_url(request: Request, ...):
    ...
```

---

## 7. API Design

### POST /api/v1/shorten

```json
// Request
{
  "url": "https://www.example.com/very/long/path",
  "custom_code": "mylink"
}

// Response 201
{
  "short_code": "mylink",
  "short_url": "https://short.ly/mylink",
  "original_url": "https://www.example.com/very/long/path",
  "expires_at": "2026-05-18T12:00:00Z",
  "created_at": "2026-05-17T12:00:00Z"
}

// Error 409 — alias taken
{ "error": "ALIAS_TAKEN", "message": "Custom alias already in use" }

// Error 422 — invalid URL
{ "error": "INVALID_URL", "message": "URL must start with http:// or https://" }
```

### GET /{shortCode}

```
Success:   HTTP 302  Location: https://original-url.com
Not found: HTTP 404
Expired:   HTTP 410 Gone
```

### GET /api/v1/analytics/{shortCode}

```json
// Response 200
{
  "short_code": "aB3kR9z",
  "original_url": "https://...",
  "total_clicks": 1423,
  "created_at": "2026-05-17T12:00:00Z",
  "expires_at": "2026-05-18T12:00:00Z",
  "clicks_by_country": { "US": 800, "IN": 300, "UK": 200 },
  "clicks_by_device": { "mobile": 900, "desktop": 523 }
}
```

### DELETE /api/v1/url/{shortCode}

```
Response: 204 No Content
Side effect: Invalidates Redis cache key
```

---

## 8. Frontend Design (Vite + React)

### Folder Structure

```
frontend/
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   │
│   ├── pages/
│   │   ├── Home.tsx             # URL shortener form
│   │   ├── Analytics.tsx        # Analytics dashboard
│   │   └── NotFound.tsx
│   │
│   ├── components/
│   │   ├── ShortenForm.tsx
│   │   ├── ResultCard.tsx
│   │   ├── AnalyticsChart.tsx
│   │   └── ErrorBoundary.tsx
│   │
│   ├── api/
│   │   ├── client.ts            # axios instance + interceptors
│   │   ├── urls.ts              # URL API calls
│   │   └── analytics.ts        # analytics API calls
│   │
│   ├── hooks/
│   │   ├── useShortenUrl.ts     # TanStack Query mutation
│   │   └── useAnalytics.ts     # TanStack Query query
│   │
│   └── types/
│       └── index.ts
│
├── index.html
├── vite.config.ts
└── package.json
```

### API Layer

```typescript
// src/api/client.ts
import axios from 'axios'

export const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10000,
})

apiClient.interceptors.response.use(
  (res) => res,
  (err) => Promise.reject(err.response?.data ?? err)
)
```

```typescript
// src/hooks/useShortenUrl.ts
import { useMutation } from '@tanstack/react-query'
import { apiClient } from '../api/client'

export const useShortenUrl = () =>
  useMutation({
    mutationFn: (data: { url: string; custom_code?: string }) =>
      apiClient.post('/api/v1/shorten', data).then((r) => r.data),
  })
```

### Form Validation (react-hook-form + zod)

```typescript
const schema = z.object({
  url: z.string().url("Must be a valid URL"),
  custom_code: z
    .string()
    .regex(/^[a-zA-Z0-9_-]{3,20}$/, "3-20 alphanumeric chars")
    .optional()
    .or(z.literal('')),
})
```

### State Management Decision

```
No Redux/Zustand needed at this scale.
TanStack Query → server state (API data, caching, loading/error)
React useState  → local form state
That's it. Keep it simple.
```

---

## 9. Infrastructure & Deployment

### A. Free Tier (Student Portfolio)

```
Frontend:  Vercel (free) — React build + CDN included
Backend:   Render (free tier) — FastAPI + uvicorn
Database:  MongoDB Atlas M0 (free, 512MB)
Redis:     Upstash Redis (free, 10k commands/day)

Total cost: $0/month

Limitations:
  - Render free tier sleeps after 15min inactivity (cold start ~30s)
  - Upstash free tier has daily command limits
  - Fine for portfolio/demo
  - Add custom domain ($10/year) for resume credibility
```

### B. Production Docker Setup

```yaml
# docker-compose.yml
version: '3.8'
services:
  nginx:
    image: nginx:alpine
    ports: ["80:80", "443:443"]
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./frontend/dist:/usr/share/nginx/html
    depends_on: [api1, api2]

  api1:
    build: ./backend
    environment:
      - MONGODB_URL=mongodb://mongo:27017/urlshortener
      - REDIS_URL=redis://redis:6379
    depends_on: [mongo, redis]

  api2:
    build: ./backend
    environment:
      - MONGODB_URL=mongodb://mongo:27017/urlshortener
      - REDIS_URL=redis://redis:6379
    depends_on: [mongo, redis]

  redis:
    image: redis:7-alpine
    command: redis-server --maxmemory 50mb --maxmemory-policy allkeys-lru
    volumes: [redis_data:/data]

  mongo:
    image: mongo:7
    volumes: [mongo_data:/data/db]

volumes:
  redis_data:
  mongo_data:
```

### Nginx Config

```nginx
upstream fastapi_backend {
    least_conn;
    server api1:8000;
    server api2:8000;
}

server {
    listen 80;

    # Serve React frontend
    location / {
        root /usr/share/nginx/html;
        try_files $uri $uri/ /index.html;
    }

    # Proxy API calls
    location /api/ {
        proxy_pass http://fastapi_backend;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Redirect endpoint (performance critical)
    location ~* ^/[a-zA-Z0-9]{5,10}$ {
        proxy_pass http://fastapi_backend;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## 10. Scaling Strategy

| Scale | Architecture Changes | Est. Cost |
|---|---|---|
| 50 RPS | 1 FastAPI instance, single Redis, single MongoDB, 1 Nginx | $6/mo |
| 500 RPS | 2-3 FastAPI instances, Redis upgrade, MongoDB still single | $20-40/mo |
| 2000 RPS | 4-6 FastAPI instances, MongoDB read replica | $80-150/mo |
| 5000 RPS | 8-10 FastAPI instances, Redis Cluster (3 nodes), MongoDB Replica Set | $300-500/mo |
| 10000+ RPS | Kafka for analytics, MongoDB sharding, CDN edge caching | $1000+/mo |

### When to Introduce Each Technology

| Technology | Introduce At |
|---|---|
| Read replicas | ~2000 RPS or analytics queries slow down |
| Redis Cluster | ~5000 RPS or Redis memory > 80% |
| Message Queue (Kafka) | ~5000 RPS or analytics writes cause latency |
| MongoDB Sharding | ~50,000+ URLs/day sustained |
| CDN | When geo-latency matters or static assets are heavy |

---

## 11. Design Patterns

### Cache-Aside
Application manages cache explicitly. Redis is a performance layer, not source of truth.
Chosen because URL data has clear TTL and simple key structure. Write-through would add unnecessary complexity.

### Repository Pattern
`URLRepository` abstracts all MongoDB operations. Services never touch the DB driver directly.
Benefit: swap MongoDB for PostgreSQL without touching business logic.

### Service Layer
`URLService` owns all business rules (validation, code generation, TTL logic).
API handlers are thin — parse HTTP, call service, return response. No business logic in route handlers.

### Dependency Injection
FastAPI's `Depends()` injects DB/Redis/Settings.
Benefit: inject mock repositories in tests trivially.

### CQRS (Light)
Redirect reads and analytics writes are separated.
Read path (Redis → MongoDB) optimized for speed.
Write path (analytics) is async background tasks.
Not full CQRS with separate models, but read/write concern separation is real.

### Event-Driven Analytics
Click events are fire-and-forget background tasks.
Redirect response doesn't wait for analytics to write.
Keeps p99 latency low even if MongoDB is momentarily slow.

---

## 12. Cost Optimization

### Student/Portfolio ($0/month)
```
Vercel + Render free + Atlas M0 + Upstash free
Looks production-grade, costs nothing
Add custom domain ($10/year) for resume credibility
```

### Cheapest Real Production ($6-12/month)
```
DigitalOcean $6 Droplet (1 vCPU, 1GB RAM):
  - Docker Compose: Nginx + 2 FastAPI workers + Redis + MongoDB
  - All on one machine
  - Handles 50-200 RPS comfortably
  - Add $4/mo managed MongoDB Atlas M2 for reliability
```

### Resume-Worthy Setup (~$20/month)
```
DigitalOcean $12 Droplet (2 vCPU, 2GB RAM) for app + Redis
MongoDB Atlas M2 ($9/mo) for managed DB with backups
Cloudflare free tier for DNS + DDoS protection + SSL
Total: ~$21/mo — looks like a real production system
```

---

## 13. Final Recommended Architecture

### For 50 RPS (Current Goal)

```
Single $6-12 VPS running Docker Compose:
  - Nginx (SSL termination, static serving, load balancing)
  - 2× FastAPI instances (uvicorn, 2 workers each)
  - Redis 7 (50MB, allkeys-lru)
  - MongoDB 7 (TTL indexes, analytics collection)

Frontend: Vercel (free CDN, zero config)
Domain: Cloudflare (free SSL, DDoS protection)

Why this works:
  - 85-90% cache hit ratio → most requests never touch MongoDB
  - p99 redirect latency < 15ms (cache hit path)
  - Zero operational complexity
  - Scales to 500 RPS by just adding FastAPI replicas
  - Total cost: $6-12/month
```

### Architecture Decision Summary

```
✓ Random Base62 short codes (secure, simple, collision-safe at this scale)
✓ Cache-aside with Redis (read-heavy optimization)
✓ MongoDB TTL indexes (automatic expiry, no cron jobs)
✓ Background tasks for analytics (non-blocking redirect path)
✓ Repository + Service pattern (testable, maintainable)
✓ Nginx as single entry point (SSL, routing, load balancing)
✓ Docker Compose (reproducible, portable, easy to scale)

✗ No Kafka/RabbitMQ (overkill at 50 RPS)
✗ No MongoDB sharding (overkill at this data volume)
✗ No Redis Cluster (19MB fits in single node easily)
✗ No separate CDN (Cloudflare free tier is sufficient)
✗ No CQRS (adds complexity without benefit at this scale)
```

---

*Design by: Senior Software Engineer + Staff-Level System Design*
*Target: 50 RPS production-ready, scalable to 5000+ RPS*
*Stack: FastAPI + React + MongoDB + Redis + Nginx*
