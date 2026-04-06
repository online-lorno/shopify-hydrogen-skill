# Cart Patterns

## server.js — Wire up cart handler

```js
import {
  createCartHandler,
  cartGetIdDefault,
  cartSetIdDefault,
} from '@shopify/hydrogen';

export default {
  async fetch(request, env, executionContext) {
    const { storefront, session } = createHydrogenContext({
      env,
      request,
      // ...
    });

    const cart = createCartHandler({
      storefront,
      getCartId: cartGetIdDefault(request.headers),
      setCartId: cartSetIdDefault(),
    });

    const handleRequest = createRequestHandler(build, { storefront, session, cart });
    return handleRequest(request, { env, executionContext });
  },
};
```

## root.tsx — Expose cart to all routes

```tsx
export async function loader({ context }: LoaderFunctionArgs) {
  const { cart, storefront } = context;
  return defer({
    cart: cart.get(),     // deferred — non-blocking
    isLoggedIn: false,
  });
}
```

## Cart route — Handle all cart mutations

```tsx
// app/routes/cart.tsx
import { CartForm } from '@shopify/hydrogen';
import type { ActionFunctionArgs } from '@shopify/remix-oxygen';

export async function action({ request, context }: ActionFunctionArgs) {
  const { cart } = context;
  const formData = await request.formData();
  const { action, inputs } = CartForm.getFormInput(formData);

  let result;
  switch (action) {
    case CartForm.ACTIONS.LinesAdd:
      result = await cart.addLines(inputs.lines);
      break;
    case CartForm.ACTIONS.LinesUpdate:
      result = await cart.updateLines(inputs.lines);
      break;
    case CartForm.ACTIONS.LinesRemove:
      result = await cart.removeLines(inputs.lineIds);
      break;
    case CartForm.ACTIONS.DiscountCodesUpdate:
      result = await cart.updateDiscountCodes(inputs.discountCodes);
      break;
    default:
      throw new Error(`Unknown cart action: ${action}`);
  }

  const headers = cart.setCartId(result.cart.id);
  return Response.json(result, { headers });
}
```

## Add to Cart Button Component

```tsx
import { CartForm } from '@shopify/hydrogen';

export function AddToCartButton({
  variantId,
  quantity = 1,
  disabled,
}: {
  variantId: string;
  quantity?: number;
  disabled?: boolean;
}) {
  return (
    <CartForm
      route="/cart"
      action={CartForm.ACTIONS.LinesAdd}
      inputs={{
        lines: [{ merchandiseId: variantId, quantity }],
      }}
    >
      {(fetcher) => (
        <button
          type="submit"
          disabled={disabled || fetcher.state !== 'idle'}
        >
          {fetcher.state !== 'idle' ? 'Adding...' : 'Add to Cart'}
        </button>
      )}
    </CartForm>
  );
}
```

## Line Item Quantity Update

```tsx
<CartForm
  route="/cart"
  action={CartForm.ACTIONS.LinesUpdate}
  inputs={{ lines: [{ id: lineId, quantity: newQuantity }] }}
>
  <button type="submit">Update</button>
</CartForm>
```

## Remove Line Item

```tsx
<CartForm
  route="/cart"
  action={CartForm.ACTIONS.LinesRemove}
  inputs={{ lineIds: [lineId] }}
>
  <button type="submit">Remove</button>
</CartForm>
```

## Accessing Cart in Components (via root loader)

```tsx
import { useRouteLoaderData, Await } from '@remix-run/react';
import { Suspense } from 'react';
import type { loader } from '~/root';

export function CartCount() {
  const rootData = useRouteLoaderData<typeof loader>('root');

  return (
    <Suspense fallback={<span>0</span>}>
      <Await resolve={rootData?.cart}>
        {(cart) => <span>{cart?.totalQuantity ?? 0}</span>}
      </Await>
    </Suspense>
  );
}
```

## Cart Permalink Support

Support `/cart/:lines` URL format so partners and links can pre-populate the cart:
```
# URL format: /cart/VARIANT_ID:QUANTITY,VARIANT_ID:QUANTITY
/cart/gid://shopify/ProductVariant/123:1,gid://shopify/ProductVariant/456:2
```

Implement in `app/routes/($locale).cart.$lines.tsx` — see Hydrogen demo store for reference.

## Optimistic Cart UI

Use React Router's `useFetcher` to give instant feedback while the cart mutation is in flight:

