---
layout: default
title: Sections
---

# Velliane sections

Every section below can be added to any template that supports sections, in any order, as many times as the page needs. This guide explains what each one is for and the settings that actually change how it behaves.

A few conventions repeat everywhere, so we won't repeat them in every section:

- **Eyebrow, Heading, Text, Heading alignment** — the small caps line above the heading, the heading itself, an optional paragraph, and left or center alignment. Leave a field blank and it disappears cleanly.
- **Color scheme** — Default, Soft, or Accent, drawn from your [theme settings](velliane-theme-settings.md#colors).
- **Padding top and Padding bottom** — 0 to 140px each. Phones scale the padding down automatically.

## Hero

The hero comes in two layouts, and they suit different photography.

**Full bleed image** runs a photo or video edge to edge with the text over it. **Content position** places the text left, centered, right, bottom left, or bottom center, and a **Text alignment** setting handles the text itself. Because text over photography lives or dies on contrast, the overlay settings matter: **Text color** (light text pairs with a dark overlay, dark text with a light one), **Overlay style** (a gradient that protects the text side, or an even tint), and **Overlay opacity** from 0% to 90%. If your headline is hard to read, raise the opacity before you change the photo.

**Split with arched image** puts the text beside a tall arched photo on a color scheme background. It adds a few editorial touches: an optional smaller **Secondary image** overlapping the arch, a floating **Image caption**, and a large outlined **Background word** behind the layout. Leave any of them blank to hide them. **Image position** chooses the side.

Settings that apply to both:

- **Height** — Compact, Standard, or Tall. It controls the full bleed height and the split image size. Standard deliberately leaves the next section peeking into view, which quietly invites the scroll.
- **Image** and **Mobile image** — the mobile image is optional but worth it. A wide desktop crop often puts the subject behind the headline on a phone, while a portrait crop keeps it in frame.
- **Video** — a video replaces the image. Short, quiet loops work best. **Play video automatically** plays it muted and looping; turn it off and customers get playback controls instead.
- **Italic accent word** — type a word or phrase exactly as it appears in your heading, and Velliane sets it in italic serif in your detail color. It's the single fastest way to make the hero feel designed rather than typed.
- **Heading size**, **Detail line** (a small reassurance under the buttons), and two buttons, the first in your detail color or accent.
- **Show scroll indicator** with its own label, on the full bleed layout.

There are two presets when you add the section: **Hero** and **Hero, split**.

One detail you don't have to configure: the heading and the photo are visible from the very first frame. They settle into place with a short movement, but nothing waits behind a delay, a fade, or a clip before it can be seen — the two things a visitor came for shouldn't be the last things to arrive. The smaller pieces (eyebrow, buttons, caption) still arrive in reading order, and the whole entrance follows your [animation settings](velliane-theme-settings.md#animations).

## Routine builder

This is the section Velliane was built around. Morning and evening tabs hold an ordered routine, each step explains itself in plain language, and each step carries the one product you'd choose for it. Customers can add a single step, or add the full routine in one tap.

**Building the routine.** Each **Routine step** block has a **Time of day** (Morning or Evening), a **Step label** like "Cleanse" or "Protect," a heading, text, an optional **Tip**, and the **Product for this step**. Numbering happens automatically within each tab, so reordering blocks in the editor renumbers the routine for you. You can add up to 12 steps across both tabs, though four or five a side reads best — the whole promise of the section is that skincare doesn't need twelve steps.

**Choosing products.** Pick a product for every step. If you leave one blank, Velliane borrows a product from your catalog so the layout still reads properly (gift cards are never used), but a borrowed product is a guess, and it will happily suggest a clay mask as a morning cleanser.

**How buying works:**

- **Show quick add on each step** — single-variant products add straight to the cart. Products with options link to the product page instead, and sold-out products say so.
- **Show add the full routine** — one button adds one of each available product in the open tab. Sold-out steps are left out rather than blocking the whole routine. One caution, and the editor says it too: for products with options, the button adds the first available option. If a step's product comes in sizes or shades that matter, think about whether the first option is the one you'd want a new customer to receive.
- **Show routine total** — the total is calculated from the products in that tab, so it always matches your catalog and updates itself when prices change. There's no discount built into the button; if you want the full routine to cost less, create an automatic discount in **Discounts** and say so in the **Note under the total**.

Tab labels, introductions, and summary headings are all editable for morning and evening separately, so the section can just as easily be "Weekdays and weekends" or "For dry skin and for oily skin" if that's how your line works.

## Bundles

Curated sets of two or three products, with the set total calculated for you and a single add button. You can add up to six bundle blocks.

Each **Bundle** block takes an image, an optional badge, a heading, text, three product pickers, and a note. The section shows each product with its photo and price, totals them, and shows the compare-at total struck through when your products have compare-at prices. A few behaviors worth knowing:

- A bundle with no products chosen fills itself from your catalog so you can see the layout. Pick even one product and the bundle shows only your choices.
- If you don't choose an image, the bundle uses the first product's photo.
- If any product in the set is sold out, the button disables itself and says so, rather than adding a partial set.
- The button adds the first available variant of each product, so bundles work best with single-variant products.

Like the routine builder, the section doesn't invent a discount. If the set should cost less than its parts, create an automatic discount in Shopify and explain it in the bundle's **Note** — the discount will appear properly in the cart.

## Ingredient story

A photo beside a list of the ingredients that do the work, each with its level shown large. Up to eight ingredient blocks.

Each **Ingredient** block has a name, a **Percentage or level**, a benefit line, text, an icon (or none), and an optional link — handy for sending the name to a glossary page or a collection. Only show a percentage that matches your actual formula, or leave the field blank; the layout holds up fine without it. The section also has a **Note** under the list, which is a good place to be honest about what you leave out and why, plus an optional button.

The photo drifts gently with parallax when parallax is on, and the **Image caption** sits over it. Leave the caption blank to hide it.

## Shop by concern

Cards that start from the customer's skin rather than your product categories — "Dryness and tightness," "Dullness," "Sensitivity" — each linking to a collection you've curated for that concern. Up to eight cards.

Each **Concern** block takes a collection, an optional image, a kicker, a heading, text, and an optional link. The fallbacks are sensible: without an image the card uses the collection image, without a heading it uses the collection title, and without a link it goes to the collection. In practice that means a well-set-up collection needs almost no work here.

**Layout** offers a grid that becomes a carousel on mobile (the default, and usually the right answer), a grid everywhere, or a carousel everywhere. You also control columns on desktop, the image ratio including a tall arch, whether cards carry numbers, and whether they show the product count — counts come from the collection itself, so they're always true.

## Before and after

A drag-to-compare slider with the story of the routine beside it. **Before image** and **After image** each get their own label ("Week one" and "Week eight" by default), and you control the starting position of the handle, the image ratio and shape, which side the comparison sits on, and the hint under the slider. The slider works with touch, mouse, and keyboard.

Two things we'd ask you to take seriously:

1. **Use honest photos.** Same light, same angle, no filters on either one. Honest comparisons build more trust than dramatic ones, and most advertising rules require them.
2. **Keep the disclaimer.** The section ships with one — results vary, and these are cosmetics rather than treatments for a medical condition. Rewrite it in your voice if you like, but keep a version of it. It protects your customers from unrealistic expectations, and it protects you in most advertising reviews.

The **Detail heading** and **Detail text** are where the section earns its keep: name the actual routine behind the photo, including how long it took.

## Testimonials

Hand-curated quotes in a grid or carousel, up to twelve. Each **Testimonial** block has a rating from 0 to 5 stars (0 hides the stars), the quote, a name, a detail line, and an optional photo.

The blocks arrive as placeholders — "Add a real customer review here, with their permission," no stars, no invented names. Replace them with reviews you're allowed to use, or delete the section until you have some; [Getting started](velliane-getting-started.md#replace-the-review-placeholders) explains why this one isn't optional. If you want reviews collected automatically, that's a job for a reviews app; this section is for the handful of quotes you'd put on a postcard.

## Video reviews

A carousel of portrait video cards, up to twelve, each with a rating, quote, name, detail, and an optional featured product link. Each **Video review** block takes an uploaded **Video** or a **Poster image or photo** if you'd rather keep the card still. Videos don't preload, so a row of them won't slow the page down, and customers press play themselves.

Short, vertical, unscripted clips suit the layout best — the kind of video a customer would actually send you. The blocks arrive with the same plain placeholders as testimonials, and the same advice applies.

## Gallery

A photo grid for mornings, shelves, and small rituals — up to fifteen images, three to five columns on desktop, each image with an optional link and caption. The **Social link label** and **Social link** add a "Follow along" link under the grid.

This is a curated gallery, not an Instagram feed. Velliane doesn't pull posts from social platforms, because that needs an app and an ongoing connection; if you want a live feed, an app block in a rich text section or a custom liquid section will hold one.

## FAQ

Accordion questions, up to twenty, in one or two columns. **Open the first question** is on by default, which shows customers the section is interactive without making them guess.

The **Contact card** settings add a quiet card beside or under the questions — "Still wondering something?" with a link to your contact page. Answer the questions people actually email you about, and keep the answers as short as you'd write them in a reply.

## Newsletter

A signup card, with an optional background image that drifts gently behind it. Signups go to your Shopify customers with a `newsletter` tag, so Shopify Email and most email apps can find them immediately. You control the eyebrow, heading, text, a welcome note, the button label, the success message, and the fine print.

Velliane doesn't include a pop-up, a discount-for-email mechanic, or an exit intent. If you want those, your email app almost certainly does them better and keeps the consent records in one place.

## Marquee

The scrolling strip — complimentary shipping, small batches, refillable glass. Each **Text item** can carry an optional link, and the section repeats your items so even a short list fills a wide screen.

**Text style** offers letter-spaced caps, italic serif, or alternating, and there are two presets: the standard strip and a larger editorial one. You also choose the text size, separator icon, borders, and **Speed** from 1 to 10, where lower is calmer. The marquee pauses when someone hovers over it, and it stops entirely for people who prefer reduced motion.

## Stats

Up to six numbers with labels and supporting text, icons optional. Numbers count up when the row scrolls into view; prefixes and suffixes like "%" or "+" are kept, decimals and thousands separators survive, and anything that isn't really a number is left alone.

Only use numbers you can stand behind. "4 steps at most" and "2 minutes, morning and evening" are claims about your own routine and they're easy to defend. A percentage from a study you didn't run is not.

## Trust strip

Up to six quiet reassurances with icons — formulation, shipping, returns, refills. Each item can link its heading to a policy or story page. Leave the heading fields blank for a calm strip under the hero, or fill them in when the strip needs to stand on its own. Dividers and hairline borders are both optional.

The defaults are prompts, not promises — "State where you ship and how long it usually takes" and the like. Replace each one with something true about your store before launch; a reassurance you can't keep costs more trust than it earns.

## Featured collection

One collection, or several behind tabs. Choose a single **Collection**, or add two or more **Collection tab** blocks — cleansers, serums, and creams in one section. Tabs replace the single collection, a tab label left blank uses the collection title, and with tabs each panel's view-all button links to its own collection.

You control products to show (2 to 12), grid or carousel layout, columns on desktop and mobile, carousel arrows, the collection description, and the view-all button's label and style. With nothing chosen, the section shows your full catalog. Product cards inside it follow your global [product card settings](velliane-theme-settings.md#products).

## Featured product

A single product with room to breathe: gallery on either side, arched or not, thumbnails, description, quantity selector, and a **Highlights** list with one highlight per line. The product's video, external video, or 3D model shows in the gallery if it's the featured media, and products with options get a dropdown with prices and sold-out states.

The section accepts **app blocks** and **custom liquid blocks**, which makes it a good home for a reviews widget or a subscription offer. With no product chosen, it shows the first product in your catalog.

## Featured blog

Your journal on any page: choose a blog, show 1 to 9 posts, and toggle the date, author, and excerpt. Articles without an image borrow a demo photo while demo content is on, and a section with no blog chosen shows three clearly placeholder cards ("Your first article") for the same reason. Choose a real blog and both go away.

## Rich text

The flexible one. Blocks for an eyebrow, icon, heading, text, buttons, and a divider, in any order and quantity, plus **app blocks**. Headings have both a size and a heading level, so a page can look right and still make sense to search engines and screen readers — use Heading 1 once per page.

Two presets: **Rich text** and **Brand statement**, which is a narrower, centered version for a philosophy line.

## Multicolumn

Two to four columns of benefits, steps, or values. Each **Column** block takes an icon or an image (an image replaces the icon), an eyebrow, heading, text, and an optional link. Card style runs from plain to outlined to soft, and images can be arched. The **Image columns** preset turns on image placeholders so you can see the shape before you have the photos.

## Image with text

A photo and a story, with more craft than the name suggests: an optional smaller **Overlapping image**, a floating overlay card with a value and label ("4 — steps, morning and evening"), gentle parallax with its own toggle, a primary button and a secondary text link, and up to five **Feature** blocks with icons under the text.

Leave the overlay card fields blank if the photo should speak for itself.

## Related products and recently viewed

**Related products** uses Shopify's product recommendations on product pages when they exist, and falls back to a collection row when they don't. Choosing a collection yourself overrides both and turns recommendations off, which is useful when you'd rather curate. Grid or carousel, 2 to 12 products.

**Recently viewed products** remembers the last eight products a visitor looked at and shows them when they come back. The list is just product handles in the visitor's own browser local storage (under `velliane-recent`); nothing is sent anywhere, there's no tracking, pixel, or cookie behind it, the section stays hidden for first-time visitors, and it can't be added to the header or footer. Both sections arrive on the product template already.

## Contact form

A contact form you can place on any page, with an optional image beside it — the form centers itself when there's no image. Phone number and order number fields are both optional toggles, and there's a note under the form for response times or privacy lines. Messages arrive through Shopify's contact form, at the store email in your settings. The dedicated contact page template has its own richer version, covered in [Product, collection, and cart pages](velliane-product-collection-cart.md#the-other-templates).

## Custom liquid

A section that renders the Liquid or HTML you paste into it, full width or inside the page column, on any color scheme. It's there for app embeds, badges, and the occasional one-off.

Two honest cautions. Code in a custom liquid section is your code, so it isn't covered by theme support and it can slow a page down if it loads heavy scripts. And if an app offers an app block or an app embed, prefer that — it's easier to remove cleanly later.
