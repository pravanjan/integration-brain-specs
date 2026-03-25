# Research Specifications Repository

This is the team's central home for research specifications — structured briefs that define how research should be conducted before it begins. Think of a spec like a project brief for research: it sets the objective, the method, the questions to answer, and the expected outputs, so everyone is aligned before time is invested.

---

## What Is a Research Spec?

A research spec is a short document that answers four questions before research starts:

1. **Why** are we doing this research, and what decision will it inform?
2. **How** will the research be conducted — what method, what sources?
3. **What** specific questions must the research answer?
4. **What** will the finished research look like, and who will review it?

Having a spec means the person who commissions the research and the person who conducts it start from the same understanding. It also means the team builds up a library of research standards that improve over time — instead of reinventing the approach each time.

---

## How This Repository Is Organised

| Folder | What it contains |
|---|---|
| [`product-analysis/`](./product-analysis/) | Specs for analysing a product in depth — feature gaps, UX quality, roadmap analysis, adoption |
| [`market-research/`](./market-research/) | Specs for understanding markets — sizing, trends, segments, customer demographics |
| [`user-insights/`](./user-insights/) | Specs for user research — behaviours, pain points, journeys, personas, mental models |
| [`competitive-intelligence/`](./competitive-intelligence/) | Specs for tracking competitors — positioning, pricing, product moves, strategic activity |
| [`business-case-studies/`](./business-case-studies/) | Specs for structured business analysis — models, growth strategies, analogous companies |
| [`_templates/`](./_templates/) | The master spec template — copy this to create any new spec |

---

## How to Use This Repository

### Starting new research

1. Identify which category your research falls into (see the table above).
2. Copy the master template from [`_templates/spec-template.md`](./_templates/spec-template.md).
3. Save the copy into the appropriate category folder under `specs/`, using a descriptive kebab-case filename. For example: `competitive-intelligence/specs/saas-crm-landscape.md`
4. Fill in all seven sections. Assign the next available Spec ID for that category (check the category `README.md` for the current list).
5. Set `Status: Draft` until the spec has been reviewed. Update to `Active` once approved.
6. Add a row to the **Available Specs** table in the category's `README.md`.
7. Add an entry to [`CHANGELOG.md`](./CHANGELOG.md) with the initial release details.

### Updating an existing spec

1. Open the spec file and make your changes.
2. Increment the version number in the front matter block (see [VERSIONING.md](./VERSIONING.md) for MAJOR vs. MINOR rules).
3. Update the `Version Label` and `Last Updated` fields.
4. Add a row to the **Revision Notes** table at the bottom of the spec.
5. Add a changelog entry at the top of the Active Changelog in [`CHANGELOG.md`](./CHANGELOG.md).

### Finding a past spec

- Navigate to the relevant category folder and open its `README.md` — this has a table of all specs with their current status and version.
- All active and deprecated specs live in `specs/` within each category folder.
- For a full history of what changed and when, read [`CHANGELOG.md`](./CHANGELOG.md).

---

## Versioning and Changelog

Every spec carries a version number in `MAJOR.MINOR` format (e.g., `1.0`, `1.3`, `2.0`) and a plain-English label (e.g., "Initial Release", "Revised"). This makes it easy to see at a glance how mature and current a spec is.

- For the full versioning rules: [VERSIONING.md](./VERSIONING.md)
- For the complete history of all spec changes: [CHANGELOG.md](./CHANGELOG.md)

---

## Folder Quick Reference

```
integration-brain-specs/
├── README.md               ← You are here
├── CHANGELOG.md            ← History of all spec changes
├── VERSIONING.md           ← Rules for version numbers and labels
├── _templates/
│   └── spec-template.md    ← Copy this to create a new spec
├── product-analysis/
│   ├── README.md
│   └── specs/
│       └── example--feature-gap-analysis.md
├── market-research/
│   ├── README.md
│   └── specs/
├── user-insights/
│   ├── README.md
│   └── specs/
├── competitive-intelligence/
│   ├── README.md
│   └── specs/
│       └── example--competitive-landscape-research.md
└── business-case-studies/
    ├── README.md
    └── specs/
```

---

## Questions and Ownership

Not sure which category to use? Check the `README.md` in each category folder — each one lists what belongs there and when to create a spec for that type of research.

If you're unsure about versioning a change, default to a MINOR increment and add a clear changelog note. You can always revisit the version classification — what matters most is that changes are documented.
