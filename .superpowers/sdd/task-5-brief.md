### Task 5: Make the CV page a conversion point

**Files:**
- Modify: `src/app/cv/page.tsx`
- Modify: `src/components/site/resume-viewer.tsx`
- Modify: `src/lib/site-settings.ts`
- Modify: `prisma/seed.ts`

**Interfaces:**
- Consumes: `resumeUrl`, contact links, and the embedded PDF viewer.
- Produces: a CV page that tells the viewer what to look for, why it matters, and how to download or open the PDF without friction.

- [ ] **Step 1: Add a short CV framing block**

Update `src/app/cv/page.tsx` so the page opens with a short summary of what the viewer should expect to see:

- full-stack work
- AI tooling
- databases and APIs
- admin workflows
- learning discipline

The page should make the PDF feel like the evidence behind the portfolio, not an isolated attachment.

- [ ] **Step 2: Make the viewer header more specific**

Adjust `src/components/site/resume-viewer.tsx` so the loaded state and empty state feel tailored to a job search:

- If the PDF exists, make the open/download controls obvious.
- If the PDF does not exist, explain that the latest CV will appear once uploaded.

Keep the embedded PDF as the centerpiece.

- [ ] **Step 3: Align the CV copy with the homepage copy**

Update any `resumeUrl`-adjacent or contact-facing wording in `src/lib/site-settings.ts` and `prisma/seed.ts` so the CV page and homepage sound like one candidate package.

- [ ] **Step 4: Validate both CV states**

Run:

```bash
npm run lint
```

Then visit `/cv` with and without a resume URL to make sure both states read clearly.

