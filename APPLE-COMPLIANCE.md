# Apple marketing review — 4 December 2026

Scope: all 14 HTML pages, shared CSS/JavaScript, both SVG assets and five app icons in the existing public `fj-develop/support.html` repository. No additional apps or standalone Apple logos were found. Existing app descriptions, privacy-policy text, support content, copyright and legal links are retained.

## Official sources read before editing

- https://developer.apple.com/app-store/marketing/guidelines/
- https://www.apple.com/legal/intellectual-property/guidelinesfor3rdparties.html
- https://toolbox.marketingtools.apple.com/ (retrieved directly; the research browser could not open it)
- https://www.apple.com/legal/intellectual-property/trademark/appletmlist.html

## Artwork and layout

The existing SVG files match Apple's currently served original bytes. They were retained without alteration, recoloring, cropping, animation or filters.

| Local asset | Apple source | SHA-256 |
| --- | --- | --- |
| assets/app-store.svg | https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg | a26fc5b38380272c92e9019a2eb8b45542a66814b3e2b203772db8904b9fb99f |
| assets/mac-app-store.svg | https://developer.apple.com/app-store/marketing/guidelines/images/badge-download-on-the-mac-app-store.svg | 15111cd04380b58d95307dcb07f0b6b06304dbc7504c57fd9cdbf0a2f78e3a92 |

Each app card/detail layout has one graphical store badge. Additional platform choices use ordinary underlined text links, retaining their original product URLs. CashPath's detail page uses the Mac App Store badge for its separately listed Mac app. The other app detail pages use the App Store badge for their primary mobile product. Badge height is fixed at 40 CSS pixels with automatic width, 10 pixels of padding on every side and a 10-pixel gap to platform labels. Keyboard focus stays outside the artwork. Platform text does not use Apple logos.

The existing homepage credit notice was expanded and remains a single notice for the website. Every footer links to it. It credits Apple and its logo, the stores, referenced cloud/clipboard names and Cisco's IOS trademark, and states FJ Develop's independence. App feature headings now follow the page h1 with h2 headings.

## App Store link checks

All nine unique pre-existing platform URLs returned HTTP 200 with the expected product title. Every original URL, including its platform query, is retained on both the homepage and app page.

| App | Product ID | Advertised platform choices |
| --- | --- | --- |
| PawJournal Pet Health | 6764668005 | iPhone |
| CashPath Planner | 6775250504 | iPad; Mac with Apple silicon |
| KitchenFlow Meal Planner | 6801861495 | iPad; Mac with Apple silicon |
| RicePerfect | 6792460337 | iPhone; Mac with Apple silicon |
| TallyTick | 6829176757 | iPhone; Mac with Apple silicon |

The product-page compatibility sections confirm the advertised devices. CashPath lists a Mac requirement of macOS 26.4 or later and Apple M1 or later. KitchenFlow, RicePerfect and TallyTick list macOS 14 or later and Apple M1 or later, and identify their mobile design as not verified for macOS. Their existing compatibility links are retained; this review does not certify native Mac optimization or perform purchases/installations.

## Validation

- All 14 pages checked in the in-app browser at 320, 768 and 1440 CSS-pixel viewport widths: no horizontal overflow or broken images.
- Representative mobile, tablet and desktop screenshots inspected; 390-pixel mobile view also inspected.
- Loaded badges measured at 40 pixels high with their original proportions; official asset hashes verified.
- Every local link, fragment and asset resolves; all images have alternative text. Download links have app/platform-specific accessible names. Keyboard traversal between badge and secondary platform link checked; visible focus and skip links retained.
- Download URLs compared against the pre-change commit; privacy, support and terms main content compared against the pre-change commit and preserved.
- No existing website dark-mode implementation was present; the existing light appearance and app descriptions of their own dark-mode features remain.
- `git diff --check` passes. Repository visibility remains public; no settings changes are required.

Limitations: viewport checks use the in-app browser, not physical iPhone/iPad/Mac hardware or a Safari/Firefox browser matrix. No exhaustive screen-reader audit or Apple legal approval is claimed.
