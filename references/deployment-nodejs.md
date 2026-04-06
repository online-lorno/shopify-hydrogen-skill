# Deployment: Node.js / Express / Fly.io / Docker

When you need the full Node.js runtime — file system access, native Node modules, long-running processes, or a private infrastructure requirement — deploy Hydrogen on a Node.js server. This also covers containerized deployments via Docker and platforms like Fly.io.

## When to Use Node.js

- You need Node.js-only APIs (`fs`, `child_process`, native addons)
- Deploying to an internal/private cloud with existing Node.js infrastructure
- Using Fly.io for globally distributed VM-based deployment
- Need to run Hydrogen alongside other services in a Docker Compose setup
- Connecting to a private database or internal service from the server

## 1. Install the Node Adapter

```bash
# Uninstall the Oxygen adapter first
npm uninstall @shopify/remix-oxygen

# Install the React Router Node adapter
npm install @react-router/node
```

## 2. Update `server.js` for Node.js

```js
import { createRequestHandler } from '@react-router/node';
import { createStorefrontClient, createCartHandler, cartGetIdDefault, cartSetIdDefault } from '@shopify/hydrogen';
import { AppSession } from '~/lib/session.server.js';
import * as build from './build/server/index.js';
import express from 'express';
import { createServer } from 'node:http';

// In-memory cache for dev — replace with Redis in production!
const [cache, cartCache] = [new Map(), new Map()];

const app = express();

// Serve static assets from build/client
app.use(express.static('build/client', { maxAge: '1y', immutable: true }));

app.all('*', async (req, res, next) => {
  try {
    const request = createWebRequest(req, res);

    const { storefront } = createStorefrontClient({
      cache: createNodeCache(cache),  // see cache adapter below
      waitUntil: (p) => p,            // Node.js is stateful; no waitUntil needed
      i18n: { language: 'EN', country: 'US' },
      publicStorefrontToken: process.env.PUBLIC_STOREFRONT_API_TOKEN,
      privateStorefrontToken: process.env.PRIVATE_STOREFRONT_API_TOKEN,
      storeDomain: process.env.PUBLIC_STORE_DOMAIN,
    });

    const session = await AppSession.init(request, [process.env.SESSION_SECRET]);
    const cart = createCartHandler({
      storefront,
      getCartId: cartGetIdDefault(req.headers),
      setCartId: cartSetIdDefault(),
    });

    const handleRequest = createRequestHandler(build);
    const response = await handleRequest(request, { storefront, session, cart, env: process.env });

    sendResponse(res, response);
  } catch (err) {
    next(err);
  }
});

const port = process.env.PORT || 3000;
app.listen(port, () => console.log(`Server running on http://localhost:${port}`));
```

## 3. Node.js Cache Adapter (Production: Redis)

For production, replace the in-memory Map with Redis. Use `ioredis` or `redis` npm package:

```ts
// app/lib/redis-cache.ts
import Redis from 'ioredis';

const redis = new Redis(process.env.REDIS_URL);

export function createRedisCache(): Cache {
  return {
    async match(request: Request): Promise<Response | undefined> {
      const key = new URL(request.url).href;
      const cached = await redis.get(key);
      if (!cached) return undefined;
      const { body, headers, status } = JSON.parse(cached);
      return new Response(body, { headers: new Headers(headers), status });
    },

    async put(request: Request, response: Response): Promise<void> {
      const key = new URL(request.url).href;
      const cacheControl = response.headers.get('cache-control') ?? '';
      const maxAge = parseInt(cacheControl.match(/max-age=(\d+)/)?.[1] ?? '0');
      if (maxAge <= 0) return;

      const body = await response.text();
      const headers: Record<string, string> = {};
      response.headers.forEach((value, name) => { headers[name] = value; });
      await redis.setex(key, maxAge, JSON.stringify({ body, headers, status: response.status }));
    },

    async delete(request: Request): Promise<boolean> {
      await redis.del(new URL(request.url).href);
      return true;
    },
  };
}
```

## 4. Update `package.json` Scripts

```json
{
  "scripts": {
    "build": "react-router build",
    "start": "node server.js",
    "dev": "node --watch server.js"
  }
}
```

## 5. Update `vite.config.ts`

Remove the `oxygen()` plugin:

```ts
import { defineConfig } from 'vite';
import { hydrogen } from '@shopify/hydrogen/vite';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [
    hydrogen(),
    // No oxygen() plugin — we're targeting Node.js
    tsconfigPaths(),
  ],
});
```

---

## Fly.io Deployment

Fly.io runs Docker containers at the edge (multiple regions). Ideal for Hydrogen when you need full Node.js.

### 1. Install Fly CLI

```bash
curl -L https://fly.io/install.sh | sh
fly auth login
```

### 2. Initialize Fly App

```bash
fly launch --name my-hydrogen-store --region iad
```

This creates a `fly.toml` and optionally a `Dockerfile`.

### 3. `fly.toml`

```toml
app = "my-hydrogen-store"
primary_region = "iad"

