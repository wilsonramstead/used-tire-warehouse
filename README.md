# Used Tire Warehouse of FL — Demo Site

Single-page demo built for **Used Tire Warehouse of FL** (new & used tires, Hudson, FL).
Part of the Wilson's Websites demo-first pitch pipeline.

## Business
- **Name:** Used Tire Warehouse of FL
- **Address:** 8702 State Rd 52, Hudson, FL 34667
- **Phone:** (727) 809-3315 → `tel:+17278093315` / `sms:+17278093315`
- **Rating:** 4.6 ★ across 307 Google reviews
- **Web presence:** none currently (no existing website)
- **Category:** New & used tires, mounting/balancing, rotations

## Pitch angle
Warehouse-deep selection with a corner-shop heart. Real, review-backed stories carry it:
- Two tires mounted, balanced **and** rotated for **under $120 with a 30-day warranty** — even
  arriving ~20 minutes before close (Miss Nadine).
- Steered a customer who "would have paid anything" to the **cheaper** option, warmly (Sara Sims).
- Last-minute pre-road-trip tires made effortless (Olga Mat).
- Deep size stock ("we've got that here") is the hook — no invented owner names, team framing only.

The **30-day used-tire warranty** is review-backed and stated on the page. The **under-$120**
figure appears only inside Miss Nadine's testimonial, not as an advertised price.

## Deliverable
- `index.html` — self-contained, inline CSS + minimal JS, works from `file://` and with JS disabled.
- Live URL (after deploy): https://wilsonramstead.github.io/used-tire-warehouse/
- `og:url` is set to that GitHub Pages URL.

## Design system (unique to this build)
- **Palette — "Galvanized Warehouse":** asphalt-graphite `#1A1C1F`, warm concrete `#F4F2ED`,
  galvanized steel `#6E767E`, oxide-rust accent `#BF4A28` (deep `#98371C` for AA button text),
  brass-gold stars `#D9992F`. Industrial/warehouse flavor, distinct from the other tire demos.
- **Fonts:** display **Eczar** (serif), body **Cambay** (sans) — Google Fonts, pre-verified unused
  pairing. Cambay only ships weights 400/700 (both used); Eczar 400–800.

## Images (Unsplash — all HTTP 200, viewed for fit, globally unique across `websites/`)
- Hero (deep selection): `photo-1702146713922-613313be011d` — assorted stock of tires, many sizes/treads
- Selection texture: `photo-1477823986828-5aff156284aa` — dense woven stack of tires
- Warranty/honesty band: `photo-1753030148904-16130157a3e5` — dramatic tire-tread macro
- Location/detail: `photo-1751601397743-fed8bbfd2965` — fresh car-tire tread close-up

All four IDs were grep-checked against every `websites/*/index.html` and `README.md` and confirmed
absent elsewhere (0 collisions). Photography is a placeholder — swap for real shop photos after sale.

## Compliance checklist (AUTOMATION.md)
- ✅ `noindex` meta + `<!-- DEMO: remove noindex when site goes live -->`
- ✅ `tel:` / `sms:` links in correct E.164 format (`+17278093315`); no other phone formats present
- ✅ `og:title` / `og:description` / `og:url` (Pages URL) + absolute `og:image` + `twitter:card`
- ✅ LocalBusiness JSON-LD (`Store` + `AutomotiveBusiness`) with `aggregateRating` 4.6 / 307 + 3 reviews
- ✅ Footer credit "Website by Wilson Innovations" → https://wilsoninnovations.net
- ✅ NO fixed bottom call bar (sticky header carries click-to-call; fully visible at 390px)
- ✅ NO owner-shrine — company/team framing; first names appear only in testimonial quotes
- ✅ Long brand name wraps in mobile header (`white-space:normal`, `max-width:11em` ≤560px)
- ✅ Mobile guardrails: `overflow-x:clip`, `min-width:0` on grid/flex children, longhand padding
- ✅ Invented nothing — no hours, email, license, founding year, certifications, or 24/7 claim
- ✅ No contact forms (phone/text CTA only); IntersectionObserver fade-ins respect reduced-motion

## Domain
- Business has **no website**. `usedtirewarehousefl.com` is **available (~$11)** — clean, exact-match,
  recommended for launch. (Alternative options can be checked if preferred.)

## Status
Built — **not deployed, not committed** (per instructions). Ready for review before deploy.
