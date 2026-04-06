# Deployment: Shopify Oxygen

Oxygen is Shopify's first-party hosting platform built on Cloudflare Workers. It's the **recommended default** — free on all paid Shopify plans, deeply integrated, and provides sub-millisecond Storefront API latency because your store data and rendering logic share the same infrastructure.

## When to Use Oxygen

- New projects where you don't have an existing platform requirement
- You want free, zero-config global edge deployment
- Maximum Storefront API performance (co-located with Shopify's infrastructure)
- You want Shopify's built-in preview URL system for every deployment

## Deploy via Shopify CLI

```bash
# One-time: link your project to a Shopify storefront
shopify hydrogen link

# Deploy (production)
shopify hydrogen deploy

# Deploy with a specific channel name (e.g. staging)
shopify hydrogen deploy --env staging

# Create a preview without promoting to production
shopify hydrogen deploy --preview
```

Every deployment gets a unique preview URL — share it with stakeholders before promoting.

## CI/CD with GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy to Oxygen

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - run: npm ci

      - name: Deploy to Oxygen
        run: shopify hydrogen deploy --token ${{ secrets.SHOPIFY_CLI_TOKEN }}
        env:
          SHOPIFY_FLAG_STORE: ${{ secrets.SHOPIFY_STORE }}
```

Set `SHOPIFY_CLI_TOKEN` in GitHub repository secrets (generate in Shopify Partner Dashboard → CLI Tokens).

## Environment Variables

Set env vars in **Shopify Admin → Hydrogen → [your storefront] → Environments & Variables**.

You can also push env vars from a local `.env` file:
```bash
shopify hydrogen env push
```

In server.js, always access env vars through `context.env` (not `process.env`):
```js
// WRONG — process.env is not available in Oxygen's workerd runtime
const token = process.env.PRIVATE_STOREFRONT_API_TOKEN;

// CORRECT
const token = context.env.PRIVATE_STOREFRONT_API_TOKEN;
```

## Oxygen-Specific Constraints

| Constraint | Detail |
|---|---|
| Runtime | Cloudflare Workers (workerd) — **not** Node.js |
| No `process.env` | Use `context.env` instead |
| No `fs` / `path` | No file system access |
| No long-running tasks | Response must return within 30 seconds |
| `waitUntil` required | Use `executionContext.waitUntil()` for background work |
| Memory limit | 128 MB per worker invocation |
| Bundle size limit | 1 MB compressed; split with Vite manualChunks if needed |

## Cache on Oxygen

Oxygen's cache is automatic — calls to `storefront.CacheLong()`, `CacheShort()`, etc. are handled by Cloudflare's global cache network. No extra configuration needed.

## Custom Domains

Configure custom domains in **Shopify Admin → Online Store → Domains**, then point your DNS to Oxygen. Oxygen handles SSL automatically via Let's Encrypt.

## Monitoring & Logs

View real-time logs in **Shopify Admin → Hydrogen → [storefront] → Logs**. For production observability, add your error tracking SDK (Sentry, Datadog) to `entry.server.tsx`.
