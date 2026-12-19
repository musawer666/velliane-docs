---
layout: default
title: Product and cart
---

# Velliane product, collection, and cart pages

These are the pages where money changes hands, so they're built from blocks you can reorder rather than a layout you have to accept.

## The product page

The **Product information** section holds the gallery on one side and a column of blocks on the other. Drag blocks into the order your customers think in, remove what you don't need, and add sections above or below — an ingredient story under the buy buttons, say, or a routine builder at the foot of the page.

### Gallery settings

- **Gallery position** and **Gallery width** — left or right, and how much room the gallery takes relative to the information column.
- **Media shape** (arch, rounded, or square) and **Media ratio**, which can match your product cards or set its own.
- **Show thumbnails**, below the media or beside it.
- **Show badges** — sale, sold out, and new, from the same rules as product cards.
- **Enable image zoom** — a full-screen view of the photo.
- **Show breadcrumb**, and **Show sticky add to cart bar**, which appears after the buy buttons scroll out of view so a long, story-rich product page never strands a ready buyer.

The gallery handles the full range of Shopify product media: images, uploaded video, YouTube and Vimeo, and 3D models. Selecting a variant shows that variant's image, and focal points you've set in the admin are respected.

### Blocks

| Block | What it does |
| --- | --- |
| **Vendor** | The product vendor |
| **Title** | The product title, in three sizes |
| **Subtitle** | Your text, or the product's `custom.subtitle` metafield when you leave the text blank |
| **Price** | Price, compare-at price, and unit price, with toggles for the taxes and shipping note, the SKU, and Shop Pay Installments |
| **Text** | A short line in body, small, or eyebrow style. Add as many as you like |
| **Description** | The product description |
| **Variant picker** | Pills and swatches, or a dropdown. Swatches use the color or image set on each option value in the admin, and the selected value can show beside the option name |
| **Subscriptions** | Purchase options for products with selling plans, with savings and an editable note |
| **Quantity selector** | Quantity, respecting your inventory rules |
| **Buy buttons** | Add to cart in accent or detail color, dynamic checkout buttons, and the gift card recipient form |
| **Pickup availability** | Local pickup status for the selected variant, when you offer it |
| **Complementary products** | "Complete the ritual" pairings, 1 to 4 products |
| **Accordion** | Collapsible detail — ingredients, how to use, shipping. Add as many as you need |
| **Trust points** | Three icon-and-text reassurances |
| **Custom Liquid** and **app blocks** | Your code, or an app's block, right in the buying column |

A few blocks deserve a closer look.

**Accordions and metafields.** Each accordion can hold text you type once for every product, or it can pull from the product itself. If you leave **Content** empty and choose a **Product metafield** — `custom.ingredients`, `custom.how_to_use`, `custom.shipping`, or `custom.care` — the accordion fills itself per product, and an accordion with nothing to say stays hidden rather than opening onto an empty box. The template arrives with Ingredients, How to use, and Shipping and returns already wired this way. To use them, create those product metafields in **Settings > Custom data** and fill them in on each product. This is the single best hour you can spend on a skincare product page.

**Subscriptions.** If a product has selling plans — a refill every sixty days, say — the block shows one-time and subscription options with real prices and savings, and the choice carries through the cart and checkout. Selling plans themselves come from Shopify Subscriptions or a subscriptions app; Velliane presents them properly rather than inventing its own system.

**Complementary products.** The pairings come from the Search & Discovery app, where you choose which products complete which. Until you've set some up, the block shows a hint in the editor and nothing at all to customers. Single-variant pairings can be added in place; products with options link to their page.

**Buy buttons.** Dynamic checkout buttons (Shop Pay, Apple Pay, PayPal, and friends) are on by default, in their branded colors. On gift card products, the recipient form appears with email, name, message, and a send-on date. Sold-out variants disable the button honestly — Velliane doesn't include a back-in-stock waitlist, which is app territory.

**Price.** Unit pricing shows wherever you've set it up in the admin, here and on cards and in the cart, which matters for serums sold in two sizes. Shop Pay Installments appear when your store and the product are eligible.

