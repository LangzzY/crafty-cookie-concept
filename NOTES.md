# The Crafty Cookie — design concept notes (revised entry)

Unofficial design concept. Not affiliated with The Crafty Cookie.

I accept section 9.

This replaces my earlier entry, per the updated must-haves: real logo and real product
photos first, no cream/serif template, no illustrated food.

## The one original idea
The site is her **order board**: every product is a pinned order ticket — real photo,
hand-stamped price — because that is literally how a one-woman custom bakery runs, and
the page ends at her Friday pick-up window, the ritual every order leads to.

## Sources used (accessed 2026-12-30 UTC, normal public access, no browser check bypassed)
1. Bakesy storefront https://bakesy.shop/b/the-crafty-cookie
   - Logo, location, 245 ratings, order-request link, availability link, category links,
     announcement ("I will no longer be taking orders for decorated sugar cookies — only
     printed ones"), layaway mention, about text, cookie pricing, deposit/balance/rush/
     card-fee terms, Friday pick-up, no delivery, text contact.
2. Bakesy category pages (real product photos + prices, item by item):
   - /category/cakes — 24 cake photos with names/prices
   - /category/cupcakes — 10 cupcake photos with names/prices
   - /category/cookies — printed announcement cookies $50, piped sugar cookies $55
3. Bakesy reviews page /reviews — 245 ratings; the six quoted reviews are verified-order
   reviews copied from that page (lightly trimmed with ellipses).
4. WV Living, "Best of West Virginia 2025—Regional Winners"
   https://wvliving.com/best-of-west-virginia-2025-regional-winners/
   - THE CRAFTY COOKIE, Mount Nebo, Mountain Lakes Bakery regional winner,
     Facebook @thecraftycookie72. Confirms identity vs. same-name bakeries.

## Photo and logo sources (each one)
All images are hotlinked from the bakery's own Bakesy static host
(static-production.bakesy.app), taken from the pages above:
- Logo: bi7ynuwbpw3x0j2fsz9i65q765md (storefront header)
- Hero mosaic: rd6ekx6bc3jtc5q5xxejiurndg6j (vintage heart), o844onke6he5ambqqwsaz38srfwr
  (stacked book), pgi4gbn0fvjt778d739f7x9krngc (fillable barrel),
  8wv6gxsvwprk7sq843l9nsij8vqc (printed cookies), eiuqu0v5he4gn69i6oyxdekuc08k
  (lemon blueberry) — all from /category/cakes except printed cookies (/category/cookies)
- Order-board tickets: the 36 photo IDs in index.html, each matched to the product name
  and price it sits under on /category/cakes, /category/cupcakes or /category/cookies.
- About photo: iarla2rk1odcl51lf2ki7w8gh43c (3-tier cake, /category/cakes)
No AI-generated, stock or drawn food anywhere.

## Design decisions
- Deep plum background, hot pink/mint/sun accents, heavy uppercase sans, hard shadows,
  slightly rotated pinned tickets with price stamps — deliberately the opposite of the
  cream/serif/rounded-card template, and closer to a busy sugar artist's board.
- Real photos fill the first screen (mosaic with product captions) before any headline.
- Her printed-cookies announcement gets its own banner instead of being buried, since it
  changes what customers can order.
- Category order buttons go to the matching Bakesy category pages; the main CTA uses her
  real order-request link; availability goes to the storefront (her Availability link
  points there). No checkout, payments or data collection; noindex meta tag; responsive.

## Assets needing permission before commercial publication
- Business name, logo, all product photos, review texts and storefront copy belong to
  The Crafty Cookie / their authors and need permission. They are used here only as the
  task directs, for this demonstration.
- WV Living award mention should be confirmed with the bakery before commercial use.
- No third-party libraries, fonts or images: system font stacks and hand-written CSS/JS
  only, so nothing else needs licensing. Original design, text and code are mine to assign
  under section 9.

## Could not verify / left out
- Street address and opening hours beyond Friday pick-up / closed Saturday: not in the
  verified sources, omitted. Instagram: not verified, not linked.
- Direct per-product Bakesy URLs: category pages expose category links, not product
  URLs, so buttons go to the matching category — nothing invented.
- The piped sugar-cookie listing ($55) still appears on Bakesy alongside the
  printed-only announcement; both are shown, with the announcement flagged.
