---
layout: default
title: FAQ
---

# Velliane FAQ

## What size should my photos be?

Upload the best version you have and let Shopify resize it. For the large images that matter — hero, products, collections, and blog — Velliane asks Shopify for several widths and lets the browser pick the right one for the screen. Small thumbnails and icons don't need that treatment, so they ship at one sensible size. Either way, a large original doesn't mean a slow phone. What matters more than size is shape and consistency.

| Where | Shape that works | Suggested original |
| --- | --- | --- |
| Hero, full bleed | Wide, with calm space where the text sits | 2400 × 1350 or larger |
| Hero, mobile image | Portrait | 1200 × 1600 |
| Hero, split, and image with text | Portrait, 4:5 | 1400 × 1750 |
| Product photos | Portrait, 4:5, the same crop for every product | 1600 × 2000 |
| Shop by concern cards | Portrait or taller | 1200 × 1500 |
| Before and after | Identical framing for both | 1200 × 1500 |
| Blog and gallery | Landscape, 4:3, or portrait for the gallery | 1600 × 1200 |
| Newsletter background | Wide and quiet, since a card sits on it | 2000 × 1100 |
| Logo | Transparent PNG or SVG-style artwork | At least twice the display width |
| Favicon | Square and simple | 512 × 512 |

Three habits make a bigger difference than any number in that table. Keep product photos on the same background with the bottle at the same height in the frame, because the arch crop rewards consistency and exposes its absence. Set a focal point in the admin when the subject isn't centered; Velliane respects it when crops change. And write real alt text — it's how a customer using a screen reader meets your products, and search engines read it too.

## Will the animations slow my store down?

They're designed not to. Velliane's movement is CSS transitions and a small amount of JavaScript, with no animation library to download. Images below the fold load lazily, the hero image loads first, and product and review videos don't preload. An autoplay hero video is the exception: it has to start right away, so the browser loads it immediately. Fonts swap in rather than blocking the page. The hero heading and photo are visible from the first frame, too — they move a little as they settle, but there's no delay or fade holding them back, because an entrance that hides the main content makes a fast page measure as a slow one.

That said, the theme is only part of your speed. The usual culprits, in order, are apps that load scripts on every page, a home page with twenty sections and forty photos, and uncompressed video in the hero. If the store feels heavy, try these before you blame the parallax:

1. Remove app embeds you're not actively using, especially pop-ups and chat widgets that load everywhere.
2. Shorten the home page. The demo arrangement shows everything Velliane can do; your store doesn't need all of it at once.
3. Keep hero video short and quiet, or use a photo.
4. Set animation intensity to Subtle if you'd simply prefer less movement. It won't change load times much, but it will change how fast the store *feels*.

We won't quote you a Lighthouse score, because yours depends on your catalog, photography, and apps. Measure your own store with Shopify's speed report and judge the theme on that.

## Can I use app blocks, and where?

Yes. App blocks work in the **Product information** section, the **Featured product** section, and **Rich text** sections anywhere. That covers the placements apps usually want: reviews under the buy buttons, a subscription widget in the buying column, a loyalty panel on a page.

