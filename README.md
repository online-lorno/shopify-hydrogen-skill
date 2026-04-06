# shopify-hydrogen-skill

A senior-developer skill for [Claude Code](https://claude.ai/claude-code) and [Cowork](https://claude.ai) that provides expert, production-ready guidance for building Shopify Hydrogen storefronts — from scaffolding to deployment.

---

## What is a Claude Skill?

A `.skill` file is an installable knowledge bundle for Claude. When installed, it gives Claude deep, structured expertise on a specific topic — activating automatically when you ask a relevant question. Think of it as a senior Shopify Hydrogen developer always available in your AI assistant.

---

## What's Included

### Core Skill (`SKILL.md`)

Covers the full Hydrogen developer lifecycle at a senior level:

- **Stack overview** — React Router v7, Vite, Oxygen, Tailwind v4 (2025–2026)
- **Project setup & structure** — scaffolding, CLI commands, env var strategy (public vs. private tokens)
- **Data fetching** — typed loaders with auto-generated route types, `getSelectedProductOptions` helper
- **Caching strategy** — `CacheShort` / `CacheLong` / `CacheCustom` decision matrix for every page type
- **Streaming & deferred data** — `defer()` + `<Suspense>` for non-blocking LCP
- **Cart architecture** — `createHydrogenContext`, deferred cart in root, `CartForm` mutations
- **SEO** — `getSeoMeta`, sitemap, structured data (JSON-LD), pagination links
- **Security (CSP)** — `createContentSecurityPolicy` with nonce, per-script overrides
- **Middleware patterns** — auth guards, logging, rate limiting
- **TypeScript best practices** — auto-generated route types, context augmentation, ESLint async rules
- **Error handling** — `ErrorBoundary`, 404 pattern, Sentry/Datadog hooks
- **Internationalization** — Shopify Markets, `@inContext` directive, locale detection
- **Customer Account API** — protected routes, `handleAuthStatus`, logout actions
- **Analytics & Pixels** — `Analytics.Provider`, Shopify Pixel events
- **Key built-in components** — `<Image>`, `<Money>`, `<CartForm>`, `<Pagination>`, `<VariantSelector>`
- **Performance checklist** — 10 concrete optimizations with rationale
- **Deployment overview** — comparison table across all hosting platforms

### Reference Files

| File | Contents |
|---|---|
| `storefront-api-patterns.md` | GraphQL queries for PDP, PLP, search, predictive search, metaobjects, collections with filters, blog/articles, sitemap, product recommendations |
| `cart-patterns.md` | Cart add/update/remove, discount codes, optimistic UI, line item attributes, buyer identity (Markets), custom cart fragment, free shipping progress bar |
| `react-router-v7-migration.md` | Import renames, `Response.json()` migration, route module API, future flags, `createHydrogenContext`, streaming with `defer` |
| `deployment-oxygen.md` | Oxygen CI/CD with GitHub Actions, env var management via CLI, workerd constraints, custom domains |
| `deployment-cloudflare.md` | Wrangler config, KV-based cache adapter, Cloudflare Pages alternative, multi-environment setup |
| `deployment-vercel.md` | Vercel adapter, Upstash Redis cache adapter, edge runtime entry swap, CI/CD pipeline |
| `deployment-netlify.md` | Netlify plugin, Netlify Cache API adapter, Deno runtime gotcha, Deploy Previews, CI/CD |
| `deployment-nodejs.md` | Express server setup, Redis cache adapter, Fly.io with `fly.toml`, Docker + Docker Compose, production checklist |

---

## Installation

### Claude Code (CLI)

```bash
claude skills install shopify-hydrogen.skill
```

Or install from a local path after downloading:

```bash
claude skills install ~/Downloads/shopify-hydrogen.skill
```

### Cowork (Desktop App)

Open the `.skill` file and click **Save Skill** in the card that appears.

---

## Usage

Once installed, the skill activates automatically. Just ask naturally:

```
Set up a Hydrogen project with Shopify Markets support
```
```
How do I deploy my Hydrogen storefront to Vercel with caching?
```
```
Build an optimistic add-to-cart button with a loading state
```
```
Migrate my Remix-based Hydrogen app to React Router v7
```
```
Set up CSP for my Hydrogen storefront
```
```
Deploy Hydrogen to Fly.io with Docker and Redis caching
```

Claude will load the relevant sections of the skill automatically — you don't need to ask for it by name.

---

## Deployment Platforms Covered

| Platform | Runtime | Notes |
|---|---|---|
| **Oxygen** | Cloudflare Workers (edge) | Default — free with Shopify plan |
| **Cloudflare Workers/Pages** | Workers (edge) | Wrangler config, KV cache |
| **Vercel** | Edge Functions / Serverless | Upstash Redis cache adapter |
| **Netlify** | Netlify Edge Functions | Netlify Cache API adapter |
| **Fly.io** | Node.js (Docker) | Multi-region VMs, `fly.toml` |
| **Docker / Express** | Node.js | Redis cache, Docker Compose |

---

## Tech Stack (2025–2026)

- [Shopify Hydrogen](https://hydrogen.shopify.dev/) — `@shopify/hydrogen`
- [React Router v7](https://reactrouter.com/) — replaces Remix in current Hydrogen
- [Vite 5+](https://vitejs.dev/) — build tool
- [Tailwind CSS v4](https://tailwindcss.com/) — default styling
- [Storefront API](https://shopify.dev/docs/api/storefront) — `2025-07` target version
- [Customer Account API](https://shopify.dev/docs/api/customer) — OAuth-based auth

---

## Contributing

Feel free to open a PR or issue if you find outdated patterns, missing use cases, or want to add coverage for a new deployment target. The skill is designed to stay current with Hydrogen's rapid release cadence.

---

## License

MIT