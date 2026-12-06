# OJILZTAG Greetings — Project README, Backup & Recovery Guide

**Live website:** https://greetings.ojilztag.com/  
**GitHub repository:** https://github.com/ojilztag/greetings.ojilztag.com  
**Production branch:** `main`

## Current stable backup — 5 December 2026

- **Backup branch:** `backup/stable-2026-12-05`
- **Backup commit:** `fd057172a646f653f867a414dc8ab7302f5dd40d`
- **Backup ZIP:** [Download the complete stable source backup](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/stable-2026-12-05.zip)
- This backup was created from the production `main` branch after the first-interaction music retry fix.
- The backup branch is a protected recovery reference. Do not edit, delete, or force-push it unless the owner explicitly requests it.

## Current application baseline

The current `main` branch retains the user-approved pre-later-photo-frame-update design baseline and includes the following source-level features:

- Christmas and New Year greeting-card generator.
- 100+ greeting templates and template selection.
- Photo selection, crop/position handling, and greeting preview.
- Recipient name, sender name, and greeting message fields.
- Greeting generation and share flow, including the browser fallback when native file sharing is unavailable.
- Christmas background audio from `christmas-background.mp3`.
- Music control button with a fixed 5% playback level; no public volume slider.
- Background music is limited to 16 seconds per playback and does not loop; the existing mute prompt appears at approximately 7.5 seconds.
- Automatic music-start attempt on the first user interaction (touch, pointer, click, or keyboard).
- First-interaction retry handling: listeners remain active until playback is confirmed; if a browser rejects playback, a later user gesture can retry.
- Clean, closed photo shapes; the later collage/split-frame experiments are not part of this baseline.
- Responsive mobile layout.

**Important browser limitation:** browsers and mobile operating systems control autoplay permissions. The site can request playback from a user gesture, but no website can guarantee sound if the browser blocks audio, the device is muted, or the media file cannot load. If automatic playback does not begin, use the visible **Play Christmas Bells** control.

## Repository files

| File | Purpose |
|---|---|
| `index.html` | Public greeting-card website, UI, templates, photo handling, share flow, and music logic |
| `christmas-background.mp3` | Christmas background music asset used by the frontend |
| `ojilztag-christmas-logo.png` | Website logo |
| `Code.gs` | Google Apps Script backend for connected server-side features |
| `Admin.html` | Admin interface used by the Apps Script project |
| `CNAME` | Custom domain configuration for GitHub Pages |
| `README.md` | Project notes, backup references, and recovery instructions |

## Deployment and testing status

The latest source changes have been committed to GitHub and the relevant music code has been re-fetched from `main` to verify that the changes are present.

This is **source-level verification only**. It does not prove that every function has been tested in a live browser. In particular, audio playback must be checked on real mobile browsers because autoplay policies differ by browser/device. Also test photo upload, crop, preview, generation, sharing, templates, and the Apps Script-connected features before treating the whole production system as fully browser-tested.

## Final source audit — 5 December 2026

Latest reviewed production commit: `46fbe84e60c3da2e4ae13a8403e47d3b6df97385`

The final source-level audit confirmed:

- Public page, Apps Script source, Admin page, logo, background music asset and custom-domain file are present in the repository.
- `index.html`, `Code.gs` and `Admin.html` pass JavaScript syntax parsing.
- The template and photo-shape catalogues retain their 100-item integrity guards.
- The two user-approved share-message placements remain present.
- When native image sharing is unavailable, the share action now shares/copies the greeting message and website link instead of silently switching to an image download.
- The music prompt now appears at approximately 7.5 seconds; **Yes** mutes the current playback and **No** lets it continue. Neither choice is persisted across visits.
- The Apps Script source and Admin page were not modified in this update. No Drive files, spreadsheet rows, Script Properties, credentials or Apps Script deployments were changed.
- The protected stable backup branch remains unchanged.

**Not live-tested:** this environment could not open the production website or Apps Script web-app endpoint. Therefore photo upload, Drive writes, live analytics, Admin sign-in, actual mobile rendering, real WhatsApp/native sharing, audio playback and GitHub Pages deployment completion still require a real browser/device check. No workflow run was returned for the latest commit, so deployment success is not claimed.

## Latest corrective source audit — 5 December 2026

Latest reviewed production commit: `0aec5dda348df26a42eab9dfa4f3f6fd3c0d42a0`.

