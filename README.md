# Bridgewell Pixel – Google Tag Manager Template

Install the Bridgewell Pixel on your website with Google Tag Manager, without editing any code.

One template, two tag types:

| Tag type | What it does | Typical trigger |
|---|---|---|
| **Initialize** | Loads `pixel.js`, initializes the pixel with your Pixel ID and (optionally) sends a `PageView` event | All Pages |
| **Event** | Sends one event, e.g. `ViewContent`, `AddToCart`, `Purchase` | The page or action where the event happens |

## Installation

1. In Google Tag Manager, go to **Templates → Tag Templates → Search Gallery** and add **Bridgewell Pixel**.
2. Create an **Initialize** tag:
   - **Tag Type**: Initialize
   - **Bridgewell Pixel ID**: the Pixel ID provided by Bridgewell
   - Keep **Also send PageView event** checked
   - Trigger: **All Pages**
3. Create one **Event** tag for each event you want to track (see below), with the same **Bridgewell Pixel ID**
   and the trigger for that page or action.
4. Preview, verify, then publish the container.

> Use only **one** Initialize tag per page. If the container still has the older "Bridgewell Pixel Loader" tag,
> replace it instead of adding a second Initialize tag, otherwise the pixel is initialized twice and PageView may be counted twice.

> The Initialize tag always reports success to GTM, even if `pixel.js` fails to load (for example, blocked by an ad blocker).
> Do not rely on tag sequencing's "don't fire if the setup tag fails" to detect a failed pixel load.

## Initialize tag fields

| Field | Required | Description |
|---|---|---|
| Bridgewell Pixel ID | Yes | Your Pixel ID |
| User Login ID | No | The site's member ID of the logged-in user |
| Hashed Email | No | SHA-256 hash of the user's email |
| Hashed Phone Number | No | SHA-256 hash of the user's phone number |
| Is User Logged-in | No | `"true"` or `"false"`; not needed if any of the three fields above is set |
| Also send PageView event | No | Checked by default |
| Load cat.js utility library | No | Makes helper functions such as `catUtils.getPriceValue()` available |
| Enable declarative hooks (data-bw-api-hook) | No | Shown when **Load cat.js utility library** is checked. Starts cat.js's declarative hook scan, so `data-bw-api-hook` declarations on the page can push XHR/fetch responses to `dataLayer` without inline JavaScript. Leave unchecked unless the container uses such declarations |
| Prepare Third-party Data for Beacon | No | Check the events that will use the beacon mechanism (see **Use Beacon** below). If **Custom** is checked, its Custom Event Name is required and should match the Event tag's Custom Event Name |

## Event tag fields

| Field | Shown for | Description |
|---|---|---|
| Bridgewell Pixel ID | all | Required; the same Pixel ID as the Initialize tag |
| Event Name | all | `ViewContent`, `AddToCart`, `InitiateCheckout`, `Purchase`, `CompleteRegistration`, `Lead`, `Contact`, `AddToWishlist`, `Search`, `PageView`, `Custom` |
| Currency | AddToCart, AddToWishlist, InitiateCheckout, Purchase | Default `TWD` |
| Value | Purchase | Order amount |
| Transaction ID | Purchase | Order ID |
| Contents | ViewContent, AddToCart, AddToWishlist, InitiateCheckout, Purchase | Array of items: `[{item_id, categories, quantity, price}]`, usually built with a Custom JavaScript variable |
| Search string | Search | The search keyword |
| Custom Event Name | Custom | Required; e.g. `CartPage` |
| Conversion ID | ViewContent, AddToCart, InitiateCheckout, Purchase, CompleteRegistration, Lead, Contact, AddToWishlist, Search | The conversion ID provided by Bridgewell, if this event counts as a conversion |
| Use Beacon | all | Recommended when the page may navigate away right after the event. Also check the same event under **Prepare Third-party Data for Beacon** in the Initialize tag |

To count a page visit as a conversion (e.g. a thank-you page), fire the matching event on that page
(`Lead`, `Purchase`, `CompleteRegistration`, …) with its Conversion ID. `PageView` does not take a Conversion ID.

## Content Security Policy

If the site sets a Content Security Policy, allow these sources in addition to what Google Tag Manager itself needs:

| Directive | Sources |
|---|---|
| `script-src` | `https://img.scupio.com` |
| `connect-src` | `https://pixel-api.scupio.com` `https://u.scupio.com` |
| `frame-src` | `https://img.scupio.com` |

Only when third-party data forwarding is enabled for the Pixel ID:

| Directive | Sources |
|---|---|
| `script-src` | `https://dynamic.criteo.com` `https://s.yimg.com` `https://ad.tagtoo.co` |
| `connect-src` / `img-src` | `https://www.facebook.com` |

The template needs neither `'unsafe-inline'` nor `'unsafe-eval'`. For listeners that would otherwise need a
Custom HTML tag (for example XHR/fetch API listeners), load cat.js and check **Enable declarative hooks** so
cat.js runs the `data-bw-api-hook` declarations instead. If your policy relies on nonces,
add `'strict-dynamic'`: `pixel.js` creates further script tags itself, and those do not carry the nonce.

## License

Apache License 2.0, see [LICENSE](LICENSE).