## Collection pages and filters

A collection template has two sections: the **Collection banner** and the **Product grid**, and you can add more around them.

The banner shows the collection title, description, product count, and breadcrumb, each toggleable, with the collection image arched beside the text. You can override the image per template, choose its side and shape, or turn it off for a purely typographic header.

The grid gives you products per page, columns on desktop and mobile, and the two settings that matter most:

- **Enable filtering** — faceted filters for availability, price, product type, vendor, and variant options, with swatches when the filter values carry them. Active filters show as removable chips with counts, and on phones the filters open as a panel rather than eating the screen.
- **Enable sorting** — Shopify's sort options, including best selling and price.

Filters don't come from the theme alone. You choose which filters exist, and in what order, in Shopify's free **Search & Discovery** app; Velliane renders whatever you've configured, and the filter column doesn't appear at all until there's something to filter by. **Collapse filter groups** starts them closed, which suits stores with many filter groups and small catalogs less well.

Empty collections and filter combinations that match nothing both get a clear message and a way back, rather than a blank grid.

One honest note on speed of feel: filtering and sorting reload the page. They're Shopify's real faceted filters with real URLs, not an instant in-place update, so a customer on a slow connection will see the page refresh when they tick a box.

## Search

The header search opens a drawer with predictive suggestions as the customer types — products, collections, articles, and pages. The full search page has the same grid, filters, and sorting as a collection, a **Search products only** toggle if you'd rather leave articles and pages out, and a suggested collection for the searches that match nothing, because "no results" should still offer somewhere to go.

## The cart drawer

With **Cart type** set to Drawer, adding a product slides the cart in without leaving the page. Customers can change quantities and remove lines in place, and the drawer keeps itself honest about money: line-level and cart-level discounts show with their names, subscription choices stay attached to their lines, unit prices appear where they apply, and the subtotal is Shopify's number rather than the theme's arithmetic.

The drawer also carries a discount code field, the free shipping progress bar when you've enabled it, accelerated checkout buttons, and a link to the full cart page. It closes with the close button, the overlay, or the Escape key, and focus returns to whatever opened it.

## The cart page

The full cart adds what a drawer shouldn't try to hold: the order note, a summary with your own text, three editable trust points, and a suggested collection under a "Complete the ritual" heading. **Show suggestions even when the cart has items** decides whether those suggestions are a rescue for an empty cart or a standing invitation. The empty cart gets its own text rather than a shrug.

Discount codes work in both carts. The drawer and the cart page each carry a code field, so a customer can apply a code before checkout, see whether it actually applied, and remove it again; automatic discounts appear on their own as soon as they qualify. A code that doesn't apply gets a clear message rather than silence, and the totals always come from Shopify, so the cart can't promise a saving checkout won't honor.

## The other templates

- **Collection list** — every collection automatically, or add collection blocks when you want to choose and order them yourself. Product counts, descriptions, ratio, and shape are all yours to set.
- **Page** — an eyebrow, optional image, a readable content width, and an optional button. The content itself comes from **Online Store > Pages**.
- **Contact page** — the `page.contact` template pairs the form with contact detail blocks: email, studio hours, shipping questions, each with an icon and an optional link. The blocks start as prompts, so put your real email and hours in before launch.
- **Blog and article** — the blog can feature its first article, filter by tag, and control excerpts, dates, authors, and comment counts. Articles get a comfortable reading width, tags, share links, previous and next navigation, and comments when you've enabled them in the admin.
- **404** — a kind message, search, and products from a collection you choose, so a dead end still leads somewhere.
- **Password** — logo or shop name, an image beside the panel, your password message from **Online Store > Preferences**, and a newsletter signup for the people who arrive before you open.
- **Gift card** — the code, a QR code, and your logo or shop name, ready to print or save to a wallet.

Customer accounts and checkout are Shopify's own surfaces, so Velliane styles what Shopify allows and doesn't pretend to redesign the rest. The header carries Shopify's account component when customer accounts are enabled.
