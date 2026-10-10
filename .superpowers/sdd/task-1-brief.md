### Task 1: Recast the positioning copy and metadata

**Files:**
- Modify: `src/app/layout.tsx`
- Modify: `src/lib/site-settings.ts`
- Modify: `prisma/seed.ts`

**Interfaces:**
- Consumes: current `SiteSettings` shape, homepage/CV metadata, seeded project/course content.
- Produces: a default site voice that says junior software engineer, stronger SEO snippets, and consistent fallback copy in the admin dashboard.

- [ ] **Step 1: Update the site-level metadata**

Change `src/app/layout.tsx` so the browser title and description clearly say this is a junior software engineer portfolio, not just a generic software portfolio.

Use a title and description in this range:

- Title: `Omer Portnoy | Junior Software Engineer`
- Description: `Omer Portnoy builds full-stack products, AI tools, automation workflows, and practical software systems.`

- [ ] **Step 2: Rewrite the default site settings copy**

Update the defaults in `src/lib/site-settings.ts` so the fallback content sounds like a junior SWE candidate with proof of shipping:

- Hero eyebrow: `Junior Software Engineer · Full-Stack / AI / Automation`
- Hero title: `I build practical full-stack software, AI tools, and automation workflows.`
- Hero intro: mention that the site is a portfolio of real products, not templates, and that the focus is junior SWE readiness through shipped work, learning, and clear communication.
- About summary: emphasize end-to-end product thinking, databases, APIs, authentication, deployment, and learning discipline.
- Skills summary: make the skills read as a hiring signal, not a raw keyword dump.
- Contact summary: ask for junior software engineering opportunities and note that the portfolio is set up to show project evidence quickly.

- [ ] **Step 3: Mirror the same copy into the seed data**

Update `prisma/seed.ts` so a fresh database starts with the same positioning and does not fall back to generic portfolio language.

Keep the project and course seed records intact, but make the site settings seed consistent with the new hiring narrative.

- [ ] **Step 4: Verify the admin fallback still behaves**

Check that the admin settings page still loads and edits the same fields, because this task should improve the wording without changing the editing workflow.

- [ ] **Step 5: Run the basic validation**

Run:

```bash
npm run lint
npm run build
```

Expected:

- `lint` passes with no new errors.
- `build` succeeds and still generates the Prisma client.

