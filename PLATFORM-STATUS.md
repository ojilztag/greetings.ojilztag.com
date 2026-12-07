# Digital Greetings Platform — Development Scope

**Branch:** `feature/digital-greetings-platform`  
**Production branch:** `main` (unchanged)  
**Protected baseline:** `backup/master-final-2026-12-06` (unchanged)

## Implemented in this feature branch

- A separate Digital Greetings landing page at `/platform.html`; the existing Christmas & New Year generator remains at `/`.
- Searchable occasion directory with 28 occasion cards.
- Occasion filters for personal greetings, festivals, milestones, Kerala celebrations, and Hindu, Christian, and Muslim observances. Festival cards can appear in both their faith/region filter and the general festivals filter.
- Reusable browser-side card editor for the new occasion collections.
- Recipient and sender fields, editable greeting text, English/Malayalam language selection, and occasion-specific starter copy.
- Photo selection with zoom and horizontal/vertical positioning controls.
- Three visual styles, live canvas preview, PNG download, and native image share where supported with PNG download fallback.
- Responsive page layout and page-level search metadata.
- Existing Christmas and New Year category cards continue to open the original generator.

## Important implementation boundaries

- The new editor is currently browser-side. It does not save visitor photos or generated cards to Google Drive, does not write to Google Sheets, and does not connect to the existing Apps Script backend.
- The current editor uses a reusable generated card layout, not a catalogue of 100+ professionally art-directed templates per occasion.
- No new admin dashboard, central template-management system, analytics, visitor account system, or festival-date calendar has been added.
- Existing `Code.gs` and `Admin.html` are intentionally untouched. Do not run `setupGreetingsSystem()`; it is a potentially destructive setup/reset operation.
- Real-browser and physical-device testing is still required for photo selection, crop controls, canvas Malayalam rendering, PNG download, Web Share behavior, and responsive touch layout.
- Hosting and deployment configuration have not been changed. This branch is not live on the production domain.

## Release safety

The approved master backup and `main` are not modified by this branch. Review and test the feature branch first. Merge and production deployment require a separate explicit release decision and confirmation of the actual hosting/deployment path.
