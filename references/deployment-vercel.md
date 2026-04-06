# Deployment: Vercel

Vercel supports Hydrogen via Edge Functions or Serverless Functions. Because Vercel's runtime differs from Oxygen's workerd, you need a cache adapter and some entry point adjustments. The tradeoff: access to Vercel's ecosystem (preview URLs, ISR, Analytics, DX) at the cost of additional configuration.

## When to Use Vercel

- Your team is already on Vercel (other Next.js/Remix apps)
- You want Vercel's pull-request preview URLs and deployment pipeline
- You need Vercel-specific integrations (Edge Config, Vercel KV, Vercel Analytics)

## Prerequisites

- Hydrogen `2025-01+` (React Router v7 based)
- Vercel account with a project linked to your repo

## 1. Install Vercel Adapter Dependencies

```bash
npm install @vercel/react-router
npm install -D vercel
```

## 2. Update `vite.config.ts`

Replace the default oxygen plugin with the Vercel plugin:

```ts
import { defineConfig } from 'vite';
import { hydrogen } from '@shopify/hydrogen/vite';
import { vercelPreset } from '@vercel/react-router/vite';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [
    hydrogen(),
    vercelPreset(), // replaces oxygen() for Vercel target
    tsconfigPaths(),
  ],
});
```

## 3. Update `react-router.config.ts`

```ts
import type { Config } from '@react-router/dev/config';
import { vercelPreset } from '@vercel/react-router/vite';

export default {
  presets: [vercelPreset()],
} satisfies Config;
```

## 4. Configure `vercel.json`

```json
{
  "framework": null,
  "buildCommand": "npm run build",
  "outputDirectory": ".vercel/output",
  "installCommand": "npm install",
  "regions": ["iad1"]
}
```

## 5. Implement a Cache Adapter (Required)

Oxygen's built-in cache is not available on Vercel. You must provide an alternative. Upstash Redis (serverless Redis) is the recommended solution — it works in both Edge and Serverless runtimes.

```bash
npm install @upstash/redis
```

```ts
// app/lib/upstash-cache.ts
import { Redis } from '@upstash/redis';

export function createUpstashCache(redis: Redis): Cache {
  return {
    async match(request: Request): Promise<Response | undefined> {
      const key = new URL(request.url).pathname + new URL(request.url).search;
      const cached = await redis.get<string>(key);
      if (!cached) return undefined;
      const { body, headers, status } = JSON.parse(cached);
      return new Response(body, { headers, status });
    },

    async put(request: Request, response: Response): Promise<void> {
      const key = new URL(request.url).pathname + new URL(request.url).search;
      const cacheControl = response.headers.get('cache-control') ?? '';
      const maxAge = parseInt(cacheControl.match(/max-age=(\d+)/)?.[1] ?? '0');
      if (maxAge <= 0) return;

      const body = await response.text();
      const headers = Object.fromEntries(response.headers.entries());
      await redis.set(key, JSON.stringify({ body, headers, status: response.status }), { ex: maxAge });
    },

    async delete(request: Request): Promise<boolean> {
      const key = new URL(request.url).pathname + new URL(request.url).search;
      await redis.del(key);
      return true;
    },
  };
}
```

In `server.js`:
```js
import { Redis } from '@upstash/redis';
import { createUpstashCache } from '~/lib/upstash-cache';

const redis = new Redis({
  url: env.UPSTASH_REDIS_REST_URL,
  token: env.UPSTASH_REDIS_REST_TOKEN,
});

const cache = createUpstashCache(redis);
const hydrogenContext = createHydrogenContext({ env, request, cache, ... });
```

## 6. Update `entry.server.tsx` for Vercel

Vercel Edge runs a browser-compatible runtime, not Node.js. Swap the SSR import:

```tsx
// entry.server.tsx
// Change:
import { renderToReadableStream } from 'react-dom/server';
// To (for edge compatibility):
import { renderToReadableStream } from 'react-dom/server.browser';
```

## 7. Environment Variables

In Vercel Dashboard → Project → Settings → Environment Variables, add:

```
PUBLIC_STORE_DOMAIN
PUBLIC_STOREFRONT_API_TOKEN
PRIVATE_STOREFRONT_API_TOKEN
SESSION_SECRET
UPSTASH_REDIS_REST_URL
UPSTASH_REDIS_REST_TOKEN
```

Or use Vercel CLI:
```bash
vercel env add PRIVATE_STOREFRONT_API_TOKEN production
```

## 8. Deploy

```bash
# Deploy preview
vercel

# Deploy to production
vercel --prod
```

Or push to your linked GitHub repo — Vercel auto-deploys on every push.

## Vercel CI/CD with GitHub Actions

```yaml
# .github/workflows/vercel.yml
name: Deploy to Vercel

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
      - run: npm ci
      - run: npx vercel --prod --token=${{ secrets.VERCEL_TOKEN }}
        env:
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
```

## Performance Notes

- Vercel Edge Functions run in a V8 isolate (similar to workerd but not identical)
- Cold starts are typically <100ms on Edge; Serverless can be 500ms+
- Use Edge Functions (not Serverless) for Hydrogen to minimize cold start latency
- Vercel's built-in CDN caches static assets automatically
- For ISR-style caching, use `stale-while-revalidate` cache headers in your loaders — Vercel's CDN respects them
