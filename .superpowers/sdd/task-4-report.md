# Task 4 Report

## Outcome

Courses now read as proof of learning for a junior software engineer rather than filler content.

## What changed

- Reframed course cards around the capability each track improves.
- Expanded the courses index intro to explain the learning timeline as evidence of growth.
- Added a short “Why this matters” summary on course detail pages.
- Upgraded the course visual treatment so featured and in-progress tracks carry more hierarchy.
- Rewrote the seeded course copy into a coherent roadmap for applied AI, security, and interview readiness.
- Restored the existing example-record remapping in `src/lib/courses.ts` while adding new course summary helpers.

## Files changed

- `src/app/courses/page.tsx`
- `src/app/courses/[slug]/page.tsx`
- `src/components/courses/course-card.tsx`
- `src/components/courses/course-visual.tsx`
- `src/lib/courses.ts`
- `prisma/seed.ts`

## Commands executed

- `npm run lint`
- `npm run build`
- `npm run start -- --port 3001`

## Validation results

- `npm run lint` passed.
- `npm run build` passed.
- Browser-style route checking was attempted, but the `/courses` routes returned Prisma initialization errors because the configured database host was not reachable in this environment.

## Remaining risks / unverified behavior

- Live `/courses` rendering could not be confirmed end-to-end against the database-backed routes in this sandbox.
- The portfolio content itself compiles cleanly and the course copy changes are isolated to the intended files.

## Review Fixes — 2026-07-16

### Outcome

- Replaced title/keyword capability inference with status-aware copy that repeats only authored skills, or the authored short description when no skills exist.
- Reframed the index as a transparent roadmap and progress log; course records are no longer presented as proof of proficiency, and real credential artifacts remain separately linked.
- Made detail-page context additive and status-aware instead of repeating the learning-focus sentence or calling every record active.
- Renamed the external resource action to `View learning resource`.
- Marked visual artwork decorative, preserved readable status text elsewhere, added `progressbar` semantics to card/detail progress, and hid the fallback icon below the `sm` breakpoint to prevent a 320px overlap.
- Added focused coverage for planned, in-progress, completed, archived, mixed-topic, narrow-topic, no-skills fallback, and stage-label behavior.

### Files changed

- `package.json`
- `src/app/courses/page.tsx`
- `src/app/courses/[slug]/page.tsx`
- `src/components/courses/course-card.tsx`
- `src/components/courses/course-visual.tsx`
- `src/lib/courses.ts`
- `src/lib/courses.test.ts`

### RED evidence

- `npm test` exited 1 with 12 tests: 5 passed and 7 failed.
- All seven failures were the newly added learning-copy cases and showed the former generic or keyword-inferred output instead of the conservative expected output.

### GREEN and validation evidence

- `npm test` exited 0 with 12 tests passed, 0 failed.
- `npm run lint` exited 0 with no ESLint findings.
- `npx tsc --noEmit` exited 0 with no TypeScript diagnostics.
- `git diff --check` exited 0 with no whitespace errors.

### Remaining risk

- The 320px collision fix is enforced by responsive layout classes but was not visually exercised against a live database-backed page in this environment.

## No-Skills Composition Fix — 2026-07-16

### Outcome

- No-skills learning-focus copy no longer repeats `shortDescription`; cards and detail pages continue rendering the authored description once in their existing description area.
- Planned, in-progress, completed, and archived records now receive concise status-specific notes explaining that topic tags were not recorded.
- Empty descriptions use the same status-aware fallback without inventing a learning topic.

### Files changed

- `src/lib/courses.ts`
- `src/lib/courses.test.ts`

### RED evidence

- `npm test` exited 1 with 14 tests: 11 passed and 3 failed.
- The failures showed description-based fallback copy, the old generic empty-description fallback, and a composed description count of 2 instead of 1.

### GREEN and validation evidence

- `npm test` exited 0 with 14 tests passed, 0 failed.
- `npm run lint` exited 0 with no ESLint findings.
- `npx tsc --noEmit` exited 0 with no TypeScript diagnostics.
- `git diff --check` exited 0 with no whitespace errors.
