---
layout: default
title: Getting started
---

# Getting started with Velliane

This page covers installing Velliane, understanding what the demo content is doing, and the order we'd replace it in. If you only read one page before launch, make it this one.

## Install the theme

1. Add Velliane to your store from the Shopify Theme Store. Shopify installs it as an unpublished theme, so your live store doesn't change yet.
2. In your Shopify admin, go to **Online Store > Themes**, find Velliane in the theme library, and choose **Customize**.
3. Work through the setup below while the theme is still unpublished. You can preview it at any time with the eye icon in the editor, and share a preview link with anyone who needs to see it.
4. When the store looks like yours, go back to **Online Store > Themes** and publish Velliane.

Velliane uses Shopify's drag-and-drop editor throughout. You won't need to edit code for anything in this documentation, and we'd rather you didn't — code edits can make future theme updates harder to apply.

## What a fresh install looks like

The home page arrives fully composed: a hero, marquee, trust strip, shop by concern, featured collection, routine builder, ingredient story, image with text, before and after, bundles, video reviews, testimonials, stats, featured blog, gallery, FAQ, and a newsletter signup. The header area holds an announcement bar and the header itself, and the footer area holds the footer.

That's a starting arrangement, not a requirement. Remove what your brand doesn't need — a shorter home page with real photography will always outsell a long one filled with placeholders. See [Sections](velliane-sections.md) for what each one does.

## The demo content switch

Velliane ships with a small set of bundled demo photos — a hero image, ingredient and texture shots, morning and evening ritual photos, and product photos for the demo catalog. They're there so you can judge the layout, spacing, and animation on a store that looks finished, instead of imagining it from gray boxes.

The switch lives in **Theme settings > Demo content**: **Show bundled demo photos when no photo is chosen**. It's on by default, and it follows three simple rules:

- **Your photo always wins.** The moment you pick an image in a section, the demo photo in that spot is gone. You don't need to delete anything.
- **Your products never borrow a photo.** The bundled product photos only appear for the exact demo products, and only while those products have no media of their own. A product you create will never show someone else's bottle.
- **Turning it off removes every bundled photo at once.** Sections without a chosen image fall back to Shopify's neutral placeholder graphics, which makes it very easy to see what still needs a real photo.

One more place the switch matters: if the featured blog section has no blog chosen yet, it shows three sample journal cards while demo content is on, so you can see the layout. Choose a blog with real articles and the samples disappear.

### When to turn it off

Turn it off once you've chosen your own images for the sections you're keeping, and definitely before you publish. Our suggested routine:

1. Replace the photos section by section, starting with the hero.
2. Switch demo content off and click through every template — home, a collection, a product, the cart, search, and your pages. Any placeholder graphic you see is a spot that still needs a photo or needs the section removed.
3. Leave the switch off. If you add a new section later, the placeholder will remind you to give it a real image instead of quietly filling it with a demo one.

## Replace the review placeholders

This part matters more than the photos, because Velliane deliberately doesn't ship with invented reviews.

The testimonials and video reviews sections arrive with placeholder blocks that say **"Add a real customer review here, with their permission"** (or "…quote…" for video), with "Customer name" in the name field and the rating set to 0, so no stars show. Nothing on a fresh install can be mistaken for real proof, and every placeholder is easy to find precisely because it reads like an instruction.

For each testimonial or video review block, either:

- Replace the quote, name, and detail with a real review you have permission to use, set the rating to what that customer actually gave you, and add their photo or video if they've agreed to it, or
- Delete the block.

If you don't have reviews yet, delete the sections for now and add them back when you do. A new brand without reviews looks honest. A new brand with glowing invented ones doesn't, and in many countries it's also against advertising rules. The stats section works the same way: it arrives with "00" placeholders, so only put in numbers you can stand behind. The before and after section is covered in [Sections](velliane-sections.md#before-and-after).

A note on review apps: Velliane's testimonial and video review sections are curated by hand in the editor. They don't collect reviews, send review request emails, or show star ratings on product cards. If you want collected reviews, use a reviews app and place its blocks on the product page — see [app blocks in the FAQ](velliane-faq.md#can-i-use-app-blocks-and-where).

## Products the theme picks for you

A few sections would rather show your real products than an empty state, so they fill themselves in when you haven't chosen anything:

- **Routine builder** — a step with no product chosen borrows one from your catalog (gift cards are never used as a skincare step). Choose a product for every step before launch, or the routine will recommend things you didn't intend.
- **Bundles** — a bundle with no products at all fills itself from your catalog the same way. As soon as you pick even one product, the bundle shows only what you picked.
- **Featured collection** — with no collection chosen, it shows your full catalog.
- **Featured product** — with no product chosen, it shows the first product in your catalog.

These fallbacks make a first preview look real, but they're guesses. Choosing the products yourself is a five-minute job that makes the whole page deliberate.

## A sensible setup order

1. **Products and collections first.** Velliane looks best with real titles, prices, and photography in place. Set up collections for your concerns and categories, because shop by concern and the featured collection tabs link to them.
2. **Menus.** Build your main menu and footer menus in **Online Store > Navigation**. Nesting a menu three levels deep is what turns the header dropdown into a mega menu — see [Header and footer](velliane-header-and-footer.md).
3. **Theme settings.** Colors, fonts, animations, favicon, and social links. Do this before fine-tuning sections, because sections inherit from it. See [Theme settings](velliane-theme-settings.md).
4. **Home page sections.** Replace photos, rewrite the sample copy in your own voice, choose real products, and delete sections you don't need.
5. **Product, collection, and cart pages.** Arrange the product page blocks, set up filters, and decide between the cart drawer and the cart page. See [Product, collection, and cart pages](velliane-product-collection-cart.md).
6. **The cleanup pass.** Turn demo content off, search the editor for the "Add a real" placeholders and the "00" stats, check the before and after disclaimer, and click through every template on a phone-sized preview.

## The starting copy

Every section arrives with short, instructional text that tells you what belongs in that spot — what the cleansing step should explain, say, or a reminder to only state an ingredient percentage your formula actually contains. It's guidance, not brand copy, and there are no claims in it to accidentally inherit: no shipping promises, no certifications, no customer counts. The demo store shows what a finished version reads like; your store should get your own words, and any claim you write should be one that's true for your products.
