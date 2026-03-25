# Versioning Guide — How Research Specs Are Versioned

## Why We Version Specs

Research approaches evolve. Questions get sharper, new frameworks prove more useful, sources get added or retired. Versioning means the team always knows which iteration of a spec was used for a given project — and why the current version looks the way it does. It also means changes are intentional and tracked, not accidental.

---

## The MAJOR.MINOR Format

Every spec carries a two-part version number: `MAJOR.MINOR`

All new specs begin at **version 1.0**.

### MAJOR version (the number before the dot)

Increment the MAJOR version when the fundamental approach to a spec changes. Anyone using the new version should expect to work differently than on the previous version.

| MAJOR change trigger | Example |
|---|---|
| The methodology section is restructured | Switching from desk research to primary interviews as the default |
| A new required analysis framework is adopted | Making Porter's Five Forces mandatory where it was optional |
| A category folder is renamed or the spec is moved | Merging user-insights into product-analysis |
| The output format changes substantially | Changing from a written report to a slide deck as the primary deliverable |

### MINOR version (the number after the dot)

Increment the MINOR version for improvements, additions, or clarifications that do not change the overall structure or approach.

| MINOR change trigger | Example |
|---|---|
| A new key question is added | Adding "Are there new entrants we haven't tracked?" to Section 3 |
| A source is added to the recommended sources list | Adding G2 to the primary sources |
| Wording is clarified | Rewriting an ambiguous instruction in the methodology section |
| A note or assumption is updated | Updating the default competitor set definition |

---

## Plain-English Version Labels

Every version number is paired with a plain-English label. Include both in the spec's front matter and in the changelog.

| Label | When to use | Example |
|---|---|---|
| **Initial Release** | The first published version of a spec | v1.0 — Initial Release |
| **Minor Update** | Small additions or clarifications (MINOR increment) | v1.2 — Minor Update |
| **Revised** | Moderate changes to methodology, questions, or frameworks (MINOR or MAJOR) | v1.5 — Revised |
| **Restructured** | Major overhaul of the approach (MAJOR increment) | v2.0 — Restructured |
| **Deprecated** | No longer in active use; kept for historical reference | v2.3 — Deprecated |

---

## Spec ID Format

Every spec has a unique ID. The ID never changes, even as the spec is updated through multiple versions.

**Format:** `[PREFIX]-[NUMBER]`

| Prefix | Category |
|---|---|
| `PA-` | product-analysis |
| `MR-` | market-research |
| `UI-` | user-insights |
| `CI-` | competitive-intelligence |
| `BC-` | business-case-studies |

Numbers are assigned sequentially within each category: `001`, `002`, `003`, and so on.

**Examples:** `PA-001`, `CI-003`, `MR-012`

---

## Front Matter Reference

Every spec file opens with a front matter block at the very top, before the title. Copy this block when creating a new spec:

```
---
Spec ID:        PA-001
Version:        1.0
Version Label:  Initial Release
Last Updated:   2026-03-25
Status:         Active
Owner:          Product Strategy Team
Category:       product-analysis
---
```

**Status values:** `Active` — in use | `Draft` — not yet approved for use | `Deprecated` — retired

---

## Step-by-Step Guide — Updating a Version

Follow these five steps every time you update a spec:

1. **Decide if the change is MAJOR or MINOR** using the tables above. When in doubt, treat it as MINOR.
2. **Update the version number** in the front matter block of the spec file. Increment only the appropriate part (e.g., `1.2` → `1.3` for MINOR; `1.3` → `2.0` for MAJOR).
3. **Update the version label** in the front matter to match the nature of the change.
4. **Update the Last Updated date** in the front matter to today's date.
5. **Add a changelog entry** in `/CHANGELOG.md` using the standard format. This step is required — a version bump without a changelog entry is incomplete.

---

## What NOT to Do

- **Do not skip the changelog entry.** A version bump without a changelog entry leaves the team without context for why the spec changed.
- **Do not edit a spec without bumping the version.** Even a one-word clarification counts as a MINOR change. Undocumented edits make it impossible to know what changed or when.
- **Do not reset to 1.0 after a major revision.** Version `2.0` is correct after a major restructure. Resetting to `1.0` erases the version history signal and causes confusion in the changelog.