[build]
  dockerfile = "Dockerfile"

[env]
  PORT = "3000"
  NODE_ENV = "production"
  PUBLIC_STORE_DOMAIN = "your-store.myshopify.com"
  PUBLIC_STOREFRONT_API_TOKEN = "your-public-token"

[http_service]
  internal_port = 3000
  force_https = true
  auto_stop_machines = "stop"
  auto_start_machines = true
  min_machines_running = 1

[[vm]]
  memory = "512mb"
  cpu_kind = "shared"
  cpus = 1
```

### 4. Set Secrets on Fly

```bash
fly secrets set PRIVATE_STOREFRONT_API_TOKEN="your-private-token"
fly secrets set SESSION_SECRET="your-session-secret"
fly secrets set REDIS_URL="redis://your-redis-url:6379"
```

### 5. Deploy

```bash
fly deploy
```

### 6. Scaling Across Regions

```bash
# Add a region for lower latency
fly regions add lhr sin  # London, Singapore

# Scale to more machines
fly scale count 2 --region iad
```

### Fly.io CI/CD with GitHub Actions

```yaml
# .github/workflows/fly.yml
name: Deploy to Fly.io

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: superfly/flyctl-actions/setup-flyctl@master
      - run: flyctl deploy --remote-only
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

---

## Docker

### `Dockerfile`

```dockerfile
FROM node:20-alpine AS base

# Install dependencies
FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# Build stage
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Production image
FROM base AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV PORT=3000

COPY --from=builder /app/build ./build
COPY --from=builder /app/public ./public
COPY --from=deps /app/node_modules ./node_modules
COPY package.json ./
COPY server.js ./

EXPOSE 3000
CMD ["node", "server.js"]
```

### Docker Compose (with Redis)

```yaml
# docker-compose.yml
version: '3.9'

services:
  hydrogen:
    build: .
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
      PUBLIC_STORE_DOMAIN: your-store.myshopify.com
      PUBLIC_STOREFRONT_API_TOKEN: your-public-token
      PRIVATE_STOREFRONT_API_TOKEN: your-private-token
      SESSION_SECRET: your-session-secret
      REDIS_URL: redis://redis:6379
    depends_on:
      - redis
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data
    restart: unless-stopped

volumes:
  redis_data:
```

```bash
docker compose up -d
docker compose logs -f hydrogen
```

---

## Production Checklist for Node.js Deployments

- Replace in-memory cache with Redis (`createRedisCache` above)
- Set `NODE_ENV=production` to enable production React error handling
- Add a process manager (PM2) or use Fly.io's built-in health checks
- Configure `HTTPS` — use a reverse proxy (nginx, Caddy) or platform-provided TLS
- Set `trust proxy` in Express if behind a load balancer: `app.set('trust proxy', 1)`
- Add health check endpoint for load balancer:
  ```js
  app.get('/healthz', (req, res) => res.json({ status: 'ok' }));
  ```
- Use structured logging (`winston`, `pino`) — not `console.log`
- Send errors to Sentry/Datadog in your Express error handler
