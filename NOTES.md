# The Crafty Cookie — design concept notes

Unofficial design concept. Not affiliated with The Crafty Cookie.

## Sources used (accessed 2026-12-30 UTC)
1. Bakesy storefront given in the task: https://bakesy.shop/b/the-crafty-cookie
   - All 25 menu items and prices, cookie pricing and add-ons, deposit/balance terms,
     rush fees, 4% card fee, pick-up-only policy, typical Friday pick-up, closed Saturday,
     and the baker's self-description ("Mother, wife, Mimi, sugar artist; loves to travel,
     explore and enjoy the outdoors") come from this page, read as public text. No browser
     check was bypassed; the page text was readable.
   - Direct per-product Bakesy URLs were not exposed in the readable page text, so every
     order button links to the storefront itself rather than an invented product URL.
     An availability-calendar URL was likewise not exposed, so availability buttons also
     go to the storefront, where availability is managed.
2. WV Living, "Best of West Virginia 2025—Regional Winners":
   https://wvliving.com/best-of-west-virginia-2025-regional-winners/
   - Lists THE CRAFTY COOKIE, Mount Nebo, as the Mountain Lakes regional winner for
     Bakery, with Facebook handle @thecraftycookie72. This confirms the business identity
     and the Facebook handle used on the page.

## Design decisions and why they fit this bakery
- Warm cream "recipe card" paper with dashed stitching borders: the name is *Crafty*, so
  the site borrows from sewing/craft paper rather than a generic bakery template.
- Berry + lake teal + butter palette: a nod to the Mountain Lakes region and to vintage
  heart-cake piping, the bakery's most distinctive product line.
- Serif display type with handwritten accents mirrors a home baker's hand-lettered signage
  and her personal, family-first tone.
- The menu is the centerpiece, filterable by category, because the storefront's strength
  is its long, specific price list; every price is shown exactly as published, including
  "starting at" qualifiers and design-dependent notes.
- A cookie estimator turns her published per-dozen add-ons (extra designs, complicated
  designs, rush, 3+ dozen saving) into an interactive tool without inventing any pricing.
- Ordering terms (48-hour deposit, balance a week ahead, Friday pick-up, no delivery) get
  their own plain-language section and FAQ, since they are the questions a first-time
  customer most needs answered before ordering.
- Illustrations are original inline SVG (cookie, tiered cake, heart cake). No business
  photos were copied.

## Assets needing permission before commercial publication
- The business name, any logo, product/packaging photos, and social-media content belong
  to The Crafty Cookie and need the owner's permission. This concept uses none of her
  photos or logo; the cookie mark and illustrations are original to this concept.
- The WV Living award mention should be confirmed with the bakery before commercial use.

## Could not verify / deliberately left out
- Product photos: not extractable from the readable storefront text, so none are used
  rather than substituting stock or another bakery's photos.
- Customer testimonials/reviews: none found in the sources above, so none are shown.
- Street address, phone, email, opening hours beyond the Friday pick-up / closed-Saturday
  notes: not published in the verified sources, so omitted.
- Instagram or other social accounts: only the Facebook handle above is verified, so no
  other accounts are linked.
- Direct product and availability-calendar links: not exposed in readable page text;
  all order buttons go to the storefront (see Sources).

## Technical
- Single static HTML file, no build step, no visitor data collection, noindex/nofollow
  meta tag, responsive phone/desktop layout, reduced-motion support.
- Source ZIP contains index.html and this NOTES.md.
