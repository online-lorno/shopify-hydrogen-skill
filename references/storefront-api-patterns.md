# Storefront API Query Patterns

## Collections List (Homepage / Nav)

```graphql
#graphql
query Collections($first: Int = 10) {
  collections(first: $first) {
    nodes {
      id
      title
      handle
      image { url altText width height }
    }
  }
}
```

## Collection with Products (PLP)

```graphql
#graphql
query Collection(
  $handle: String!
  $first: Int
  $last: Int
  $startCursor: String
  $endCursor: String
) {
  collection(handle: $handle) {
    id
    title
    description
    products(first: $first, last: $last, before: $startCursor, after: $endCursor) {
      nodes {
        id
        title
        handle
        priceRange {
          minVariantPrice { amount currencyCode }
        }
        images(first: 1) {
          nodes { url altText width height }
        }
        variants(first: 1) {
          nodes { id availableForSale }
        }
      }
      pageInfo {
        hasPreviousPage
        hasNextPage
        startCursor
        endCursor
      }
    }
  }
}
```

## Product Detail (PDP)

```graphql
#graphql
query Product($handle: String!, $selectedOptions: [SelectedOptionInput!]!) {
  product(handle: $handle) {
    id
    title
    descriptionHtml
    tags
    vendor
    seo { title description }
    images(first: 10) {
      nodes { id url altText width height }
    }
    options {
      name
      optionValues { name swatch { color } }
    }
    selectedVariant: variantBySelectedOptions(selectedOptions: $selectedOptions) {
      id
      sku
      availableForSale
      quantityAvailable
      price { amount currencyCode }
      compareAtPrice { amount currencyCode }
      selectedOptions { name value }
      image { url altText width height }
    }
    variants(first: 50) {
      nodes {
        id
        availableForSale
        price { amount currencyCode }
        compareAtPrice { amount currencyCode }
        selectedOptions { name value }
      }
    }
  }
}
```

## Search

```graphql
#graphql
query Search($query: String!, $first: Int = 20, $after: String) {
  search(query: $query, types: [PRODUCT, ARTICLE], first: $first, after: $after) {
    nodes {
      ... on Product {
        id
        title
        handle
        priceRange { minVariantPrice { amount currencyCode } }
        images(first: 1) { nodes { url altText } }
      }
    }
    pageInfo { hasNextPage endCursor }
    totalCount
  }
}
```

## Predictive Search (Autocomplete)

```graphql
#graphql
query PredictiveSearch($query: String!) {
  predictiveSearch(query: $query, types: [PRODUCT, COLLECTION]) {
    products {
      id
      title
      handle
      images(first: 1) { nodes { url altText } }
      priceRange { minVariantPrice { amount currencyCode } }
    }
    collections {
      id
      title
      handle
    }
  }
}
```

## Metaobjects

```graphql
#graphql
query Metaobjects($type: String!, $first: Int = 10) {
  metaobjects(type: $type, first: $first) {
    nodes {
      id
      handle
      fields {
        key
        value
        type
        reference {
          ... on MediaImage {
            image { url altText }
          }
        }
      }
    }
  }
}
```

## Pagination with Hydrogen's <Pagination> component

```tsx
import { Pagination, getPaginationVariables } from '@shopify/hydrogen';

// In loader:
export async function loader({ request, params, context }: LoaderFunctionArgs) {
  const paginationVariables = getPaginationVariables(request, { pageBy: 12 });
  const { collection } = await context.storefront.query(COLLECTION_QUERY, {
    variables: { handle: params.handle!, ...paginationVariables },
  });
  return { collection };
}

// In component:
<Pagination connection={collection.products}>
  {({ nodes, PreviousLink, NextLink, isLoading }) => (
    <>
      <PreviousLink>Previous</PreviousLink>
      {nodes.map(product => <ProductCard key={product.id} product={product} />)}
      <NextLink>Next</NextLink>
    </>
  )}
</Pagination>
```

## Sitemap XML (Resource Route)

```tsx
// app/routes/[sitemap.xml].tsx
import { flattenConnection } from '@shopify/hydrogen';

export async function loader({ context }: Route.LoaderArgs) {
  const { storefront } = context;
  const { products } = await storefront.query(SITEMAP_QUERY, {
    cache: storefront.CacheLong(),
  });

  const urls = flattenConnection(products).map(
    (product) => `
    <url>
      <loc>https://your-store.com/products/${product.handle}</loc>
      <lastmod>${product.updatedAt}</lastmod>
      <changefreq>weekly</changefreq>
      <priority>0.8</priority>
    </url>`
  );

  return new Response(
    `<?xml version="1.0" encoding="UTF-8"?>
    <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
      ${urls.join('')}
    </urlset>`,
    { headers: { 'Content-Type': 'application/xml', 'Cache-Control': 'public, max-age=3600' } }
  );
}

const SITEMAP_QUERY = `#graphql
  query Sitemap($first: Int = 250) {
    products(first: $first, query: "published_status:'online_store:visible'") {
      nodes {
        handle
        updatedAt
      }
    }
  }
`;
```

## Product Recommendations

```graphql
#graphql
query ProductRecommendations($productId: ID!) {
  productRecommendations(productId: $productId) {
    id
    title
    handle
    priceRange { minVariantPrice { amount currencyCode } }
    images(first: 1) { nodes { url altText } }
  }
}
```

## Shop Policy Pages

```graphql
#graphql
query Policy($privacyPolicy: Boolean!, $refundPolicy: Boolean!, $termsOfService: Boolean!) {
  shop {
    privacyPolicy @include(if: $privacyPolicy) { body title handle }
    refundPolicy @include(if: $refundPolicy) { body title handle }
    termsOfService @include(if: $termsOfService) { body title handle }
  }
}
```

## Blog / Articles

```graphql
#graphql
query Blog($blogHandle: String!, $first: Int = 10) {
  blog(handle: $blogHandle) {
    title
    articles(first: $first) {
      nodes {
        id
        title
        handle
        publishedAt
        author { name }
        image { url altText }
        excerptHtml
        seo { title description }
      }
    }
  }
}
```

## Collection Filtering (Storefront Filters)

```graphql
#graphql
query CollectionWithFilters(
  $handle: String!
  $first: Int
  $filters: [ProductFilter!]
  $sortKey: ProductCollectionSortKeys
  $reverse: Boolean
) {
  collection(handle: $handle) {
    title
    products(first: $first, filters: $filters, sortKey: $sortKey, reverse: $reverse) {
      filters {
        id
        label
        type
        values {
          id
          label
          count
          input
        }
      }
      nodes {
        id
        title
        handle
        priceRange { minVariantPrice { amount currencyCode } }
        images(first: 1) { nodes { url altText } }
      }
      pageInfo { hasNextPage endCursor }
    }
  }
}
```

Parse and apply filters from URL search params:
```ts
// app/lib/filters.ts
export function getCollectionFilters(request: Request): ProductFilter[] {
  const searchParams = new URL(request.url).searchParams;
  const filters: ProductFilter[] = [];

  if (searchParams.get('minPrice') || searchParams.get('maxPrice')) {
    filters.push({
      price: {
        min: searchParams.get('minPrice') ? parseFloat(searchParams.get('minPrice')!) : undefined,
        max: searchParams.get('maxPrice') ? parseFloat(searchParams.get('maxPrice')!) : undefined,
      },
    });
  }

  searchParams.getAll('tag').forEach((tag) => {
    filters.push({ tag });
  });

  searchParams.getAll('availability').forEach(() => {
    filters.push({ available: true });
  });

  return filters;
}
```
