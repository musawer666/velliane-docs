---
layout: default
title: Theme settings
---

# Velliane theme settings

Theme settings control everything that should stay consistent across the store: colors, typography, layout, animations, the cart, product cards, and your brand details. You'll find them in the theme editor under the gear icon. Sections then pick from what you set here, which is why it's worth doing this page before you fine-tune individual sections.

## Colors

Velliane uses eight colors, arranged as pairs. Each background has a matching text color, so a section can change its mood without ever becoming unreadable.

| Setting | Where it appears |
| --- | --- |
| **Background** and **Text** | The default color scheme — most of the store |
| **Accent background** and **Accent text** | The accent scheme: footer, announcement bar, marquee, and any section you want to feel like evening |
| **Soft background** and **Soft text** | The soft scheme: a gentler wash for the routine builder, testimonials, newsletter, and similar pauses in the page |
| **Detail color** | The fine lines and small luxuries — eyebrows, icons, rules, italic accent words, hover underlines, badges |
| **Sale color** | Sale prices, sale badges, and discount lines in the cart |

Nearly every section has a **Color scheme** setting with Default, Soft, and Accent. Alternating them as you go down the home page is most of what gives Velliane its rhythm, so if a page feels flat, try changing schemes before you change anything else.

The defaults are a warm cream, a deep green, and a muted gold-brown detail. If you change them, check two things: that body text still has comfortable contrast against its background (aim for at least 4.5:1), and that your detail color stays legible at small sizes, because eyebrows and icons are small. A pale gold that looks elegant in a swatch can disappear on cream.

## Typography

- **Headings** — any font from Shopify's font library. The default is Playfair Display, and Velliane leans on its italics for accent words in the hero and the serif marquee style, so a heading font with a true italic will look most at home.
- **Heading size** — 90% to 140%. This scales every heading together, so the hierarchy stays intact.
- **Body** and **Body size** — the default is Work Sans at 100%, adjustable from 90% to 115%.

Velliane loads bold and italic styles for both fonts automatically when the font provides them. Custom font files aren't supported; Shopify's library is large, and staying inside it keeps loading fast and licensing simple.

## Layout

- **Page width** — 1100px to 1600px, 1360px by default. This is the content column, not the full-bleed sections like the hero image or marquee, which always run edge to edge.
- **Section spacing lives in each section.** Every section carries its own padding top and bottom, so there's no global slider to fight with them.
- **Image corner radius**, **Card corner radius**, and **Button corner radius** — three separate radii, because a pill button with softly rounded photos feels very different from square corners everywhere. Setting all three to 0 gives Velliane a much more architectural feel.
- **Image shape** — Rounded, Arch, or Square. The arch is Velliane's signature and applies to product cards and complementary product thumbnails; before and after, the collection banner, and the product gallery have their own shape setting if you want to mix. The split hero and the shop by concern cards are always arched — that shape is the theme's signature, not a setting.

On phones, section padding scales down automatically, so you don't need separate mobile spacing. Set the padding that looks right on desktop and check the phone preview once.

## Animations

Movement in Velliane is slow and quiet on purpose: sections fade and rise as they come into view, cards in a row arrive one after another rather than all at once, stat numbers count up, photos drift slightly inside their frames, and the marquee loops. Three settings control all of it.

- **Enable scroll animations** — the master switch. Turning it off also stops parallax, the stat count-up, and the announcement bar rotation, and everything simply appears in place.
- **Animation intensity** — Subtle, Standard, or Expressive. Intensity changes how far elements travel, how long they take, how much cards stagger, and how far parallax photos drift. Standard is the calm middle; Expressive is lovely on a brand-led home page and a bit much on a store where people come to reorder quickly.
- **Enable gentle parallax** — parallax on its own, for when you want the reveals without the drift. A few sections also have a per-section parallax toggle (image with text, for example), and the global switch overrides them all.

**Reduced motion isn't a setting, because it shouldn't be.** When a visitor's device asks for reduced motion, Velliane honors it automatically: reveals, parallax, count-ups, the marquee, and smooth scrolling all stop, whatever your settings say. Nothing is hidden or harder to use — content just arrives without moving. The theme also has a safety net that shows everything if the animation script ever fails to load, so a page can never sit blank.

## Cart

- **Cart type** — Drawer or Page. The drawer slides in when someone adds a product and keeps them on the page they were reading; the page sends them to the full cart. Most skincare stores do better with the drawer, because routines get built one step at a time.
- **Show free shipping progress** and **Free shipping threshold** — a progress bar in the cart drawer and on the cart page that fills as the subtotal grows. The threshold is a plain number in your store currency, and it's important to understand what it isn't: it doesn't create a shipping rate. Set the same threshold in **Settings > Shipping and delivery**, or the bar will promise free shipping that checkout won't honor.
- **Show order note** — lets customers leave a note with the order on the cart page.

See [the cart drawer](velliane-product-collection-cart.md#the-cart-drawer) for what customers see inside it.

## Products

These settings shape every product card in the store — collections, search, featured collections, related products, all of them.

- **Enable quick buy on product cards** — single-variant products get an add button right on the card. Products with options get a "Choose options" link instead, because adding the wrong size quickly helps nobody. On phones the button sits under the photo rather than hiding behind a hover that doesn't exist.
- **Show vendor** — off by default, since most Velliane stores are the brand. Turn it on if you carry several lines.
- **Show second image on hover** — the card crossfades to the product's second image. This is a quiet argument for making your second photo a texture or in-use shot.
- **Product image ratio** — Portrait (4:5), Square, or Natural. Natural keeps each photo's own proportions, which only looks intentional if your photography is consistent.
- **Show currency codes** — adds the currency code to prices, which helps if you sell in several currencies.

Cards also show badges automatically: Sale when a compare-at price exists, Sold out when the product can't be bought, and New when you tag a product `new`. If a product has a `custom.subtitle` metafield, the card shows it under the title — a good home for "50 ml · For dry and sensitive skin."

## Brand and social

- **Favicon** — the small icon in the browser tab. A square PNG with a transparent or solid background works best; Shopify serves it at 64×64, so keep the artwork simple enough to read at that size.
- **Instagram**, **TikTok**, **YouTube**, **Pinterest**, and **Facebook** — paste the full profile URL for each account you actually use. The icons appear in the footer, and any field you leave blank simply doesn't show an icon. There's no benefit to linking an account you don't post to.

Your logo isn't here, because the header, footer, and password page each have their own logo setting — that's deliberate, since a dark footer often needs a lighter version of the mark than a cream header does. See [Header and footer](velliane-header-and-footer.md).

## Demo content

One switch: **Show bundled demo photos when no photo is chosen**. It's explained fully in [Getting started](velliane-getting-started.md#the-demo-content-switch), including when to turn it off. Short version: your photos always replace the demo ones, your own products never borrow a demo photo, and you should switch it off before you publish.
