### Task 2: Make the homepage read like a hiring narrative

**Files:**
- Modify: `src/app/page.tsx`
- Create: `src/components/site/portfolio-proof-strip.tsx`

**Interfaces:**
- Consumes: `SiteSettings`, `Project[]`, `Course[]`, and the existing `ResumeViewer`.
- Produces: a reusable proof strip and a homepage order that pushes junior SWE evidence above generic self-description.

- [ ] **Step 1: Add a compact proof strip component**

Create `src/components/site/portfolio-proof-strip.tsx` with a simple interface:

```ts
type ProofItem = {
  label: string;
  value: string;
  href?: string;
};

type PortfolioProofStripProps = {
  items: ProofItem[];
};
```

Render the items as a responsive grid or horizontal strip with short labels and strong numeric or factual values.

Use it for proof points such as:

- `Junior SWE focus`
- `Featured case studies`
- `Active learning tracks`
- `CV available`

- [ ] **Step 2: Reorder the homepage sections**

Update `src/app/page.tsx` so the page opens with:

1. Hero with junior SWE positioning.
2. Proof strip.
3. About / builder summary.
4. Featured projects.
5. CV section.
6. Learning timeline.
7. Contact.

That order should make the page feel like a candidate profile first and a portfolio second.

- [ ] **Step 3: Tighten the hero copy and CTA logic**

Keep the two-call-to-action pattern, but make the primary CTA point at the strongest evidence section and the secondary CTA point at the CV or contact path.

Make the hero text answer three questions fast:

- What role am I targeting?
- What kinds of systems do I build?
- Why should a recruiter keep scrolling?

- [ ] **Step 4: Make the “About” and “Projects” sections more explicit**

Rewrite the section descriptions so they describe the portfolio as proof of ability:

- About should explain working style and technical breadth.
- Projects should explain that the cards are case studies with architecture, role, and tradeoffs.
- Courses should explain that the timeline exists to show junior-engineer learning momentum.

- [ ] **Step 5: Validate the page in browser and build output**

Run:

```bash
npm run lint
npm run build
```

Then check `/` in the browser on desktop and mobile width and confirm the narrative order feels natural.