```tsx
import { useFetcher } from 'react-router';
import { CartForm } from '@shopify/hydrogen';

export function AddToCartButton({ variantId, quantity = 1, disabled }: Props) {
  const fetcher = useFetcher();
  const isAdding = fetcher.state !== 'idle';

  return (
    <CartForm route="/cart" action={CartForm.ACTIONS.LinesAdd} inputs={{ lines: [{ merchandiseId: variantId, quantity }] }}>
      <button
        type="submit"
        disabled={disabled || !variantId || isAdding}
        aria-label={isAdding ? 'Adding to cart...' : 'Add to cart'}
      >
        {isAdding ? (
          <span>Adding...</span>
        ) : !variantId ? (
          <span>Select options</span>
        ) : (
          <span>Add to Cart</span>
        )}
      </button>
    </CartForm>
  );
}
```

## Cart with Attribute Lines (Custom Properties)

```tsx
// Pass custom line item properties (e.g., gift message, personalization)
<CartForm
  route="/cart"
  action={CartForm.ACTIONS.LinesAdd}
  inputs={{
    lines: [{
      merchandiseId: variantId,
      quantity: 1,
      attributes: [
        { key: '_gift_message', value: giftMessage },
        { key: 'Engraving', value: engravingText },
      ],
    }],
  }}
>
  <button type="submit">Add to Cart</button>
</CartForm>
```

## Buyer Identity (Markets / Localization)

```ts
// Update cart buyer identity when locale changes
export async function action({ request, context }: Route.ActionArgs) {
  const { cart } = context;
  const formData = await request.formData();
  const { action, inputs } = CartForm.getFormInput(formData);

  if (action === CartForm.ACTIONS.BuyerIdentityUpdate) {
    const result = await cart.updateBuyerIdentity({
      countryCode: inputs.countryCode,
      email: inputs.email,
    });
    const headers = cart.setCartId(result.cart.id);
    return Response.json(result, { headers });
  }
}
```

## Cart Fragment (Extend the Default)

Customize what data is fetched with the cart to avoid over/under-fetching:

```ts
// server.js — pass a custom cart query fragment
const CART_QUERY_FRAGMENT = `#graphql
  fragment CartLine on CartLine {
    id
    quantity
    attributes { key value }
    cost {
      totalAmount { amount currencyCode }
      compareAtAmountPerQuantity { amount currencyCode }
    }
    merchandise {
      ... on ProductVariant {
        id
        availableForSale
        compareAtPrice { currencyCode amount }
        price { currencyCode amount }
        requiresShipping
        title
        image { url altText width height }
        product { handle title id vendor }
        selectedOptions { name value }
      }
    }
  }
  fragment CartApiQuery on Cart {
    id
    checkoutUrl
    totalQuantity
    buyerIdentity {
      countryCode
      customer { id email firstName lastName displayName }
    }
    lines(first: 100) { nodes { ...CartLine } }
    cost {
      subtotalAmount { currencyCode amount }
      totalAmount { currencyCode amount }
      totalDutyAmount { currencyCode amount }
      totalTaxAmount { currencyCode amount }
    }
    discountCodes { code applicable }
    appliedGiftCards { id amountUsed { amount currencyCode } balance { amount currencyCode } lastCharacters }
    note
  }
` as const;

// In server.js createHydrogenContext:
cart: { queryFragment: CART_QUERY_FRAGMENT },
```

## Free Shipping Progress Bar

```tsx
// components/FreeShippingBar.tsx
import { Money } from '@shopify/hydrogen';

const FREE_SHIPPING_THRESHOLD = 50; // USD

export function FreeShippingBar({ cart }: { cart: CartApiQueryFragment | null }) {
  if (!cart) return null;
  const subtotal = parseFloat(cart.cost.subtotalAmount.amount);
  const remaining = FREE_SHIPPING_THRESHOLD - subtotal;
  const progress = Math.min((subtotal / FREE_SHIPPING_THRESHOLD) * 100, 100);

  return (
    <div className="free-shipping-bar">
      {remaining > 0 ? (
        <p>Add ${remaining.toFixed(2)} more for free shipping!</p>
      ) : (
        <p>🎉 You qualify for free shipping!</p>
      )}
      <div className="progress-track">
        <div className="progress-fill" style={{ width: `${progress}%` }} />
      </div>
    </div>
  );
}
```
