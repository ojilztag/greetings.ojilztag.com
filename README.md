# OJILZTAG Greetings — MASTER FINAL

**Project:** OJILZTAG Christmas & New Year Greeting Card Generator  
**Website:** https://greetings.ojilztag.com/  
**Repository:** https://github.com/ojilztag/greetings.ojilztag.com  
**Production branch:** `main`  
**Master backup branch:** `backup/master-final-2026-12-06`  
**Master source commit:** `5457604d96ac2d4c1b206f0310e43f1cecd5fcf4`  
**Master backup ZIP:** [Download MASTER FINAL source](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/master-final-2026-12-06.zip)

This README describes the single owner-approved MASTER FINAL source snapshot. Older and superseded backup instructions, historical behavior descriptions, and obsolete recovery references have intentionally been removed. Do not treat an older commit or branch as the current master.

## 1. MASTER FINAL status

The source snapshot is stored in GitHub on both the production `main` branch and the dedicated master backup branch.

The final source review verified:

- `index.html`, `Admin.html`, and `Code.gs` pass JavaScript syntax parsing.
- The card-template catalogue contains **130 unique template IDs**.
- The photo-shape catalogue contains **130 shape IDs and 130 display names**.
- The Quick Shape Presets remain a separate set of **8** presets.
- The greeting message limit remains **160 grapheme clusters**.
- The card redraw scheduler coalesces ordinary text-input redraws using `requestAnimationFrame`.
- The image-share handler supports native image sharing where the browser allows it and a PNG download fallback when native file sharing is unavailable or errors.
- The previous undefined `downloadCard()` calls were removed. The PNG fallback uses the generated image blob and filename.
- The share error handler now retains access to the image blob and file when it needs to run the fallback.
- Reduced-motion styling is present.

No catalogue, artwork, layout, photo-frame, upload, or backend redesign was part of the final corrective pass. The final code change addressed the image-share fallback variable scope.

## 2. Main application features

- Christmas and New Year greeting-card creation.
- 130 selectable greeting-card templates.
- 130 photo-frame shapes and 8 separate Quick Shape Presets.
- Photo selection, crop and positioning controls.
- Recipient name, sender name, and personal greeting message.
- 160-grapheme message limit.
- Live card preview and PNG image generation.
- Native image sharing when supported by the browser.
- PNG download fallback when native image sharing is unavailable or fails.
- Responsive mobile and desktop layout.
- Admin interface and Google Apps Script-connected backend source.

## FUTURE CONCEPT — OJILZTAG DIGITAL GREETINGS

# OJILZTAG DIGITAL GREETINGS — One Platform. Every Celebration. Every Emotion.

**Concept status:** Saved for future planning after the Christmas and New Year season.  
**Concept type:** Long-term product vision / future development roadmap.  
**Important:** This is a concept reference for later retrieval and planning. It does not mean these features are already built or included in the current MASTER FINAL website.

This future concept is to develop the current greeting-card generator into a single, reusable digital greetings platform for Kerala celebrations, personal occasions, and Hindu, Christian, and Muslim festivals. The detailed scope and implementation are to be planned after New Year, using the existing MASTER FINAL as the preserved starting point.

**Retrieval keywords:** OJILZTAG DIGITAL GREETINGS; One Platform. Every Celebration. Every Emotion.; FUTURE CONCEPT; Universal Digital Greetings Platform; post-New Year roadmap.

## 2A. Future development vision — Universal Digital Greetings Platform

**This is the planned direction for development after the Christmas and New Year season. It is a future roadmap, not a description of features currently available in the MASTER FINAL website.**

The long-term goal is to evolve the current greeting-card generator into one reusable **Universal Digital Greetings Platform** for celebrations, festivals, and personal occasions across Kerala. The existing Christmas and New Year project is intended to serve as the foundation for this later expansion.

Planned greeting categories include:

- **Kerala celebrations:** Vishu, Onam, Kerala Piravi, and other regional or community celebrations.
- **Personal occasions:** Birthdays, wedding anniversaries, weddings, engagements, congratulations, thank-you messages, and other personal greetings.
- **Hindu festivals and observances:** relevant festivals and celebration days, with suitable designs and greetings.
- **Christian festivals and observances:** Christmas, Easter, Good Friday, and other relevant Christian celebrations.
- **Muslim festivals and observances:** Eid al-Fitr, Eid al-Adha, Ramadan greetings, and other relevant occasions.

The intended approach is to extend the same core greeting-card concept rather than build a separate generator for every occasion. Subject to future planning and approval, reusable capabilities may include:

- A shared photo upload, crop, and positioning experience.
- Personal names and custom greeting messages.
- Occasion-specific template collections and photo-frame designs.
- Malayalam and English greeting content, with other language support considered where appropriate.
- A consistent card preview, image generation, sharing, and download experience.
- Centralized category and template administration.

Each festival or occasion should have its own appropriate visual identity and wording. Festival dates and observances should be maintained carefully because some follow lunar, regional, or community calendars.

**Development boundary:** No new festival categories, templates, features, or code changes are included by this roadmap update. The current Christmas and New Year MASTER FINAL remains the approved baseline and should stay unchanged. After New Year, future work should begin on a separate feature branch, be tested against the master baseline, and be merged or deployed only after explicit approval.

## 3. Repository files

