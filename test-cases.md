# Test cases: FreshCart

60 cases, run on 10 December 2026 against the live build.
**Pass** means I saw the expected result. **Fail** means I saw something else and wrote it up (the bug ID links to [bug-reports.md](bug-reports.md)). **Not run** means I didn't get to it, and I say why.

Result summary: 41 passed, 18 failed, 1 not run.

## Home and navigation

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-01 | Home page loads | Open the site root | Hero slider, category strip and a product grid render; browser console has no errors | Pass |
| TC-02 | Header navigation | Click Home, Products, Categories, Brands in turn | Each opens its page and the active link is highlighted | Pass |
| TC-03 | Unknown route | Open `#/this-page-does-not-exist` | 404 page with "Page not found" and a Back to Home link | Pass |
| TC-04 | Category and brand pages | Open Categories, pick Men's Fashion; open Brands, pick Nike | Category page lists its products; a brand with no products says so instead of breaking | Pass (22 products on Men's Fashion; the API really has 0 Nike products) |
| TC-05 | Footer app link form | Type a valid email in the footer and click "Share App Link" | Something happens: a confirmation, a validation message, or a request | Fail, [BUG-10](bug-reports.md#bug-10) |

## Search

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-06 | Search filters the loaded products | On Products, type "Laptop" | Only laptops are listed | Pass for the page: 1 result of the 40 loaded |
| TC-07 | Search covers the whole catalog | Same search for "Laptop" when the catalog has 5 laptops, one of them on page 2 | All 5 laptops are found | Fail, [BUG-04](bug-reports.md#bug-04) |
| TC-08 | Search with no match | Type a nonsense term | Empty state with the term and a hint, no products | Pass |
| TC-09 | Result count | Compare the "N results" line with the number of cards | They match | Pass |
| TC-10 | HTML in the search box | Search for `<script>alert(1)</script>` | Shown as text, nothing executed, no results | Pass |
| TC-11 | Search with pagination | On page 2, search for "Shawl" (all 5 shawls are on page 1) | The app finds them, or explains that search only covers the current page | Fail, [BUG-04](bug-reports.md#bug-04) |
| TC-12 | Clearing the search | Clear the search box | Full page of products comes back, count line disappears | Pass |

## Sort

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-13 | Price: Low to High | Choose it, then read the prices top to bottom | Prices never go down as you read down the page | Fail, [BUG-06](bug-reports.md#bug-06) |
| TC-14 | Top Rated | Choose it, read the ratings | Ratings descend: 5, 5, 5, 4.8, 4.7 ... | Pass |
| TC-15 | Sort covers the catalog | Price: Low to High on page 1, then page 2 | The cheapest product in the whole store is first overall; page 2 never starts cheaper than page 1 ended | Fail, [BUG-05](bug-reports.md#bug-05) |
| TC-16 | Sort survives pagination | Set a sort, then change page | The chosen sort still applies on the new page | Pass |

## Product detail

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-17 | Open a product from the grid | Click any product card | Product page with title, images, price, rating, category, related products | Fail, [BUG-01](bug-reports.md#bug-01) |
| TC-18 | Open a product URL directly | Paste a product URL, or refresh while on a product page | The product page loads | Fail, [BUG-01](bug-reports.md#bug-01) |
| TC-19 | Product page content | Check price, discount, rating count, category, subcategory | All fields show the product's real data | Fail, blocked by [BUG-01](bug-reports.md#bug-01) |
| TC-20 | Add to cart from the product page | Open a product, click Add to cart | Item added, badge updates | Fail, blocked by [BUG-01](bug-reports.md#bug-01) |

## Cart

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-21 | Add to cart as a guest | Hover a card, click Add to cart, not logged in | "Please login first" message, nothing added | Pass |
| TC-22 | Add to cart logged in | Same, logged in | Item appears, navbar cart badge shows a count | Pass |
| TC-23 | Add the same product twice | Click Add to cart on the same card twice | One line with quantity 2, total doubles | Pass (298 EGP for 2 x 149) |
| TC-24 | Increase quantity | Click plus | Quantity and total go up | Pass (3 x 149 = 447) |
| TC-25 | Decrease quantity | Click minus | Quantity and total go down | Pass (back to 298) |
| TC-26 | Decrease below one | Click minus at quantity 1 | Item is removed, empty state shows | Pass |
| TC-27 | Remove a line | Click Remove on the line | Line disappears | Pass |
| TC-28 | Clear the cart | Click Clear cart | Cart empties, confirmation message | Pass |
| TC-29 | Empty cart | Open the cart with nothing in it | Empty state with a Browse Products button | Pass |
| TC-30 | Item count on the cart page | Add 2 units of one product | Count next to the total matches the units | Fail, [BUG-08](bug-reports.md#bug-08) |

## Checkout

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-31 | Order total on checkout | Open checkout with 2 x 149 EGP in the cart | Total shows 298 EGP | Pass |
| TC-32 | Item count on checkout | Same screen, read the line next to the total | Count matches the units, and reads correctly for 1 | Fail, [BUG-08](bug-reports.md#bug-08) |
| TC-33 | Checkout with an empty cart | Empty the cart, open `#/cart/checkout` | Redirected away, or a clear message that there is nothing to pay for | Fail, [BUG-07](bug-reports.md#bug-07) |
| TC-34 | Submit with an empty form | Open checkout, try to submit | Blocked, with a reason the user can see | Pass (button stays disabled) |
| TC-35 | Invalid phone | Phone "abc", blur | "Enter a valid phone number" | Pass |
| TC-36 | Short city | City "C", blur | "City must be at least 2 characters" | Pass |
| TC-37 | Short address | Address "Hi", blur | "Please provide a more detailed address" | Pass |
| TC-38 | Phone with no digits | Phone "-------", fill the rest correctly | Rejected: it is not a phone number | Fail, [BUG-11](bug-reports.md#bug-11) |
| TC-39 | Cash order | Choose Pay with Cash, valid data, Place Order | Order created and the user lands on Orders with a confirmation | Fail, [BUG-03](bug-reports.md#bug-03) |
| TC-40 | Online payment | Choose Pay Online, valid data, Proceed to Payment | Taken to the payment page | Fail, [BUG-02](bug-reports.md#bug-02) |
| TC-41 | Order history detail | Open Orders for an order with 2 units | Each item shows its quantity, so the total adds up | Fail, [BUG-09](bug-reports.md#bug-09) |
| TC-42 | Payment method switch | Toggle between the two methods | Submit button label changes to match | Pass |

## Accounts

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-43 | Register validation | Fill name "QA", email "abc", phone "123", password "abc", confirmation "abcd" | One clear error per field, Create stays disabled | Pass |
| TC-44 | Register success | Valid data, click Create | Account created, redirected to Login | Pass |
| TC-45 | Login with a wrong password | Valid email, wrong password | "Incorrect email or password", stay on the page | Pass |
| TC-46 | Login success | Valid credentials | Lands on Home, navbar shows Wishlist, Orders, Logout | Pass |
| TC-47 | Logout | Click Logout | Back to Login, account-only links and icons disappear | Pass |
| TC-48 | Protected route while logged out | Open `#/cart` logged out | Redirected to Home | Pass |

## Wishlist and orders

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-49 | Add to wishlist | Hover a card, click the heart, logged in | Toast, heart fills, navbar wishlist badge shows 1 | Pass |
| TC-50 | Wishlist page | Open Wishlist | The saved product is listed with details and a Remove button | Pass |
| TC-51 | Remove from wishlist | Click Remove on the wishlist page | Item gone, badge clears | Not run (ran out of session before this one; the Remove button was present) |
| TC-52 | Orders page | Open Orders | Shows order id, deliver-to name, phone, address, paid, payment method, totals | Pass |

## Responsive (390x844)

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-53 | Home at phone width | Load Home at 390x844 | No horizontal scrolling, hamburger instead of the menu bar | Pass |
| TC-54 | Mobile menu | Tap the hamburger | Menu opens with all links, wishlist and cart icons, Logout | Pass |
| TC-55 | Products at phone width | Load Products | Two cards per row, search and sort usable, no overflow | Pass |
| TC-56 | Cart at phone width | Load the cart with an item | Price, quantity buttons, Remove, Clear cart and Checkout all usable, no overflow | Pass |
| TC-57 | Checkout at phone width | Load checkout | Fields and payment radios usable, no overflow | Pass |
| TC-58 | Footer at phone width | Scroll to the footer | Columns stack, payment logos and app links stay inside the screen | Pass |

## Cross-cutting

| ID | Case | Steps | Expected | Result |
| --- | --- | --- | --- | --- |
| TC-59 | Accessible names on the quantity buttons | Read the cart page with a screen reader or inspect the accessibility tree | Plus and minus buttons announce what they do | Fail, [BUG-13](bug-reports.md#bug-13) |
| TC-60 | Products with no discount | Look at cards where the discount price is 0 in the API | No discount badge, nothing else changes | Fail, [BUG-12](bug-reports.md#bug-12) |
