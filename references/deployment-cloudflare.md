# Deployment: Cloudflare Workers & Pages

Cloudflare Workers is the same runtime as Oxygen (workerd), making it the most compatible self-hosting option. Use this when you need CF-specific features (R2, D1, KV, Durable Objects, Access), are already deep in the Cloudflare ecosystem, or want maximum edge performance without Shopify's platform.

## When to Use Cloudflare vs Oxygen

| Situation | Recommendation |
|---|---|
| New project, no CF-specific needs | Oxygen (simpler, free) |
| Need Cloudflare R2, D1, KV, Durable Objects | Cloudflare Workers |
| Custom CF Access / Zero Trust auth | Cloudflare Workers |
| Existing CF team + infrastructure | Cloudflare Workers/Pages |

## Cloudflare Workers (Recommended for Hydrogen)

Workers run the same workerd runtime as Oxygen — minimal adapter changes needed.

### 1. Install Wrangler

```bash
npm install -D wrangler
```

### 2. Configure `wrangler.toml`

```toml
name = "my-hydrogen-store"
main = "dist/worker/index.js"
compatibility_date = "2024-09-23"
compatibility_flags = ["nodejs_compat"]

[vars]
PUBLIC_STORE_DOMAIN = "your-store.myshopify.com"
PUBLIC_STOREFRONT_API_TOKEN = "your-public-token"

# Secrets are set via CLI: wrangler secret put SECRET_NAME
# - PRIVATE_STOREFRONT_API_TOKEN
# - SESSION_SECRET

[site]
bucket = "./dist/client"

[[kv_namespaces]]
binding = "CACHE"
id = "your-kv-namespace-id"   # for custom caching
```

### 3. Update `vite.config.ts`

```ts
import { defineConfig } from 'vite';
import { hydrogen } from '@shopify/hydrogen/vite';
import { oxygen } from '@shopify/mini-oxygen/vite';
import tsconfigPaths from 'vite-tsconfig-paths';

export default defineConfig({
  plugins: [
    hydrogen(),
    oxygen(),  // keeps local dev on workerd runtime
    tsconfigPaths(),
  ],
  build: {
    // Workers target
    target: 'esnext',
  },
});
```

### 4. Build & Deploy

```bash
# Build
npm run build

# Local dev (uses wrangler dev)
wrangler dev

# Deploy to Cloudflare Workers
wrangler deploy

# Deploy with specific environment
wrangler deploy --env production
```

### 5. Set Secrets

```bash
wrangler secret put PRIVATE_STOREFRONT_API_TOKEN
wrangler secret put SESSION_SECRET
```

### 6. Custom Caching with KV (replaces Oxygen's built-in cache)

Oxygen's cache is not available on self-hosted Workers. Implement caching via KV:

```ts
// app/lib/kv-cache.ts
export function createKVCache(kvNamespace: KVNamespace): Cache {
  return {
    async match(request: Request): Promise<Response | undefined> {
      const key = typeof request === 'string' ? request : request.url;
      const cached = await kvNamespace.get(key, 'arrayBuffer');
      if (!cached) return undefined;
      return new Response(cached);
    },
    async put(request: Request, response: Response): Promise<void> {
      const key = typeof request === 'string' ? request : request.url;
      const body = await response.arrayBuffer();
      const cacheControl = response.headers.get('cache-control') ?? '';
      const maxAge = parseInt(cacheControl.match(/max-age=(\d+)/)?.[1] ?? '0');
      await kvNamespace.put(key, body, { expirationTtl: maxAge || 60 });
    },
    async delete(request: Request): Promise<boolean> {
      const key = typeof request === 'string' ? request : request.url;
      await kvNamespace.delete(key);
      return true;
    },
  };
}
```

In `server.js`:
```js
const cache = createKVCache(env.CACHE);
const hydrogenContext = createHydrogenContext({ env, request, cache, waitUntil: ctx.waitUntil.bind(ctx), ... });
```

## Cloudflare Pages (Alternative)

Pages is simpler to set up (Git-connected, automatic deploys) but has some differences:

- Build command: `npm run build`
- Output directory: `dist/client`
- Functions directory: `dist/worker`

```toml
# wrangler.toml for Pages
name = "my-hydrogen-pages"
pages_build_output_dir = "dist/client"
compatibility_date = "2024-09-23"
compatibility_flags = ["nodejs_compat"]
```

```bash
# Deploy to Pages
wrangler pages deploy dist/client --project-name my-hydrogen-pages
```

## Custom Domains on Cloudflare

Add a route in `wrangler.toml`:
```toml
[[routes]]
pattern = "store.example.com/*"
zone_name = "example.com"
```

Or set it in the Cloudflare Dashboard → Workers & Pages → your project → Settings → Domains & Routes.

## Environment-Specific Configs

```toml
[env.staging]
name = "my-hydrogen-store-staging"
vars = { PUBLIC_STORE_DOMAIN = "staging-store.myshopify.com" }

[env.production]
name = "my-hydrogen-store-prod"
vars = { PUBLIC_STORE_DOMAIN = "live-store.myshopify.com" }
```

```bash
wrangler deploy --env staging
wrangler deploy --env production
```
