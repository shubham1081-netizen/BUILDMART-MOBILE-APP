# BUILDMART 2.1.0 — development changelog

## Storefront upgrade
- New mobile-first hero, branded search styling, category tiles, project-stage shortcuts and catalogue highlights.
- Product highlight cards are data-driven from the live in-app catalogue. Their add-to-cart and detail actions call the existing app functions.

## Catalogue expansion
- Added 30 additional product records with category, brand, unit, indicative price and specification/verification notes.
- Added catalogue initialization guard to remove an empty row and maintain stable array-index IDs.

## QA performed
- Parsed the catalogue declaration with Node.js and verified 6,869 product records after normalization.
- Checked the new storefront JavaScript with `node --check`.
- Android APK compilation, device installation, visual browser QA, payment testing, backend integration testing and real supplier inventory tests have not been performed.

- Marked all 30 new catalogue candidates as quote-only so indicative prices cannot be used for direct checkout; product detail and request-for-quote paths identify the item SKU.
