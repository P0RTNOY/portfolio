### Task 3: Upgrade projects into case studies that answer hiring questions

**Files:**
- Modify: `src/app/projects/page.tsx`
- Modify: `src/app/projects/[slug]/page.tsx`
- Modify: `src/components/projects/project-card.tsx`
- Modify: `src/components/projects/project-visual.tsx`
- Modify: `src/lib/projects.ts`
- Modify: `prisma/seed.ts`

**Interfaces:**
- Consumes: `Project` model fields (`title`, `role`, `problemSolved`, `technicalChallenges`, `techStack`, `screenshots`, `status`, `featured`) and the current project page sections.
- Produces: cards and detail pages that expose role, problem, architecture, outcomes, and technical tradeoffs before the reader has to hunt for them.

- [ ] **Step 1: Rewrite the project card hierarchy**

Make `src/components/projects/project-card.tsx` answer the recruiter’s first pass questions:

- What was this project?
- What problem did it solve?
- What stack did it use?
- Is there enough substance to click through?

Keep the card concise, but promote role/problem/stack ahead of secondary metadata.

- [ ] **Step 2: Add a short intro to the projects index**

Update `src/app/projects/page.tsx` so the page explains how to read the case studies and what counts as strong evidence on this portfolio.

Keep the count badges if they still help, but make the lead copy more specific to the target role.

- [ ] **Step 3: Turn the project detail page into a real case study**

Update `src/app/projects/[slug]/page.tsx` so the hero includes:

- title
- role
- status
- stack
- project links
- a summary sentence that sounds like a junior engineer describing shipped work

If the current `ProjectVisual` is too generic, improve `src/components/projects/project-visual.tsx` so it supports a stronger first impression without changing the data model.

- [ ] **Step 4: Make the content sections easier to scan**

Keep the existing overview / case-study sections, but order the content so the most important proof appears first:

1. Overview
2. Problem solved
3. Architecture or implementation notes
4. Technical challenges
5. Lessons learned or next steps

The goal is to let a hiring manager understand the project in under a minute.

- [ ] **Step 5: Rewrite the seeded project narratives**

Update the seed content in `prisma/seed.ts` so the two featured projects read like strong portfolio evidence:

- `Personal Portfolio Platform` should frame the work as a real full-stack product with admin workflows, database-backed content, and deployment discipline.
- `AI Pictionary Game` should frame the work as an AI product prototype with clear product thinking, sanitization, and async round flow.

- [ ] **Step 6: Run the project-level validation**

Run:

```bash
npm run lint
```

Then visit `/projects` and `/projects/personal-portfolio-platform` and confirm they read like case studies instead of a project gallery.

