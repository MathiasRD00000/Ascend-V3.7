# ASCEND 3.7 — Focused personal workspace

ASCEND 3.7 keeps the preferred V3.4 visual identity and the existing local-first application, but makes everyday use simpler. The home screen is focused on a user's Main Focus, one useful guide and a small daily check-in. Less-frequently used tools sit under **More tools** instead of competing for attention in the main navigation.

## Run it

This is a static browser app with no build step and no backend.

1. Extract the ZIP file.
2. Open `index.html` in a modern browser, or publish the folder to a static host such as GitHub Pages.
3. Existing ASCEND data remains in the browser under the `ascend-progress-v1` local-storage key.
4. Use **Settings** to change the existing appearance palette, edit personalization or export a backup.

## What changed in 3.7

- **Original V3.4 visual identity retained:** the existing layout foundation, typography direction, color palettes, cards and familiar workspace shell remain in place. V3.5's editorial redesign is not used.
- **Simpler home screen:** a focused Main Focus panel, one continue/start guide, a small daily check-in and three clear shortcuts replace the old carousel, multiple statistics, inspiration rail and duplicated dashboard content.
- **Simpler navigation:** primary destinations are grouped into Home, Explore, Daily Life and My Space. Less-frequently used tools are grouped under **More tools**. Mobile navigation uses Home, Guides, Routines and More.
- **Simpler guide library controls:** one search field, category and status dropdowns, and a sort control replace multiple rows of filter chips.
- **Focused guide reader:** a guide displays one chapter at a time. The complete 12-part guide remains available through the chapter menu and previous/next controls. The selected chapter is saved locally.
- **Existing guides retained:** all 13 topic-specific guides and the V3.4 chapter content remain available. This release focuses on clarity and navigation rather than replacing the educational material with generic filler.
- **Existing functionality preserved:** personalization, one Main Focus, routines, wellness notes, grooming, style, wardrobe, goals, product collection, progress, saved guides, step completion, appearance settings and backup import/export remain available.
- **No active photo feature:** future photo-assisted skincare guidance remains unimplemented. There is no image upload, scanner, AI endpoint or photo storage in this release.

- **Face & Skin hub:** a visual space for existing skin guides, researched product examples, and a visual wellbeing library.
- **Product examples researched:** illustrative options include a gentle cleanser, moisturizer and SPF50 face sunscreen. The cards use retailer images and links; current prices are not hard-coded.
- **Face & Skin Chat:** a curated, topic-based guide helper with session-only messages. It is clearly labelled as not being a live AI model because this static app has no backend or AI connection.
- **Visual tutorials:** includes gentle neck posture/mobility, eye comfort, eyebrow grooming and under-eye information, with links to healthcare sources.
- **Photo feature stays inactive:** no photo upload, face scanner or pretend analysis has been added.

## Project files

- `index.html` — app shell and script/style loading.
- `styles.css` — original ASCEND styling foundation.
- `app.js` — original local-first application behavior and storage model.
- `guide-catalog.js` — 13 guide records.
- `v3.js`, `v3.css` — personalization, onboarding and guide progress foundation.
- `v34.js`, `v34.css` — original V3.4 palettes, guide content and chapter reader.
- `v36.js`, `v36.css` — simplified navigation, focused dashboard, compact guide filters and single-chapter reading mode.
- `v37.js`, `v37.css` — visual Face & Skin hub, researched product examples and transparent guide chat.
- `docs/PRODUCT-RESEARCH.md` — source notes and selection rationale for example products and educational content.
- `docs/V3.7-CHANGELOG.md` — release summary.
- `docs/PHOTO-ANALYSIS-ARCHITECTURE.md` — future feature notes and privacy considerations.
- `docs/TEST-CHECKLIST.md` — manual acceptance checklist.
- `docs/V3.6-CHANGELOG.md` — release summary.

## Face & Skin chat and research

- The Face & Skin Chat is a curated, rule-based topic helper in this static release, not a live AI model. It points to existing guides and reviewed information.
- Chat messages are kept in memory for the current page session only and are not written to local storage.
- Product cards show researched examples, not universal recommendations or medical prescriptions. Current price and availability are checked at the retailer.
- Read `docs/PRODUCT-RESEARCH.md` for the source list and product selection notes.

## Data and privacy

- The application continues to use `localStorage` under `ascend-progress-v1`.
- V3.7 does not replace the V3.4 data model or storage key.
- Preferences, selected interests, Main Focus, guide step progress, bookmarks, recent guides, last-opened chapter and routines remain local to this browser.
- Existing JSON backups remain compatible because the underlying data structure is preserved.
- No account, analytics, server, AI model or photo upload is included.
- Existing remote editorial images and web fonts elsewhere in the application may require an internet connection; the core navigation and local data do not depend on them.

## Health and wellbeing content

Guides provide general educational information, not diagnoses or personalized medical advice. Content should remain age-appropriate and non-judgmental. For persistent, painful or worrying symptoms, ask a trusted adult and a qualified healthcare professional.

## Compatibility

ASCEND remains a static vanilla-JavaScript application. No package manager, build pipeline or backend is required. The Face & Skin Chat does not call an AI API. This ZIP workflow does not modify any GitHub repository or branch.
