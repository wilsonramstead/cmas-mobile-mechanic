# C.M.A.S Mobile Auto Repair — demo site

Single-page demo build for C.M.A.S Mobile Auto Repair, a mobile mechanic serving Davenport and the
Four Corners area of Polk County, Florida.

## Provenance

- **Wave:** 68 (lead index 7)
- **Built:** 2026-08-21
- **Tier:** 1 — Clean Slate
- **Business data:** Google Business Profile, supplied in the wave 68 manifest and re-verified live
  against the Google Places API before the build (phone matched exactly).
- **Live demo:** https://wilsoninnovations.net/cmas-mobile-mechanic/

## Facts used

- Phone: (813) 506-1651 — matches the number printed on the business's own GBP logo graphic
- Locality: Davenport, FL (see privacy note below)
- Rating: 5.0 across 16 Google reviews (every individual review verified at 5 stars)
- Hours: Mon–Sat 9:00 AM – 6:00 PM, Sunday closed — presented as posted, with call-ahead softening
- Reviews: 5 Google reviews, quoted verbatim, attributed first name + last initial, no dates shown
- Services (Brakes · Oil Changes · Diagnostics · Small Repairs) and the line "Honest Service You Can
  Trust" come from the business's own logo graphic on their GBP; CV axles are evidenced in a review
  and in the job photos

No invented facts: no email address, no founding year, no certifications, no pricing, no response-time
or warranty promises, no owner-personality section. The "free diagnostics from your driveway" line
appears only inside the verbatim customer review that says it — it is **not** used as a site promise
anywhere, because the offer has not been confirmed with the owner.

### Address privacy (deliberate)

The GBP address is a residential one and the service is mobile, so **no street address appears
anywhere on the site**: the JSON-LD `PostalAddress` carries locality/region/country only (no
`streetAddress`, no `postalCode`), there is no map embed, and every reference is service-area framing
(Davenport / Four Corners / ChampionsGate / Polk County / the Kissimmee edge).

## Images

All photography is the business's own, pulled from their Google Business Profile via the Places API —
**no stock images were used**, so there are no Unsplash photo IDs associated with this build.

| File | Subject |
| --- | --- |
| `img/hero-mobile-job.jpg` | Tool cases and scanner on a folding table beside a car with the hood up (hero) |
| `img/og-cmas.jpg` | Landscape crop of the hero for the link preview |
| `img/cmas-logo.jpg` | The business's own logo graphic from their GBP |
| `img/work-engine-bay.jpg` | Engine bay with intake and fuel rail exposed |
| `img/work-hub-brakes.jpg` | Front hub and knuckle with the rotor removed |
| `img/work-front-suspension.jpg` | Front end apart on a jack stand |
| `img/work-spark-plugs.jpg` | Used iridium plugs after removal |
| `img/work-oil-pan.jpg` | Oil pan scraped clean before resealing |
| `img/work-cv-axle.jpg` | Removed CV axle and lower control arm |
| `img/work-housing.jpg` | Cleaned housing on a shop rag on the work table |

Re-encoded with PIL, all ≤ 350 KB. Every image was inspected before shipping; the distant background
of the hero photo (neighboring houses, parked cars, a window decal) was given a feathered
depth-of-field blur so nothing identifying — no house numbers, no plates — is legible.

## Build notes

- Self-contained `index.html` (inline CSS + JS), mobile-first, verified at true 390px and 1440px with
  zero horizontal overflow and a no-scroll hero stack at 1440×900 and 1366×768.
- Fonts: Geologica (display) + Inter (body).
- Palette: white + deep indigo + signal lime.
- Scroll reveals are JS-gated and the page is fully readable with JavaScript disabled.
- All motion is gated behind `prefers-reduced-motion`.
- No fixed bottom call bar; the header call CTA (icon-only ≤600px) is the persistent contact
  affordance. No contact form.
- `noindex` is set while this is a demo — remove it when the site goes live.
