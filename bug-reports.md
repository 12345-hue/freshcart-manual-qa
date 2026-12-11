# Bug reports: FreshCart

13 defects, all reproduced on the live build on 10 December 2026.
Severity is defined in [test-plan.md](test-plan.md#9-how-i-rank-severity).

| ID | Title | Severity | Area |
| --- | --- | --- | --- |
| [BUG-01](#bug-01) | Product detail page is blank for every product | Critical | Product detail |
| [BUG-02](#bug-02) | Online payment never leaves the checkout page | High | Checkout |
| [BUG-03](#bug-03) | Cash order is created but the app doesn't move to Orders | High | Checkout |
| [BUG-04](#bug-04) | Search only searches the current page | High | Products |
| [BUG-05](#bug-05) | Sorting only sorts the current page | Medium | Products |
| [BUG-06](#bug-06) | Price sort uses the pre-discount price, so cards look out of order | Medium | Products |
| [BUG-07](#bug-07) | Checkout opens and submits with an empty cart | Medium | Checkout |
| [BUG-08](#bug-08) | Item count shows products, not units, and always says "items" | Low | Cart |
| [BUG-09](#bug-09) | Order history doesn't show quantity | Low | Orders |
| [BUG-10](#bug-10) | Footer "Share App Link" button does nothing | Low | Footer |
| [BUG-11](#bug-11) | Phone validation accepts "-------" and creates the order | Medium | Checkout |
| [BUG-12](#bug-12) | A stray "0" is rendered on products with no discount | Low | Product cards |
| [BUG-13](#bug-13) | Cart quantity buttons have no accessible name | Low | Accessibility |

---

## BUG-01

**Product detail page is blank for every product**

| | |
| --- | --- |
| Severity | Critical |
| Area | Product detail |
| Environment | Chrome 159 desktop 1280x720 and iPhone emulation 390x844, live build `main.e153ae0a.js` |
| Reproduced | 5 products, both entry paths, every time |

**Steps**

1. Open https://12345-hue.github.io/e-commerce/#/products
2. Click any product card, for example the first "Woman Shawl".

**Expected:** the product page opens with the title, images, price, rating and related products.

**Actual:** the page goes completely white. The navbar and footer disappear too. The console shows `TypeError: Cannot read properties of undefined (reading 'message')` at `main.e153ae0a.js:2:612889`, repeated. Opening a product URL directly (`#/products/6428ebc6dc1175abc65ca0b9`) or refreshing on a product page does the same.

**Evidence:** [bug-01-blank-product-page.png](evidence/bug-01-blank-product-page.png) (nothing rendered at all, not even the header)

**What I think is happening:** the route loader in `Product.jsx` only returns the product when `res.statusText === "OK"`. Over HTTP/2 there is no reason phrase, so `statusText` is an empty string (I confirmed this with an XHR from the page: status 200, statusText ""). The loader returns `null`, `Product` throws on `product.category.name`, and then the router's error component (`Error.jsx`) throws as well because it renders `err.data ?? err.error.message` and `err.error` is undefined. React unmounts the whole tree, which is why the page is blank instead of showing an error.

**Suggested fix:** check `res.status === 200` instead of `statusText`, and make the error page defensive, e.g. `err?.data ?? err?.error?.message ?? err?.message ?? "Something went wrong"`.

---

## BUG-02

**Online payment never leaves the checkout page**

| | |
| --- | --- |
| Severity | High |
| Area | Checkout, card payment |
| Environment | Chrome 159 desktop, logged in as the test account |
| Reproduced | 3 of 3 attempts |

**Steps**

1. Log in, add any product to the cart.
2. Open the cart and click Checkout.
3. Fill phone `01000000000` (a dummy number), city `Cairo`, address `12 Test Street, Giza`.
4. Keep **Pay Online (Card)** selected and click **Proceed to Payment**.

**Expected:** the browser goes to the payment page for the checkout session.

**Actual:** nothing happens. No navigation, no toast, no console error. The button re-enables, the form keeps its values, and the cart still holds the item. From the user's side the payment button is dead.

**Evidence:** [bug-02-pay-online-no-redirect.png](evidence/bug-02-pay-online-no-redirect.png)

**What I think is happening:** `checkout()` in `CartContext.jsx` runs `window.location.replace(res.data.session.url)` only when `res.statusText === "OK"`, which is never true over HTTP/2 (same root cause as BUG-01). The request itself succeeds, which is why there is no error message either.

**Suggested fix:** `if (res.status === 200 && res.data?.session?.url) window.location.assign(...)`, and show an error if the session URL is missing.

---

## BUG-03

**Cash order is created but the app doesn't move to Orders**

| | |
| --- | --- |
| Severity | High |
| Area | Checkout, cash on delivery |
| Environment | Chrome 159 desktop, logged in as the test account |
| Reproduced | 2 of 2 attempts |

**Steps**

1. Log in, add 2 units of Woman Shawl (149 EGP each) to the cart.
2. Open Checkout, fill valid shipping details, choose **Pay with Cash**.
3. Click **Place Order (Cash)**.

**Expected:** the order is created, the user is told it worked, and is taken to Orders.

**Actual:** the order is created (I checked the API and the Orders page: the order exists with a total of 298 EGP, payment method cash), but the user stays on the checkout form. The "Order Total" block disappears, the typed values stay in the fields, and nothing tells the user whether the order went through. Reloading the page shows the cart is empty, so the only way to find out is to open Orders manually.

**Evidence:** [bug-03-cash-order-stays-on-checkout.png](evidence/bug-03-cash-order-stays-on-checkout.png), [bug-03b-order-created-orders-page.png](evidence/bug-03b-order-created-orders-page.png)

**What I think is happening:** `cashPayment()` navigates to `/allorders` only when `res.statusText === "Created"`, which never matches. Third instance of the same statusText mistake.

**Suggested fix:** check `res.status === 201`, navigate on success, and show a confirmation that does not depend on the redirect.

---

## BUG-04

**Search only searches the current page**

| | |
| --- | --- |
| Severity | High |
| Area | Products, search |
| Environment | Chrome 159 desktop, guest and logged in |
| Reproduced | Every time, both directions |

**Steps**

1. Open Products (page 1 of 2, 40 products per page).
2. Search for `Laptop`. The catalog has 5 laptops; 4 of them are on page 2.
3. Clear the search, go to page 2, then search for `Shawl`. All 5 shawls are on page 1.

**Expected:** search covers the whole catalog and finds all 5 laptops and all 5 shawls.

**Actual:** "1 result for Laptop" and "0 results for Shawl", with "No products found for Shawl". The user is told a product doesn't exist when it does.

**Evidence:** [bug-04a-search-page1-laptop-1-result.png](evidence/bug-04a-search-page1-laptop-1-result.png), [bug-04b-search-page2-shawl-0-results.png](evidence/bug-04b-search-page2-shawl-0-results.png)

**What I think is happening:** `Products.jsx` filters the `products` array it already has, which is the current page only. Nothing asks the API for a search.

**Suggested fix:** search on the server (query parameter), or load the full catalog before filtering. Also hide or disable pagination while a search is active, because it currently invites the user to look for matches that will never appear.

---

## BUG-05

**Sorting only sorts the current page**

| | |
| --- | --- |
| Severity | Medium |
| Area | Products, sort |
| Environment | Chrome 159 desktop |
| Reproduced | Every time |

**Steps**

1. Open Products and choose **Price: Low → High**.
2. Read to the bottom of page 1: the last card is 42,960 EGP.
3. Click page 2: the first card is 3,399 EGP.

**Expected:** one ordered list across the catalog, so page 2 never starts cheaper than page 1 ended.

**Actual:** each page is sorted separately. Anyone shopping by price gets a wrong answer: a 42,960 EGP laptop sits above a 3,399 EGP monitor.

**Evidence:** [bug-05-sort-per-page.png](evidence/bug-05-sort-per-page.png), [bug-05b-page2-starts-at-3399.png](evidence/bug-05b-page2-starts-at-3399.png)

**Suggested fix:** sort on the server with the page request, or fetch all products before sorting.

---

## BUG-06

**Price sort uses the pre-discount price, so cards look out of order**

| | |
| --- | --- |
| Severity | Medium |
| Area | Products, sort |
| Environment | Chrome 159 desktop |
| Reproduced | Every time |

**Steps**

1. Open Products and choose **Price: Low → High**.
2. Read the visible prices down the page: 199, 349, 349, then **330 (449 crossed out)**, then 349, 359, 449.

**Expected:** the list is ordered by the price the shopper sees on the card.

**Actual:** a 330 EGP card sits below two 349 EGP cards. The order is correct by original price, wrong by the price that's displayed.

**Evidence:** [bug-06-sort-discount-out-of-order.png](evidence/bug-06-sort-discount-out-of-order.png)

**Suggested fix:** sort on `priceAfterDiscount || price`, the same value the card renders.

---

## BUG-07

**Checkout opens and submits with an empty cart**

| | |
| --- | --- |
| Severity | Medium |
| Area | Checkout |
| Environment | Chrome 159 desktop and mobile, logged in |
| Reproduced | Every time |

**Steps**

1. Empty the cart (or place a cash order, which empties it).
2. Open `#/cart/checkout` directly from the address bar.
3. Fill valid shipping details, choose Pay with Cash, click Place Order.

**Expected:** the checkout page is not reachable with nothing to buy; the user is sent back to the cart or the products with a message.

**Actual:** the form loads normally with "Order Total: 0 EGP (0 items)", the submit button is enabled, and submitting shows only "Something went wrong". The user has no idea what went wrong or what to do.

**Evidence:** [bug-07-empty-cart-checkout-error.png](evidence/bug-07-empty-cart-checkout-error.png)

**What I think is happening:** the route guard only checks for a login token, not whether the cart has items.

**Suggested fix:** redirect away when the cart is empty, and give the API failure a real message.

---

## BUG-08

**Item count shows products, not units, and always says "items"**

| | |
| --- | --- |
| Severity | Low |
| Area | Cart, checkout |
| Environment | Chrome 159 desktop |
| Reproduced | Every time |

**Steps**

1. Add the same product twice (quantity 2, total 298 EGP).
2. Open the cart, then open checkout.

**Expected:** "2 items" on the cart, "2 items" on checkout, and "1 item" when there is one.

**Actual:** the cart says "Total cart price: 298 EGP (1 item)" next to a line showing quantity 2. Checkout says "(1 items)". The navbar cart badge has the same problem: it counts products, not units.

**Evidence:** [bug-08-cart-item-count.png](evidence/bug-08-cart-item-count.png)

**Suggested fix:** sum the quantities for the count, and pluralise properly.

---

## BUG-09

**Order history doesn't show quantity**

| | |
| --- | --- |
| Severity | Low |
| Area | Orders |
| Environment | Chrome 159 desktop |
| Reproduced | Every time |

**Steps**

1. Place an order with 2 units of a 149 EGP product.
2. Open Orders.

**Expected:** the item line shows quantity 2, so the 298 EGP total adds up.

**Actual:** the line reads "Price: 149 EGP" with no quantity, while the table below says "Total price 298 EGP". The customer can't tell what they ordered.

**Evidence:** [bug-03b-order-created-orders-page.png](evidence/bug-03b-order-created-orders-page.png)

**Suggested fix:** render `cartItem.count` on each item in `Orders.jsx`.

---

## BUG-10

**Footer "Share App Link" button does nothing**

| | |
| --- | --- |
| Severity | Low |
| Area | Footer |
| Environment | Chrome 159 desktop and mobile |
| Reproduced | Every time |

**Steps**

1. Scroll to the footer.
2. Type a valid email in the field next to "Get the FreshCart app".
3. Click **Share App Link**.

**Expected:** something happens: the link is sent, or the user is told it can't be sent, or the email is validated.

**Actual:** nothing at all. No request, no message, no state change. The field and the button are decorative.

**Evidence:** [bug-10-share-app-link-no-action.png](evidence/bug-10-share-app-link-no-action.png)

**Suggested fix:** wire the button to a handler, or remove the block until it does something. A dead call to action is worse than none.

---

## BUG-11

**Phone validation accepts "-------" and creates the order**

| | |
| --- | --- |
| Severity | Medium |
| Area | Checkout validation |
| Environment | Chrome 159 desktop, logged in |
| Reproduced | Every time |

**Steps**

1. Add a product, open checkout.
2. Phone `-------` (seven dashes), city `Cairo`, address `12 Test Street, Giza`.
3. Choose Pay with Cash and click Place Order.

**Expected:** the phone field is rejected; there is no way to order with a phone number that can't be called.

**Actual:** the form is considered valid, the button enables, and the order is created with `Phone: -------`, visible on the Orders page. A courier would have no way to contact the customer.

**Evidence:** [bug-11-phone-dashes-accepted.png](evidence/bug-11-phone-dashes-accepted.png), [bug-03b-order-created-orders-page.png](evidence/bug-03b-order-created-orders-page.png)

**What I think is happening:** the rule is `/^[0-9+\s-]{7,15}$/`, which allows any 7 to 15 characters from that set, including a string of dashes.

**Suggested fix:** require digits, e.g. at least 8 digits after stripping separators, and reuse the stricter Egyptian phone rule the register form already has.

---

## BUG-12

**A stray "0" is rendered on products with no discount**

| | |
| --- | --- |
| Severity | Low |
| Area | Product cards |
| Environment | Chrome 159 desktop |
| Reproduced | Every time, 9 products in the catalog |

**Steps**

1. Open Products and go to page 2 (the TVs and laptops are there).
2. Look at the top-left corner of the cards for products whose discount price is 0 in the API.

**Expected:** no discount badge, nothing else changes.

**Actual:** a bare "0" is printed above the image on those cards. The DOM shows the anchor starting with a text node `0` before the image container.

**Evidence:** [bug-12-stray-zero-on-card.png](evidence/bug-12-stray-zero-on-card.png)

**What I think is happening:** `{hasDiscount && <span className={styles.discountBadge}>...}` where `hasDiscount` is computed with `product.priceAfterDiscount && ...`. When `priceAfterDiscount` is `0`, the expression evaluates to the number `0`, and React renders it.

**Suggested fix:** make the condition a real boolean, e.g. `const hasDiscount = Boolean(product.priceAfterDiscount) && product.priceAfterDiscount < product.price;`.

---

## BUG-13

**Cart quantity buttons have no accessible name**

| | |
| --- | --- |
| Severity | Low |
| Area | Accessibility |
| Environment | Chrome 159 desktop |
| Reproduced | Every time |

**Steps**

1. Add a product and open the cart.
2. Inspect the accessibility tree of the plus and minus buttons.

**Expected:** buttons announce what they do, for example "Increase quantity" and "Decrease quantity".

**Actual:** both buttons are unnamed. The accessibility tree shows two bare `button` nodes with no label, so a screen reader user hears "button" twice and cannot tell which one adds and which one removes. The Remove and Clear cart buttons next to them do have names, which makes the gap more confusing.

**Evidence:** accessibility tree read from the live page:

```
button " Remove" [ref=n1800]
button [ref=n1801]
StaticText "2"
button [ref=n1802]
```

**Suggested fix:** add `aria-label` to both buttons in `CartItem.jsx`.
