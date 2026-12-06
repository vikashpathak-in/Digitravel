# DigiTravel Discover implementation plan

## Current release
DigiTravel is a static, GitHub Pages website with an existing PWA shell. Discover is added as a separate page so the current flight, train, hotel, holiday and booking experiences remain isolated.

## Delivered in this release
- New `discover.html` page with responsive layout and DigiTravel branding.
- Navigation links from the main desktop and mobile menus.
- Starter destination cards with category filters.
- Link importer for HTTP/HTTPS URLs, including Google Maps and Eighty Days shared-list links.
- Place name suggestion from common Google Maps query/path patterns and Eighty Days list slugs; user confirmation is required before saving.
- Place category, collection and notes fields.
- Local saved-place collections, search, remove, source/map links and JSON export.
- Basic day-wise trip outline from a selected collection.
- PWA app-shell cache updated to include Discover.
- Sitemap entry added.

## Important technical boundary
GitHub Pages serves static files. A browser cannot reliably read arbitrary third-party pages because of CORS, authentication, anti-bot controls and provider restrictions. The first release therefore validates and saves the submitted URL and lets the user confirm the place name. It does not claim to extract every place from a Google Maps list or an Eighty Days private/shared page.

## Next production phases
1. **Server-side import service:** Add a Cloudflare Worker endpoint to resolve supported public Google Maps URLs and approved travel-page metadata. Use allowlists, rate limits, URL validation and SSRF protections. Do not fetch arbitrary private network addresses.
2. **Persistent accounts:** Add authentication and a database (for example Cloudflare D1) so saved places sync across devices. Keep user collections private by default and add explicit sharing controls.
3. **Map and routing:** Add a map provider with documented API terms, geocoding and route optimisation. Keep provider keys in Worker secrets, never in browser code.
4. **Trip planner:** Add date ranges, day assignment, travel-time estimates, budget inputs and manual reordering. Mark estimates clearly and require user verification.
5. **Eighty Days partnership:** Contact the Eighty Days team at tech@eightydays.ai to request developer/API documentation, embed options, data licensing and commercial partnership terms. No public API or partnership approval has been verified. Do not copy their curated destination content or scrape restricted pages.
6. **QA and release:** Test mobile layouts, URL edge cases, storage quota, malformed links, PWA offline behaviour, keyboard accessibility and browser privacy settings. Verify the published GitHub Pages URL after deployment.

## Partnership enquiry
Use the contact link on the Discover page to email tech@eightydays.ai. Ask whether they offer an official API, shareable collection integration, partner programme or approved deep-link/embed workflow, and request documentation and usage terms.
