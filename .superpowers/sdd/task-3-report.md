Task 3 report

What I implemented:
- Reworked the project index intro in `src/app/projects/page.tsx` so it explains how to read the case studies and what evidence matters.
- Turned the project detail page in `src/app/projects/[slug]/page.tsx` into a clearer case-study layout with title, role, stack, project links, and reordered sections.
- Updated the detail page ordering to key off section titles for architecture and lessons learned instead of assuming array position.
- Upgraded `src/components/projects/project-card.tsx` so the cards surface role, problem solved, and stack before secondary metadata.
- Expanded `src/components/projects/project-visual.tsx` into a richer case-study preview that carries role, status, summary, and stack context.
- Added `getProjectStackPreview()` in `src/lib/projects.ts` to keep stack previews consistent across cards and detail pages.
- Rewrote the seeded project narratives in `prisma/seed.ts` so the two featured projects read like junior SWE case studies instead of prototype notes.
- Removed the duplicate explicit `## Overview` headings from the seeded project narratives so the page renders one overview section per project.

What I tested:
- `npm run lint` ✅
- `npm run build` ✅

Files changed:
- `src/app/projects/page.tsx`
- `src/app/projects/[slug]/page.tsx`
- `src/components/projects/project-card.tsx`
- `src/components/projects/project-visual.tsx`
- `src/lib/projects.ts`
- `prisma/seed.ts`

Self-review:
- The project index now frames the cards as case studies instead of a gallery.
- The detail page now exposes role, stack, problem solved, architecture, technical challenges, and follow-up sections in a hiring-friendly order.

Issues or concerns:
- None.

## Task 3 review fixes

What changed:
- Added `src/lib/case-study-content.ts` and focused Node/TypeScript coverage in `src/lib/case-study-content.test.ts` for seeded implicit-overview and admin/free-form explicit-overview content.
- The detail page now renders semantic sections in Overview, Problem solved, Architecture/implementation, Technical challenges, custom sections, and Lessons/next steps order without positional assumptions or duplicate Overview cards.
- `ProjectVisual` now keeps only media in a clipped aspect-ratio region; detail text flows in an auto-height `figcaption`, card text stays in the card body, and image/no-image branches have explicit accessible behavior.
- Empty tech stacks are hidden in cards, the hero, and the visual, with an honest detail fallback.
- Project copy no longer claims work was shipped without visible evidence, and both seeded case studies now document a decision, why, result, and tradeoff in admin-editable fields.

Files changed:
- `prisma/seed.ts`
- `src/app/projects/page.tsx`
- `src/app/projects/[slug]/page.tsx`
- `src/components/projects/project-card.tsx`
- `src/components/projects/project-visual.tsx`
- `src/lib/case-study-content.ts`
- `src/lib/case-study-content.test.ts`

RED / GREEN evidence:
- RED: `node --import tsx --test src/lib/case-study-content.test.ts` exited 1 with `Cannot find module './case-study-content'` before the parser existed.
- GREEN: the same command exited 0 with 2 tests passed, 0 failed.

Validation:
- `npm run lint` exited 0.
- `npx tsc --noEmit` exited 0.
- Full build was intentionally not run for this review-fix pass.

Self-review:
- Confirmed section categorization is title-based, merges implicit and explicit Overview content once, and preserves custom free-form sections.
- Confirmed variable-length role/summary/stack content is outside the fixed-ratio media box and uses wrapping rather than clipping.
- Confirmed empty stack states do not display blank headings or `TBD` copy.
- Confirmed unrelated dirty files remain outside the Task 3 staging scope.

Issues or concerns:
- Responsive behavior is covered structurally and by lint/type checking, but was not browser-viewport inspected in this pass.

## Final Task 3 re-review fixes

What changed:
- Moved the semantic Overview card ahead of `ProjectGallery`, so screenshots can no longer introduce the first `h2` before Overview.
- Added `getProjectEvidenceMessage()` and used it for empty-screenshot copy; a source-code link is mentioned only when `githubUrl` exists.
- Added narrow-width constraints to every project tech-stack badge: `min-w-0`, `max-w-full`, normal whitespace, and character breaking for long unbroken tokens.
- Kept detail role, summary, and stack content in the auto-height `figcaption`, outside the clipped aspect-ratio media region.
- Added an `npm test` script for the focused Node/tsx suite without dependency changes.

Files changed:
- `package.json`
- `src/app/projects/[slug]/page.tsx`
- `src/components/projects/project-card.tsx`
- `src/components/projects/project-visual.tsx`
- `src/lib/case-study-content.ts`
- `src/lib/case-study-content.test.ts`

RED / GREEN evidence:
- RED: `node --import tsx --test src/lib/case-study-content.test.ts` exited 1; the two new evidence-message tests failed with `getProjectEvidenceMessage is not a function`, while the two existing section-order tests passed.
- GREEN: the same direct command exited 0 with 4 tests passed and 0 failed.

Final validation:
- `npm test` exited 0 with 4 tests passed and 0 failed.
- `npm run lint` exited 0 with no lint output.
- `npx tsc --noEmit` exited 0 with no type errors.

Self-review:
- Confirmed DOM order is project `h1`, Overview `h2`, then the optional gallery `h2`.
- Confirmed both GitHub and no-GitHub evidence-message states have focused pure-helper coverage.
- Confirmed project tech badges can shrink to their container and break 80-character unbroken tokens instead of widening the page.
- Confirmed no dependency or unrelated course/CV/README/docs/graphify changes are in scope.

Issues or concerns:
- Full build and browser viewport inspection were not requested for this final re-review pass.
