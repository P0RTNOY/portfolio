Task 2 report

What I implemented:
- Added `src/components/site/portfolio-proof-strip.tsx` as a reusable proof strip component with the requested `ProofItem` and `PortfolioProofStripProps` interfaces.
- Reworked `src/app/page.tsx` so the homepage now opens with the hero, then the proof strip, then About, Projects, CV, Learning Timeline, and Contact.
- Kept the hero CTA destinations at `/#projects` and `/cv` while rendering the labels from admin-managed site settings.
- Removed the standalone Skills section from the homepage to keep the narrative focused on hiring signal.
- Fixed the learning proof count so it reflects only in-progress courses.
- Removed the dead `Skills` item from the public desktop and mobile navigation.
- Moved the secondary hero CTA to `/#contact` so it matches the admin-managed label.
- Made the CV proof item conditional so a fresh install does not promise a downloadable CV before one is uploaded.
- Reworded the hero snapshot card so it no longer overclaims that a ready CV always exists.

What I tested:
- `npm run lint` ✅
- `npm run build` ✅

Files changed:
- `src/app/page.tsx`
- `src/components/site/portfolio-proof-strip.tsx`

Self-review:
- The homepage flow now matches the candidate-first order from the plan.
- The proof strip is small and reusable, with anchor targets that point to the strongest evidence sections.

Issues or concerns:
- None after the reviewer-driven fixes.
