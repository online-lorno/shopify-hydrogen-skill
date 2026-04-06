# Deployment: Netlify Edge Functions

Netlify provides first-party support for Hydrogen via Netlify Edge Functions (Deno-based runtime). Netlify maintains a Hydrogen platform adapter and provides the Netlify Cache API as a drop-in cache replacement for Oxygen's built-in cache.

## When to Use Netlify

- Your team already uses Netlify for other projects
- You want Netlify's Deploy Previews for every pull request
- You need Netlify Forms, Identity, or other Netlify-native features alongside your Hydrogen store

## Prerequisites

- Hydrogen `2025-01+` (React Router v7 based)
- Netlify account with a site linked to your repo
- Node 20+, npm 10+

## 1. Install Netlify Dependencies

```bash
npm install @netlify/plugin-hydrogen
npm install -D netlify-cli
```

Or start from Netlify's official Hydrogen starter (recommended):
```bash
npx create-netlify-hydrogen@latest
```

## 2. Update `vite.config.ts`

```ts
import { defineConfig } from 'vite';
import { hydrogen } from '@shopify/hydrogen/vite';
import netlify from '@netlify/plugin-hydrogen';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [
    hydrogen(),
    netlify(), // replaces oxygen() — adds Netlify Edge adapter
    tsconfigPaths(),
  ],
});
```

## 3. Add `netlify.toml`

```toml
[build]
  command = "npm run build"
  publish = "dist/client"

[build.environment]
  NODE_VERSION = "20"

[[edge_functions]]
  path = "/*"
  function = "server"

[functions]
  directory = "netlify/functions"
  node_bundler = "esbuild"
```

## 4. Update `entry.server.tsx` for Netlify Edge

Netlify Edge runs a Deno-compatible runtime. Swap the SSR import to the browser-compatible version:

```tsx
// Change this import:
// import { renderToReadableStream } from 'react-dom/server';
// To:
import { renderToReadableStream } from 'react-dom/server.browser';

// Also add this workaround for Deno's ReadableByteStreamController:
export default async function handleRequest(
  request: Request,
  responseStatusCode: number,
  responseHeaders: Headers,
  routerContext: EntryContext,
) {
  const body = await renderToReadableStream(
    <ServerRouter context={routerContext} url={request.url} />,
    {
      onError(error: unknown) {
        console.error(error);
        responseStatusCode = 500;
      },
    },
  );

  // Netlify Edge / Deno workaround: allReady ensures full HTML before sending
  if (isbot(request.headers.get('user-agent'))) {
    await body.allReady;
  }

  responseHeaders.set('Content-Type', 'text/html');
  return new Response(body, { status: responseStatusCode, headers: responseHeaders });
}
```

## 5. Netlify Cache API (Replaces Oxygen Cache)

Netlify provides a Cache API that mirrors the Web Cache API — this is what `storefront.CacheShort()` etc. will use:

```ts
// app/lib/netlify-cache.ts
// Netlify's Cache API is available globally in the Edge runtime as `caches`
export function createNetlifyCache(): Cache {
  // In Netlify Edge, the standard Cache API is available
  // caches.open() returns a Cache instance compatible with Hydrogen
  return {
    async match(request: Request) {
      const cache = await caches.open('hydrogen');
      return cache.match(request);
    },
    async put(request: Request, response: Response) {
      const cache = await caches.open('hydrogen');
      return cache.put(request, response);
    },
    async delete(request: Request) {
      const cache = await caches.open('hydrogen');
      return cache.delete(request);
    },
  };
}
```

In `server.js`:
```js
import { createNetlifyCache } from '~/lib/netlify-cache';

export default async function handler(request, context) {
  const cache = createNetlifyCache();
  const hydrogenContext = createHydrogenContext({
    env: process.env,
    request,
    cache,
    waitUntil: (promise) => context.waitUntil(promise),
    // ...
  });
  // ...
}
```

## 6. Environment Variables

In Netlify Dashboard → Site → Site Configuration → Environment Variables, or via CLI:

```bash
netlify env:set PUBLIC_STORE_DOMAIN "your-store.myshopify.com"
netlify env:set PUBLIC_STOREFRONT_API_TOKEN "your-public-token"
netlify env:set PRIVATE_STOREFRONT_API_TOKEN "your-private-token"
netlify env:set SESSION_SECRET "your-session-secret"
```

## 7. Local Development

```bash
# Use Netlify Dev for local edge function testing (mirrors production runtime)
netlify dev

# Or use Shopify's mini-oxygen for local dev (faster iteration)
shopify hydrogen dev
```

## 8. Deploy

```bash
# Deploy preview (creates a unique URL)
netlify deploy

# Deploy to production
netlify deploy --prod
```

Every push to your linked Git repo triggers an automatic Deploy Preview (equivalent to Oxygen's preview URLs).

## CI/CD with GitHub Actions

```yaml
# .github/workflows/netlify.yml
name: Deploy to Netlify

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
      - run: npm run build
      - name: Deploy to Netlify
        uses: netlify/actions/cli@master
        with:
          args: deploy --prod --dir=dist/client
        env:
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
```

## Performance Notes

- Netlify Edge Functions are globally distributed and run close to users
- Deploy Previews are created for every pull request — share with stakeholders before merging
- Netlify's CDN automatically caches static assets from `dist/client`
- The Netlify Cache API respects `stale-while-revalidate` headers from your loaders
