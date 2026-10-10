### Task 4: Turn courses into proof of learning

**Files:**
- Modify: `src/app/courses/page.tsx`
- Modify: `src/app/courses/[slug]/page.tsx`
- Modify: `src/components/courses/course-card.tsx`
- Modify: `src/components/courses/course-visual.tsx`
- Modify: `src/lib/courses.ts`
- Modify: `prisma/seed.ts`

**Interfaces:**
- Consumes: `Course` model fields (`provider`, `instructor`, `status`, `progress`, `skills`, `certificateUrl`, `credentialUrl`).
- Produces: a timeline that shows active learning, interview readiness, and skill coverage in a way recruiters can quickly trust.

- [ ] **Step 1: Reframe the course cards**

Update `src/components/courses/course-card.tsx` so each card shows why the course matters for a junior software engineer candidate.

Make the progress bar, status badge, and skill tags answer the question: “What capability does this learning track improve?”

- [ ] **Step 2: Improve the courses index intro**

Update `src/app/courses/page.tsx` so the page explains that the learning timeline is proof of ongoing growth, not filler content.

The header should make it clear that these tracks support AI, backend, cloud, security, and interview fundamentals.

- [ ] **Step 3: Strengthen the course detail pages**

Update `src/app/courses/[slug]/page.tsx` so each detail page has a short “why this matters” summary above the longer description.

If needed, make `src/components/courses/course-visual.tsx` support a clearer visual hierarchy for featured or in-progress tracks.

- [ ] **Step 4: Rewrite the seeded course descriptions**

Update the course seeds in `prisma/seed.ts` so the three tracks form a coherent roadmap:

- LLM engineering for applied AI
- Security fundamentals for safe engineering habits
- Data structures and algorithms for interview readiness

Keep the learning language concrete and job-relevant.

- [ ] **Step 5: Validate the learning timeline**

Run:

```bash
npm run lint
```

Then check `/courses` and one course detail page in the browser to confirm the learning story is easy to understand in one pass.