For everything else, you have two routes. An app embed, switched on in **Theme settings > App embeds**, is how most apps add pop-ups, chat, and tracking. A [Custom liquid](velliane-sections.md#custom-liquid) section or block holds an embed snippet when an app gives you one. Prefer the app block or embed when the app offers it, because both come out cleanly if you ever uninstall.

One honest boundary: we support Velliane, and app developers support their apps. If an app block looks broken inside the theme, we'll happily tell you whether the theme is involved, but the fix usually belongs to the app.

## What doesn't Velliane do?

We'd rather you hear this from us than discover it after launch. Velliane doesn't include:

- **Collected reviews.** Testimonials and video reviews are curated by hand. Review collection, request emails, and star ratings on cards come from a reviews app.
- **Wishlists, quizzes, loyalty, or back-in-stock alerts.** These need customer data and email, which makes them apps rather than theme features.
- **A social media feed.** The gallery is curated in the editor.
- **Pop-ups and discount-for-email.** Your email app does this better and keeps the consent records.
- **Countdown timers, viewer counts, or low-stock pressure that isn't real.** This one is a choice rather than a limitation. Invented urgency is against Shopify's theme rules, and it isn't how a skincare brand earns a second order.
- **Quick view.** Cards offer quick buy for single-variant products and a "Choose options" link for the rest, but there's no pop-up product view. Skincare usually wants the ingredients and the how-to-use anyway, and those live on the product page.
- **Instant (AJAX) filtering.** Faceted filters and sorting are Shopify's real ones, and choosing a filter reloads the collection or search page rather than updating the grid in place. The result is honest and shareable as a URL; it just isn't instant.
- **Right-to-left languages.** Velliane ships in English and translates cleanly into other left-to-right languages, but the layout hasn't been built or tested for RTL scripts such as Arabic or Hebrew.
- **Custom font uploads.** Headings and body come from Shopify's font library.
- **Checkout redesign.** Checkout is Shopify's surface, styled in **Settings > Checkout**.

## Can I translate the store?

Yes, for left-to-right languages, and the theme won't fight you. Right-to-left scripts aren't supported yet, as noted above. Every word Velliane prints on its own — cart, search, filters, form labels, accessibility text — lives in the theme's language files rather than in the code, and the editor's setting labels are separate again. Velliane ships in English, so other languages are yours to add.

The practical route is Shopify's free **Translate & Adapt** app, which handles theme text, products, collections, and the copy you've typed into sections in one place. Add languages in **Settings > Languages** first. Once a second language or market exists, the language and country selectors appear in the footer and the mobile menu on their own.

Two things to check after translating: headings get longer in many languages, so look at the hero and the mega menu on a phone; and the italic accent word in the hero has to match the translated heading exactly, or it simply won't italicize anything.

## Do I need metafields?

No, but two sets of them make the product page considerably better, and neither requires code.

- `custom.subtitle` — a short line under the product title, also shown on product cards and in the featured product section. "50 ml · For dry and sensitive skin" does real work there.
- `custom.ingredients`, `custom.how_to_use`, `custom.shipping`, and `custom.care` — these fill the product page accordions per product, and empty accordions stay hidden.

Create them in **Settings > Custom data > Products**, as single-line text for the subtitle and rich text or multi-line text for the rest, then fill them in on each product. See [the product page](velliane-product-collection-cart.md#the-product-page) for how the accordions pick them up.

## Why is a section showing products I didn't choose?

Because a few sections would rather show your real catalog than an empty state. The routine builder borrows a product for any step you've left blank, an empty bundle fills itself, the featured collection falls back to your full catalog, and the featured product shows your first product. Gift cards are never borrowed as skincare steps. Choosing the products yourself always overrides the guess, and [Getting started](velliane-getting-started.md#products-the-theme-picks-for-you) lists each case.

## Why don't my filters, subscriptions, or pairings appear?

Each of these needs something set up in Shopify before the theme has anything to show:

- **Filters** come from the free Search & Discovery app. Configure them there and the collection and search pages pick them up.
- **Complementary products** ("Complete the ritual") are also chosen in Search & Discovery, per product.
- **Subscriptions** need selling plans, from Shopify Subscriptions or a subscriptions app.
- **Swatches** need a color or image set on each option value in the admin.
- **Pickup availability** needs local pickup enabled for a location, with stock there.
- **Follow on Shop** and **Shop Pay Installments** depend on your store's eligibility, which Shopify decides.

In every case Velliane hides the empty feature from customers rather than showing a hollow box, which is why the editor sometimes shows a hint that the storefront doesn't.

## Can I change the code?

You can, and it's your store. We'd still suggest exhausting the settings first, because code edits are the main reason theme updates become painful — an update can overwrite a change, or refuse to apply cleanly around it. If you do need something custom, a custom liquid section keeps it visible and removable, and duplicating the theme first gives you a way back.

Custom code also sits outside theme support. If a change you or a developer made breaks something, we can help you work out whether the theme is involved, but we can't maintain code we didn't write.

## How do updates work?

Shopify notifies you in the admin when a new version of Velliane is available, and the update carries your settings, sections, and content across. Themes with code edits may need the update applied manually, which is the practical reason for the advice above. Duplicate your live theme before a big update, preview the new version, and publish when you're happy.

## Getting help

If the theme isn't behaving the way this guide describes, see [Support](velliane-support.md), which says what's included and links to the support form. We reply within two business days, and critical bugs — the kind that stop customers from buying — jump the queue.

You'll get a useful answer faster if you include your store URL, the page where the problem shows up, what you expected, what happened instead, and a screenshot if it's visual. If the problem involves an app, name the app too.
