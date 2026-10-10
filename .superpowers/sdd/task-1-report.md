Task 1 report

What I implemented:
- Updated the app metadata in `src/app/layout.tsx` to identify the site as a junior software engineer portfolio.
- Rewrote the default site settings copy in `src/lib/site-settings.ts` so the fallback voice matches the portfolio positioning.
- Aligned the seeded site settings copy in `prisma/seed.ts` so a fresh database starts with the same narrative.

What I tested:
- `npm run lint` ✅
- `npm run build` ✅

Files changed:
- `src/app/layout.tsx`
- `src/lib/site-settings.ts`
- `prisma/seed.ts`

Self-review:
- The edited copy is consistent across metadata, runtime defaults, and seed data.
- The admin editing workflow stays intact because the underlying fields did not change.

Issues or concerns:
- Initial review found two seeded course records with empty `courseUrl` values; I fixed them by seeding valid URLs and re-ran lint and build successfully.
