# React Router v7 Migration Guide for Hydrogen

Hydrogen moved from Remix to React Router v7. This is largely a rename with some API changes.

## Key Import Changes

| Old (Remix) | New (React Router v7) |
|---|---|
| `import { ... } from '@remix-run/react'` | `import { ... } from 'react-router'` |
| `import type { LoaderFunctionArgs } from '@remix-run/server-runtime'` | `import type { LoaderFunctionArgs } from 'react-router'` |
| `import { defer, redirect, json } from '@remix-run/server-runtime'` | `import { defer, redirect } from 'react-router'` |
| `useLoaderData()` | `useLoaderData()` (same) |
| `MetaFunction` | `MetaFunction` (same) |

## Response helpers

`json()` is deprecated. Use native `Response.json()`:

```tsx
// Old
import { json } from '@remix-run/server-runtime';
return json({ product });

// New
return Response.json({ product });
// or just return the object directly in most cases:
return { product };
```

## Route Module API

```tsx
// React Router v7 route module shape
import type { Route } from './+types/products.$handle'; // auto-generated

export async function loader({ params, context }: Route.LoaderArgs) {
  // context is typed, params are typed
}

export default function ProductPage({ loaderData }: Route.ComponentProps) {
  const { product } = loaderData;
  // ...
}

export const meta: Route.MetaFunction = ({ data }) => {
  return [{ title: data?.product?.title }];
};
```

## Future Flags (enable before migrating)

In `vite.config.ts`, enable all flags before upgrading:
```ts
remix({
  presets: [hydrogen.v3preset()],
  future: {
    v3_fetcherPersist: true,
    v3_relativeSplatPath: true,
    v3_throwAbortReason: true,
    v3_lazyRouteDiscovery: true,
    v3_routeConfig: true,
    v3_singleFetch: true,
  },
})
```

## createHydrogenContext (new helper)

The recommended way to set up context in `server.js`:

```js
import { createHydrogenContext } from '@shopify/hydrogen';

export default {
  async fetch(request, env, executionContext) {
    const hydrogenContext = createHydrogenContext({
      env,
      request,
      cache,
      waitUntil: executionContext.waitUntil.bind(executionContext),
      session: AppSession.init(request, [env.SESSION_SECRET]),
      i18n: getLocaleFromRequest(request),
      cart: { queryFragment: CART_QUERY_FRAGMENT },
    });

    const handleRequest = createRequestHandler(build);
    return handleRequest(request, hydrogenContext);
  },
};
```

## Streaming with defer

```tsx
import { defer } from 'react-router';
import { Await } from 'react-router';
import { Suspense } from 'react';

export async function loader({ context }: Route.LoaderArgs) {
  // Critical data — awaited
  const { product } = await context.storefront.query(PRODUCT_QUERY, {
    variables: { handle: params.handle },
  });

  // Deferred — streams in after initial render
  const recommendations = context.storefront.query(RECOMMENDATIONS_QUERY);

  return defer({ product, recommendations });
}

export default function Product({ loaderData }: Route.ComponentProps) {
  const { product, recommendations } = loaderData;

  return (
    <>
      <ProductMain product={product} />
      <Suspense fallback={<RecommendationsSkeleton />}>
        <Await resolve={recommendations}>
          {(data) => <Recommendations products={data.productRecommendations} />}
        </Await>
      </Suspense>
    </>
  );
}
```

## Common Migration Errors

**Error:** `No route matches URL "/products/..."` after migration
→ Check `app/routes/` filenames match RR v7 conventions (use `.` not `/` in filenames for nested segments)

**Error:** TypeScript errors on `context`
→ Re-run `shopify hydrogen codegen`; check `env.d.ts` has `HydrogenContext` type

**Error:** `json is not a function`
→ Replace `json(data)` with `Response.json(data)` or just `return data`

**Error:** Miniflare deprecation warnings
→ Already fixed in latest Hydrogen — run `npx shopify hydrogen upgrade`