| File / folder | Purpose |
|---|---|
| `index.html` | Public greeting-card website, UI, templates, photo handling, rendering, and sharing |
| `Code.gs` | Google Apps Script backend source |
| `Admin.html` | Admin interface source for the Apps Script project |
| `christmas-background.mp3` | Christmas audio asset stored in the repository |
| `ojilztag-christmas-logo.png` | Website logo |
| `favicon.svg` | Website favicon |
| `CNAME` | Custom-domain configuration |
| `robots.txt` | Search-engine crawler instructions |
| `sitemap.xml` | Sitemap |
| `google472d00de5a72479b.html` | Search Console verification file |
| `.github/workflows/performance-audit.yml` | Mobile and desktop Lighthouse workflow |
| `.github/lighthouse/lighthouserc-mobile.json` | Mobile Lighthouse configuration |
| `.github/lighthouse/lighthouserc-desktop.json` | Desktop Lighthouse configuration |
| `README.md` | This MASTER FINAL project and recovery guide |

## 4. Final corrective commit

The final code correction is recorded in:

`5457604d96ac2d4c1b206f0310e43f1cecd5fcf4`

**Commit message:** `Fix image-share error fallback variable scope`

The share flow behaves as follows:

1. If the browser supports sharing the generated image file, the site invokes the native share sheet with the PNG image.
2. If file sharing is unavailable, the site downloads the generated PNG and displays instructions to attach it in WhatsApp and share the website link.
3. If native sharing fails with an error other than an explicit user cancellation, the site attempts the PNG download fallback.
4. If the user cancels the native share sheet, the site does not force a download.
5. If the download itself fails, the site displays an error message.

**Browser limitation:** the Web Share API does not reliably tell a website whether the selected destination app ultimately sent the image or accepted only text. The site can detect unsupported file sharing and share errors, but cannot guarantee detection of every text-only outcome after the share sheet is handed to another app.

## 5. Automated checks and verification limits

The GitHub Actions workflow named **Website Performance Audit** completed successfully for the final corrective commit.

- Mobile Lighthouse job: **SUCCESS**
- Desktop Lighthouse job: **SUCCESS**
- Each profile is configured for three audit runs against `https://greetings.ojilztag.com/`.
- Lighthouse result artifacts are retained in the corresponding GitHub Actions run.

The successful workflow confirms that both audit jobs completed. It does **not** by itself establish a particular Lighthouse score, certify every interactive flow, or prove that the current source has been deployed by the hosting platform. Consult the workflow artifacts for the measured results.

The final source review included syntax parsing and catalogue-integrity checks. It was not a complete physical-device acceptance test. The following still require real-browser/device confirmation:

- Photo selection, crop, positioning, and upload.
- Google Drive writes and Apps Script-connected operations.
- Admin authentication and dashboard actions.
- Actual PNG download behavior on supported mobile browsers.
- Native image sharing into WhatsApp and other destination apps.
- Final visual layout and touch behavior on physical Android and desktop devices.

Do not describe these as fully device-tested until those tests have actually been performed.

## 6. Recovery from the MASTER FINAL backup

Use only the dedicated master backup branch as the approved source recovery point:

- **Branch:** `backup/master-final-2026-12-06`
- **Source commit:** `5457604d96ac2d4c1b206f0310e43f1cecd5fcf4`
- **Branch:** [Open MASTER FINAL on GitHub](https://github.com/ojilztag/greetings.ojilztag.com/tree/backup/master-final-2026-12-06)
- **ZIP:** [Download MASTER FINAL](https://github.com/ojilztag/greetings.ojilztag.com/archive/refs/heads/backup/master-final-2026-12-06.zip)

For a local copy:

```bash
git clone https://github.com/ojilztag/greetings.ojilztag.com.git
cd greetings.ojilztag.com
git checkout backup/master-final-2026-12-06
```

For a recovery, first inspect and confirm the target commit. Prefer a reviewed revert or a new corrective commit. Do not force-push or overwrite `main` as a routine operation.

## 7. Backup scope — important

The GitHub MASTER FINAL branch and ZIP include repository-tracked source files and assets. They do **not** automatically back up Google-side operational data, including:

- Google Drive user photos or uploaded files.
- Google Sheets records.
- Apps Script project properties, secrets, or credentials.
- Apps Script deployment versions and deployment configuration.

Those require separate backups through the corresponding Google services. Do not run setup, reset, or installer functions merely to create a source backup. In particular, do not run `setupGreetingsSystem()` for routine backup or maintenance; it has previously been identified as potentially destructive to app-owned Drive storage and Script Properties.

Changes to `Admin.html` in GitHub do not automatically update the corresponding HTML file inside the Apps Script editor. Any Apps Script source update or redeployment must be handled separately and only when explicitly authorized.

## 8. MASTER FINAL change policy

This snapshot is the owner-designated MASTER FINAL baseline.

- Do not make further design, feature, layout, catalogue, photo-frame, or backend changes unless the owner explicitly requests them.
- Do not delete or overwrite the master backup branch.
- Keep future experiments on a separate feature branch.
- Before any future approved change, preserve this master snapshot and compare the proposed change against it.
- Update this README only when the owner authorizes a new master version.

---

**Project owner:** OJILZTAG.COM  
**Master designation:** MASTER FINAL  
**Master date:** 6 December 2026  