This update follows the user's fixed-volume and photo-frame requirements:

- Removed the visible music volume slider and its input handler; playback volume is fixed at 5%.
- Disabled music looping and enforce a 16-second maximum playback duration. The existing Yes/No mute prompt remains at approximately 7.5 seconds.
- Restored the five quick frame variations whenever the template selection resets the photo-shape grid.
- Fixed the Square quick-frame preview and made the Template Default preview follow the active template's frame.
- An explicitly selected photo shape now replaces a template's dual-photo layout so the selected silhouette is the single active photo frame.
- The 100-shape catalogue remains in place. JavaScript syntax checks passed for `index.html`, `Code.gs`, and `Admin.html`; the 100-item catalogue integrity guard remains present.
- The `backup/stable-2026-12-05` branch remains unchanged. `Code.gs`, `Admin.html`, Drive, Sheets, Script Properties and Apps Script deployments were not modified.

**Verification limit:** this was a source-level audit and targeted logic check, not a live browser/device test. Mobile touch interaction, actual audio playback, image upload/cropping, native sharing, GitHub Pages deployment and Apps Script-connected workflows still require real-device verification.

## Safe recovery procedure

If a future change breaks the website:

1. Keep the current `main` branch untouched until the issue and intended recovery point are confirmed.
2. Open the [stable backup branch](https://github.com/ojilztag/greetings.ojilztag.com/tree/backup/stable-2026-12-05) and confirm its latest commit is `fd057172a646f653f867a414dc8ab7302f5dd40d`.
3. Download the [stable backup ZIP](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/stable-2026-12-05.zip) if a local copy is needed.
4. Restore only after confirming that this is the intended recovery point. Do not overwrite newer approved work without authorization.
5. After restoring, wait for GitHub Pages to deploy, then test the public website on mobile and desktop.

### Restore with Git (advanced)

Run these commands only after confirming the exact backup commit and understanding that the final push replaces the current remote `main` history:

```bash
git fetch origin
git checkout main
git reset --hard fd057172a646f653f867a414dc8ab7302f5dd40d
git push --force-with-lease origin main
```

Do not run a force push as a routine fix. Prefer a reviewed revert or a new corrective commit whenever possible.

## Deployment verification checklist

- [ ] GitHub Pages deployment for the intended commit completes successfully.
- [ ] `https://greetings.ojilztag.com/` opens on mobile and desktop.
- [ ] Templates load, shuffle/selection works as intended, and the preview renders.
- [ ] Photo selection, cropping, positioning, and preview work.
- [ ] Recipient, sender, and greeting text appear correctly on the generated card.
- [ ] The first screen touch/click attempts to start Christmas music.
- [ ] If the first audio attempt is blocked, another touch/click retries; the music button also starts/stops or unmutes playback.
- [ ] Confirm the music plays at the fixed 5% level and stops at 16 seconds.
- [ ] Sharing works, with the supported fallback on browsers that cannot share image files.
- [ ] Apps Script-connected upload/admin/analytics functions are tested separately.

## Backup scope and Google-side data

The GitHub branch and ZIP archive back up repository files only. They do **not** back up:

- Google Drive photos or uploaded user files.
- Google Sheets records.
- Apps Script project properties, secrets, credentials, or deployment versions.
- Live Apps Script deployment configuration.

Those resources need a separate owner-controlled backup from Google Drive, Sheets, and Apps Script. Do not run reset or installer functions just to create a backup.

**Destructive-function warning:** the existing `setupGreetingsSystem()` function in `Code.gs` has previously been identified as destructive because it can trash app-owned Drive storage and delete Script Properties. Do not run it for routine maintenance or source backup.

Changes to `Admin.html` in GitHub do not automatically update the HTML file inside the Apps Script editor. Any Apps Script source update or redeployment must be handled separately and only when authorized.

## Historical recovery references

Older snapshots remain useful for historical comparison, but they are **not** the current stable backup:

- [4 December pre-audit backup branch](https://github.com/ojilztag/greetings.ojilztag.com/tree/backup/pre-audit-2026-12-04) — older repository snapshot.
- [Older protected snapshot commit e79eab8](https://github.com/ojilztag/greetings.ojilztag.com/commit/e79eab8ce9ce9b0e230936b6bcaee215a59e44d8) — historical version, not the current music-enabled baseline.

For recovery of the current approved application baseline, use **`backup/stable-2026-12-05`**.

---

**Project owner:** OJILZTAG.COM  
**Current stable backup:** `fd057172a646f653f867a414dc8ab7302f5dd40d`

## Shared photo-shape and card-template interaction rules (2026-12-05)

The Photo Shape chooser and Card Template chooser follow the same interaction contract:

1. Show only the first 10 visible choices on initial load. For photo shapes, this is five quick presets plus the first five catalogue shapes; the counter reflects the 100 catalogue shapes, not the five presets.
2. Each “Load More” action appends the next 10 catalogue entries, without changing the current selection or jumping to the preview.
3. Selecting any quick photo preset, catalogue shape, or card template applies the selection to the greeting card, then collapses both chooser lists to their first 10 visible choices. The selected shape/template remains the active choice even when it is outside the visible first 10; the selected photo shape is also identified in the shape status line.
4. After a deliberate shape or template selection, smoothly scroll to the Greeting Card Preview so the applied result is visible.
5. Opening or using photo upload/crop, or navigating between controls, must not silently reset or replace the selected shape/template. A selection changes only when the visitor explicitly chooses another shape or template (including “Template Default”).
6. Changing a template preserves the explicitly selected photo shape; changing a photo shape preserves the selected template.
7. The two chooser lists use the same reset, selection-preservation, and preview-navigation rules.

These are shared product requirements and must be preserved in future edits. Do not change one chooser independently of the other.

## Current sharing rule clarification — 5 December 2026

The active public UI has one sharing action: **Share Greeting**. The public flow must share the greeting-card website link and its existing promotional message only. It must not expose or invoke a card-image download, and it must not switch to native image-file sharing. The unused frontend download helper has been removed. Older audit notes and historical checklist entries mentioning download/image-file sharing describe earlier states and are superseded by this rule.

The visible message limit remains 160 grapheme clusters, matching the current input counter and enforcement code. Do not change it without a specific owner instruction.


## Current interaction and music corrections — 5 December 2026

This section records the latest owner-requested behavior and supersedes older chooser/music notes above where they conflict:

- Quick Shape Presets remain in their own expandable card, visually separate from the 100-shape catalogue. Opening that card scrolls it into view; choosing a preset redraws the card and returns the visitor to the greeting-card preview.
- The selected card template remains the primary design. Changing a photo shape changes the photo-frame silhouette only; it must not replace the template artwork, palette, typography, message area, or original photo composition. Changing templates retains the explicitly selected photo shape and fits it to the newly selected template's photo area.
- The template and photo-shape catalogues keep the latest interaction behavior: loading more appends choices; returning from preview preserves the loaded count; switching between the Template and Photo Shape sections resets only the inactive catalogue to its first batch.
- Background audio uses the repository asset `christmas-background.mp3` (present in the repository), is explicitly loaded on the first user gesture, plays at a fixed 5% volume, and stops after 16 seconds. A one-time-per-page Yes/No prompt appears at approximately 7.5 seconds; Yes mutes the current playback and No allows it to continue.
- Mobile autoplay is browser-controlled. The visible Play Christmas Bells button remains the manual fallback. Source inspection cannot confirm audible playback on a specific handset; that still needs real-device testing.

The source updates for this correction are committed to `main`. This is a source-level record, not a claim that all mobile/browser flows have been live-tested.


## Owner-approved project history and recovery snapshot — 6 December 2026

This section is the latest source-of-truth record for the December 6 UI, catalogue, pagination, and backup decisions. Where older notes in this README describe different chooser behavior, this section supersedes them.

### Full repository backup

- **Backup branch:** [backup/stable-2026-12-06](https://github.com/ojilztag/greetings.ojilztag.com/tree/backup/stable-2026-12-06)
- **Snapshot source commit:** `129d1d1f0b3d51ea4e5403bde59b08dfb63daf97`
- **Snapshot ZIP:** [Download the complete repository snapshot](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/stable-2026-12-06.zip)
- The backup branch was created from the production `main` commit above. It preserves the repository files and assets as they existed at that exact commit.
- Keep this branch as a recovery point. Do not edit, delete, or force-push it unless the owner explicitly asks.

### User-approved UI history

1. Removed the separate card-preview popup. The greeting card remains previewed inline.
2. Added Previous and Next controls in one row above the share action.
3. Changed the main share action label to **Share This Greeting**.
4. Added **Try Another Template or Shape**. It opens both selection sections and scrolls to the selection area; it does not clear either current selection.
5. Moved that button to the former **PREMIUM HIGH-RESOLUTION PORTRAIT GREETING** label position. Removed the old lower duplicate button.
6. Styled the ready status as a centered rounded message box. Its final visible text is **✓ Greeting card is ready.** The longer “You can now share the link” wording was removed.
7. Arranged the creation controls in this order: Add a Photo; Choose Card Template; Choose Photo Shape; Recipient’s Name; Your Name; Choose or Edit Greeting; Review & Share; Share This Link.
8. Simplified frontend helper copy: removed the optional labels, the “comma will not appear” note, and the visible 160-character counter/helper text. The 160-grapheme input limit remains enforced internally.

### Template and Photo Shape catalogue rules — authoritative

The Template and Photo Shape catalogues are linked by the following rules. Preserve the same behavior in both catalogues; do not implement one side differently.

- Both catalogues load progressively in batches of 10. “Load More” appends the next 10 and updates its own count.
- If the visitor has loaded many Templates (for example, 50) and then deliberately chooses a Photo Shape, reset the Template catalogue's visible pagination to the first 10. Keep the chosen Template selected and visible even if it is outside those first 10.
- If the visitor has loaded many Photo Shapes (for example, 50) and then deliberately chooses a Template, reset the Photo Shape catalogue's visible pagination to the first 10. Keep the chosen Shape selected and visible even if it is outside those first 10.
- Choosing a new Template applies that Template's own default photo-frame concept. The selected Template must remain selected; its default Shape state and visible Shape selection summary must stay synchronized.
- Choosing a Shape changes the photo-frame selection while preserving the selected Template.
- The selected item must never disappear, become hidden, or be visually represented as unselected merely because the other catalogue was reset. A selected item beyond the first 10 is pinned visibly alongside the first batch until the visitor loads enough batches to naturally include it; rendering must not create duplicate buttons.
- Navigating to Review / Preview and returning must **not** reset the loaded count in either catalogue. Review navigation may collapse the accordions, but it must preserve the current pagination and selection.
- Merely opening, closing, or minimizing an accordion must not reset its catalogue. Pagination reset is triggered by an explicit selection in the other catalogue, not by accordion visibility.
- Never reset both catalogues as a side effect of Review / Preview navigation.

### Catalogue integrity and content audit

- The source contains 100 Template entries, 100 Photo Shape IDs, and 100 Photo Shape display names.
- The December 6 source audit found no duplicate Template mood labels, no duplicate Shape display names, and no duplicate Shape IDs.
- Template concept copy was diversified using each Template's mood and design concept. A uniqueness guard was added for the 100 Template concepts.
- The visible Load More counts refer to the 100 catalogue entries. Quick Shape Presets remain a separate convenience set and are not counted as part of the 100 full-catalogue shapes.

### Source commits and deployment record

- `59707ca9005cbaa2103ecfbb652b2800a59318da` — initial catalogue reset behavior and frontend helper-copy cleanup.
- `8a07a53dcf7df4f85809fe00342adeb8a7527fd1` — removed the remaining optional label.
- `563146fe30a22d4a398f2a29ec503745c6bc88ea` — began preserving pagination and pinning selected items; its workflow was cancelled when a newer commit superseded it.
- `129d1d1f0b3d51ea4e5403bde59b08dfb63daf97` — corrected Template-to-Shape reset order so the new Template's default shape is set before the first 10 Shape options are rendered. GitHub Actions completed successfully for this commit.
- The final source check confirmed: Review navigation does not reset pagination; accordion toggle does not reset pagination; selected Template and Shape are pinned when outside the first 10; Load More avoids duplicate entries.
- Successful GitHub Actions workflow for the latest production source at snapshot time: [run 47601930454](https://github.com/ojilztag/greetings.ojilztag.com/actions/runs/47601930454).
- This records source and deployment workflow status. It is not a claim that every mobile browser, photo upload, share, or card-rendering path has been manually tested on physical devices.

### SEO and verification history

- Added the Google Search Console HTML verification file `google472d00de5a72479b.html`; the owner confirmed Search Console showed ownership auto-verified.
- Added and submitted `sitemap.xml`; the owner confirmed Search Console reported successful submission and one discovered page.
- Submitted the homepage for indexing; Search Console confirmed the URL was available to Google and the indexing request was accepted. This is an indexing request, not proof that Google has indexed the page.
- Added `favicon.svg` and its links in `index.html`; the relevant GitHub Actions deployment completed successfully.

### Backup scope and exclusions

The `backup/stable-2026-12-06` branch and ZIP preserve the Git repository snapshot only. They do not back up live Google Drive user photos, Google Sheets records, Apps Script Script Properties/secrets, or the currently deployed Apps Script runtime/configuration. Those require a separate owner-controlled Google-side backup. Do not run destructive setup/reset functions to make this repository backup.

### Recovery

Use the [6 December 2026 backup branch](https://github.com/ojilztag/greetings.ojilztag.com/tree/backup/stable-2026-12-06) or its [ZIP archive](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/stable-2026-12-06.zip) to recover the exact snapshot. Review the intended recovery point before restoring; do not force-push the backup branch or overwrite newer approved work without explicit owner authorization.


## Latest owner-requested correction — selection visibility and catalogue reset (6 December 2026, 03:33 IST)

This section supersedes any earlier README wording that says choosing one catalogue closes the other. The current owner requirement is that **both Template and Photo Shape sections remain visible/open when the visitor has opened both**.

### Exact interaction contract

- Template and Photo Shape catalogues each load 10 items initially. Each Load More action appends the next 10 entries.
- If 75 (or any number above 10) Template entries have been loaded and the visitor explicitly selects a Photo Shape, reset the Template catalogue's pagination to the first 10 entries.
- If 75 (or any number above 10) Photo Shape entries have been loaded and the visitor explicitly selects a Template, reset the Photo Shape catalogue's pagination to the first 10 entries.
- This reset changes only the visible pagination. It must not clear or change the selected item.
- If the selected item is outside the first 10, keep that selected item visibly pinned alongside the first 10. It must not disappear, become hidden, or look unselected.
- Do not close or hide the other catalogue when a selection is made. If both selection sections are open, they must remain open after switching between Template and Shape.
- Template selection must keep the selected Template and update the Template's own default photo-frame concept. Shape selection must keep the selected Shape and preserve the selected Template.
- Review / Preview navigation and returning from Preview must preserve both catalogues' current loaded counts and selections. It must not reset pagination.
- Merely opening, closing, or minimizing either accordion must not reset its pagination. Only an explicit selection in the opposite catalogue triggers the cross-catalogue pagination reset.
- Load More after a reset must append without duplicating the pinned selected item.
- Keep these rules symmetrical across the Template and Photo Shape catalogues. Do not independently alter one side.

### Latest source correction and verification

- Commit `2d68556bc67ff66d7f7bcad746d3d5a31696cf7a` removes the three selection-handler statements that were automatically closing the other catalogue.
- Source checks on `main` confirmed:
  - Template selection no longer closes the Photo Shape section.
  - Quick Shape selection no longer closes the Template section.
  - Full Photo Shape catalogue selection no longer closes the Template section.
- The cross-catalogue pagination reset and selected-item pinning logic remains in place.
- Review navigation remains a collapse-only action and does not reset catalogue pagination.
- GitHub Actions run for commit `2d68556bc67ff66d7f7bcad746d3d5a31696cf7a` was queued when this history entry was prepared. Check the workflow run before claiming deployment completion.
- **Physical-device verification still required:** test both sections open together on mobile, select a shape after loading 75 templates, select a template after loading 75 shapes, verify pinned selection, Load More duplicate prevention, and Review / Preview round-trip behavior.

### Current recovery snapshot

- **Backup branch:** [backup/stable-2026-12-06-selection-fix](https://github.com/ojilztag/greetings.ojilztag.com/tree/backup/stable-2026-12-06-selection-fix)
- **Snapshot commit:** `2d68556bc67ff66d7f7bcad746d3d5a31696cf7a`
- **ZIP archive:** [Download the selection-fix source snapshot](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/stable-2026-12-06-selection-fix.zip)
- This is a repository-source backup only. It does not include live Google Drive uploads, Google Sheets records, Apps Script secrets/properties, or Apps Script deployment configuration.


## Performance and bug-fix pass — 6 December 2026

### Pre-change recovery point

- **Backup branch:** [backup/pre-performance-2026-12-06](https://github.com/ojilztag/greetings.ojilztag.com/tree/backup/pre-performance-2026-12-06)
- **Snapshot commit:** `9cfd3243401a48c6ab6a16691da6fa47035bb5b5`
- **ZIP:** [Download pre-performance source backup](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/pre-performance-2026-12-06.zip)

### Audit findings

- The public HTML entry point is a large single-file application (`index.html`, approximately 178 KB of source at the time of audit).
- CropperJS and its stylesheet are loaded on demand when the visitor opens the photo crop editor, rather than being downloaded on every initial page view.
- Google Fonts already use `display=swap` and preconnect hints.
- The site logo is approximately 1.9 MB and is marked high priority because it appears in the initial viewport. This is a meaningful future asset-optimization target; do not replace it without preserving the logo's appearance and checking the mobile header.
- The repository's background audio asset is approximately 2.9 MB, but the current public page source explicitly says background music and its playback controls have been removed. Do not preload or download this unused asset on the public page.
- The source had a share-flow mismatch: it attempted native image-file sharing and called an unavailable `downloadCard()` fallback, contrary to the owner's link-only sharing requirement.

### Implemented correction

- Commit `7d4856ff238137ad8f0472d34e83ac0d686b5091` replaces the image-file share flow with text/link sharing only.
- Supported browsers use the native share sheet with the promotional message and website URL.
- Browsers without native sharing use clipboard copy when available, with a prompt fallback.
- Removed image blob creation from the share action, native image-file sharing, and the broken image-download fallback call. This avoids unnecessary canvas export and PNG blob work during sharing.
- Source re-fetch checks confirmed the image-share and download fallback paths are absent and the link/clipboard flow is present.
- Existing greeting-ready status, lazy cropper loading, template catalogue, shape catalogue, selection rules, and preview behavior were left unchanged by this share fix.

### Verification and remaining work

- GitHub Actions for the share-flow fix was queued at the time of this README update. Check the workflow before claiming the change is deployed.
- This was a targeted source audit and correction, not a full Lighthouse run or a real-device end-to-end test.
- Next performance work should measure Core Web Vitals and image transfer size, then optimize the large logo asset (for example, a visually equivalent WebP/AVIF with a safe fallback) after a binary asset workflow is available.
- Test on Android Chrome and desktop: initial page load, font rendering, template/shape Load More, cross-selection reset, Review round trip, cropper lazy-load, photo upload, generation, native link share, clipboard fallback, and Apps Script-connected upload.
- Do not claim that every bug is solved or that the website is universally fast until these device/browser checks and performance measurements are complete.


## Further speed and reliability work — 6 December 2026

### Implemented on the public page

- Commit `6376208a782976d1ac6ccb18e1b2851e3d266c1e` reduces decorative snow particles from 18 to 8 on screens 600px wide or narrower; desktop retains 18. The existing reduced-motion preference remains respected.
- Live greeting redraws triggered by typing in the recipient name, sender name, or message are coalesced to at most one scheduled draw per animation frame. This avoids repeatedly redrawing the 1200×1600 canvas for multiple input events arriving in the same frame.
- Existing direct redraws used by explicit template/shape changes, photo crop, preview, and final share remain synchronous so the card is current when exported.
- Commit `7d4856ff238137ad8f0472d34e83ac0d686b5091` keeps the share action link-only, using the native share sheet where available and clipboard/prompt fallback otherwise. It does not generate or download a card image as a share fallback.

### Automated Lighthouse checks

- Added `.github/workflows/performance-audit.yml`.
- Added mobile and desktop Lighthouse CI configurations:
  - `.github/lighthouse/lighthouserc-mobile.json`
  - `.github/lighthouse/lighthouserc-desktop.json`
- Audits run three times for each profile on pushes affecting the page or audit configuration, can be started manually from GitHub Actions, and are scheduled weekly.
- Reports are retained as GitHub Actions workflow artifacts; no public report upload is configured.
- Initial warning thresholds: mobile performance 0.70, desktop performance 0.75, accessibility 0.85, best practices 0.85, SEO 0.90. These are warning thresholds for monitoring, not a claim that the current site has achieved those scores.
- The Lighthouse workflow itself must complete before real performance scores can be reported. Open the Actions tab and inspect the “Website Performance Audit” run and its artifacts.

### Current measured facts and outstanding optimizations

- At the time of the source audit, `index.html` was approximately 178 KB and the logo PNG was approximately 1.9 MB. The logo was already marked high priority and asynchronously decoded.
- The original logo has not yet been replaced or converted. A visual-equivalence check is required before shipping a WebP/AVIF derivative; avoid replacing the source logo with a low-quality approximation.
- The unused background music file is approximately 2.9 MB and is not referenced by the public page's current playback code. Keep it out of the initial page load.
- No real-user Core Web Vitals field data, physical Android device test, or completed Lighthouse score is claimed by this source change alone.
- Follow-up verification should cover mobile and desktop LCP, CLS, INP, total transferred bytes, image optimization, template/shape selection and pagination, Review round trip, cropper lazy-load, photo upload, card generation, native share and clipboard fallback.

### Current performance source history

- Pre-change recovery point: `backup/pre-performance-2026-12-06`, snapshot `9cfd3243401a48c6ab6a16691da6fa47035bb5b5`.
- Link-only share correction: `7d4856ff238137ad8f0472d34e83ac0d686b5091`.
- Mobile particle and redraw scheduling: `6376208a782976d1ac6ccb18e1b2851e3d266c1e`.
- Lighthouse workflow and profiles: `92c7aff95ae940aa549a7aa3484bac01de77e918` plus the mobile/desktop config commits.


### Lighthouse workflow correction

- The first audit attempt failed because the workflow did not check out the repository before reading its Lighthouse configuration files.
- Commit `ab7de649e62c68e79b63f2d0da5b5aafbcb19d6a` adds the required `actions/checkout@v4` step before the Lighthouse action.
- A fresh mobile + desktop audit was automatically queued for this corrected workflow. Use the latest “Website Performance Audit” run in GitHub Actions for the actual scores and downloadable reports.


### Clarification: image-share fallback behavior restored — 6 December 2026

- The owner clarified that the greeting card image should still be downloadable as a fallback when direct image sharing is unavailable or fails. The intended flow is **not** link-only in that fallback case.
- Commit `1630dfb8366481d016a475f735907c1dd65014a8` restores the previously working share handler from the pre-performance backup while retaining the current performance and catalogue changes elsewhere in `index.html`.
- If the browser supports native file sharing, the generated greeting image is shared directly.
- If native file sharing is unavailable, the card image is downloaded and the status explains that the user can attach it in WhatsApp and share the site link.
- If native sharing errors, the handler attempts the image-download fallback.
- If the user explicitly cancels the native share sheet (`AbortError`), it does not force a download.
- If both sharing and downloading fail, a clear error status is shown.
- This corrects the earlier interpretation that all image-download fallback behavior should be removed.


### Latest status review and Lighthouse configuration correction — 6 December 2026

- Confirmed the latest public Pages deployment for commit `4e48d0361ab0290b978d89f07e132c0d47bdf1ee` completed successfully. This confirms the source was published; it is not a substitute for browser/device testing.
- Inspected the latest Lighthouse audit run (`47604467982`): the desktop job completed successfully, but the mobile job failed before collecting measurements because Lighthouse CI does not accept `preset: mobile`. This was an audit-configuration error, not evidence of a website runtime failure.
- Corrected `.github/lighthouse/lighthouserc-mobile.json` by removing the unsupported preset. Lighthouse's default collection settings provide the mobile emulation profile; the desktop configuration remains explicitly set to `desktop`.
- A new audit is triggered by this configuration change. Check the newest “Website Performance Audit” run and its artifacts before reporting scores. No mobile or desktop score is asserted in this entry.
- **Logo optimization remains outstanding:** the original `ojilztag-christmas-logo.png` is still the active asset (1,907,931 bytes). The logo has not been converted or replaced. Keep the original intact; a visually verified WebP/AVIF derivative and responsive/fallback markup are still required. No user upload is required if the repository asset can be processed directly.
- **Remaining real-world verification:** test the live page on Android Chrome and desktop, including both catalogues open simultaneously, cross-selection pagination reset and pinning, Load More duplicate prevention, Review/Preview round trip, cropper lazy-load, photo upload/generation, native image share and download fallback. These cannot be certified from source inspection alone.
- The existing selection rules, card content, and share fallback behavior are intentionally preserved; this pass only corrected the Lighthouse mobile audit configuration and documented verified status.
