# Task 5 Report: Make the CV page a conversion point

## Review repair investigation (2026-07-16)

### Current resume URL data flow

1. **Validation ingress:** the protected settings action maps the `resumeUrl` form field into `siteSettingsSchema`; the schema currently accepts any syntactically valid URL. The protected `/api/ai/site-content-from-cv` route has a separate `z.string().url()` schema with the same permissive behavior. The upload workflow returns a provider URL to the form, which is subsequently saved through the settings action.
2. **Admin/database path:** `updateSiteSettingsAction` authenticates the administrator, parses the permissive schema, and `updateSiteSettings` upserts the URL into `SiteSettings.resumeUrl`. `getSiteSettings` returns existing stored values without rechecking the URL policy.
3. **Browser sinks:** the homepage, contact section, and `ResumeViewer` put the stored URL into anchors; `ResumeViewer` also puts it into an iframe `src`. Its download control points directly at that potentially cross-origin URL and relies on the HTML `download` attribute, which browsers may ignore for cross-origin resources.
4. **Server-side fetch sink:** `/api/ai/site-content-from-cv` passes its request URL to `generateSiteContentFromCv`, whose `extractPdfTextFromUrl` calls `fetch(resumeUrl)` directly. Redirects are followed automatically; neither the original host nor redirect targets are checked against local/private/reserved addresses. The response is buffered before the existing post-read size check, and its content type is not required to be PDF.
5. **Seed path:** `prisma/seed.ts` uses the complete default settings object for both create and update. Because its default `resumeUrl` is `null`, re-running the seed overwrites an uploaded URL.

### Root-cause hypothesis and patch contract

The root cause is a missing shared trust boundary: URL syntax validation is treated as authorization to navigate and fetch. An authenticated administrator can still submit an unsafe scheme or an HTTPS host that resolves or redirects to an internal address, making the AI route an SSRF primitive; legacy database values can also reach browser navigation/embed sinks. The download issue is separate but adjacent: a cross-origin HTML hint cannot guarantee attachment behavior.

The invariant is: every accepted resume/document URL is credential-free HTTPS, every server-side hop resolves only to public addresses, every redirect is revalidated, and only bounded successful PDF responses are consumed. Browser copy must reflect actual URL presence, compact embeds must not duplicate outer actions, and seed updates must preserve an existing uploaded URL when the default is null. The narrow repair is a shared URL policy plus a dependency-injected safe PDF fetch helper used by both AI import and a same-origin download response, with validation at request, persistence/read, redirect, response, and rendering boundaries.

## Status

Completed and committed as `7badaf1 feat: make CV page hiring-focused` on `feat/junior-swe-portfolio-positioning`.

## What changed

- Reframed `/cv` as the hiring-focused evidence behind the portfolio, with explicit coverage of full-stack work, AI tooling, databases and APIs, admin workflows, and learning discipline.
- Kept the embedded PDF as the centerpiece and made the loaded-state actions explicit: **Open CV in new tab** and **Download CV**.
- Preserved and improved the recovered public empty state: it has no admin CTA and now explains that the latest CV appears after upload.
- Aligned default site-settings and seed contact copy while conditioning CV availability on upload.
- Added static-render tests for both `resumeUrl` states and their key copy, controls, link attributes, and iframe title/source.

## Files committed

- `package.json`
- `prisma/seed.ts`
- `src/app/cv/page.tsx`
- `src/components/site/resume-viewer.test.tsx`
- `src/components/site/resume-viewer.tsx`
- `src/lib/site-settings.ts`

## TDD evidence

### RED

- Command: `node --import tsx --test src/components/site/resume-viewer.test.tsx`
- Exit: `1`
- Result: `0/2` passed, `2/2` failed for the intended missing behavior.
- Loaded failure: missing `CV ready for review` (and therefore the newly specified control/title behavior).
- Empty failure: missing `The latest CV will appear here once it has been uploaded.`

### GREEN

- Command: `node --import tsx --test src/components/site/resume-viewer.test.tsx`
- Exit: `0`
- Result: `2/2` passed, `0` failed.

## Full validation evidence

- `npm test` — exit `0`; `16/16` tests passed, `0` failed.
- `npm run lint` — exit `0`; ESLint reported no errors.
- `npx tsc --noEmit` — exit `0`; TypeScript reported no errors.
- `git diff --check` and `git diff --cached --check` — no whitespace errors.
- Intended-file credential-pattern scan — no matches.

## Self-review

- Framing block names all five requested signals and describes the CV as the record behind the portfolio.
- Loaded state retains the embedded PDF and exposes visible, keyboard-focusable anchor controls with descriptive labels; the new-tab link retains `rel="noreferrer"` and the iframe has a candidate-specific title.
- Empty state remains public-facing, honest, and free of an admin CTA.
- `resumeUrl` remains database-backed and editable through the existing admin workflow; no schema, dependency, or admin changes were made.
- Default and seed contact summaries are identical and do not claim that a CV currently exists.
- Staging included only the six Task 5 files; unrelated `README.md`, `docs/`, and `graphify-out/` changes were not staged.

## Concerns and unverified behavior

- Live browser and database state switching were not exercised. Both viewer branches were verified through React static rendering, but visual layout and provider-hosted PDF behavior remain browser-dependent.
- The HTML `download` attribute can be subject to browser and cross-origin hosting behavior; the separate new-tab control provides a reliable fallback path to the PDF.
- The seed was updated but not run, so no database content was mutated during this task.
