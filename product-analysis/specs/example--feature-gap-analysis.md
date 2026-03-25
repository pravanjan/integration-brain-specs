---
Spec ID:        PA-001
Version:        1.0
Version Label:  Initial Release
Last Updated:   2026-03-25
Status:         Active
Owner:          Product Strategy Team
Category:       product-analysis
---

# Feature Gap Analysis — Core Product vs. Market Expectations

---

## 1. Research Objective

**Primary Objective**
Identify the gap between the features our core product currently offers and the features that customers in our primary segment consider essential, based on market evidence.

**Business Context**
This research directly informs the next two quarters of roadmap prioritisation. The product team needs evidence-based input on where the product is underperforming relative to category norms — not just internal intuition. The output will be brought into the next roadmap planning session as a key input alongside data from product analytics and customer success.

**Success Definition**
A ranked list of feature gaps with supporting evidence, ready to present to the product team and executive leadership. The team should be able to make a confident, evidence-backed case for the top three to five feature investments after reviewing this research.

---

## 2. Methodology

**Research Type**
Mixed — secondary desk research combined with review mining and internal data review.

**Approach Summary**
Review industry analyst reports and category benchmark studies to establish which features are considered table-stakes in the market. Cross-reference against the product's current feature set using a structured comparison matrix. Supplement with public user review data from platforms such as G2 and Capterra to surface unmet needs from actual users in their own words. Validate key themes against internal support ticket summaries and NPS verbatim responses to confirm which gaps are most acutely felt by existing customers.

**Time Horizon**
Market and analyst data from the past 24 months. Internal support and NPS data from the past 12 months. Product launch and competitor feature news from the past 18 months.

**Geographic Scope**
Primary market only. The requesting team must specify the primary market before research begins. If not specified, default to the market that generates the highest share of current ARR.

**Estimated Effort**
4–6 business days for a thorough first pass. A lighter version (2–3 days) is appropriate if a full feature comparison was completed within the past 6 months and only needs to be refreshed.

---

## 3. Key Questions

**Primary Questions** *(mandatory — must be answered)*

1. What features do category leaders and challengers all offer that our product does not currently offer?
2. Which missing features are most frequently cited as pain points or limitations in user reviews of our own product?
3. Which missing features are most frequently cited by lost customers as reasons they chose a competitor instead?
4. Are there features we currently offer that users do not value and that consume roadmap or engineering capacity?
5. What does the customer support and success team hear most often as product limitations or workarounds from current customers?

**Secondary Questions** *(nice-to-have if time permits)*

1. Are there emerging features — not yet widely deployed by competitors — that could serve as a differentiation opportunity if we build them first?
2. How does the feature gap picture change when filtered to our highest-value customer segment (by revenue or strategic importance)?

**Out of Scope**

- Pricing analysis (covered in competitive intelligence research — see CI-001)
- Technical implementation feasibility or effort estimation
- UX quality or usability assessment of existing features
- Feature requests from customers in markets we do not currently serve

---

## 4. Sources to Check

**Primary Sources** *(most authoritative — use these first)*
- G2 and Capterra category grids and user reviews for our product and top five competitors
- Gartner or Forrester analyst reports covering our product category (if available via internal subscription)
- Competitor product documentation, feature pages, and "what's new" release notes

**Secondary Sources** *(supporting — use to corroborate or add depth)*
- Product Hunt launch pages for key competitor products released in the past 18 months
- LinkedIn product update announcements from competitor company pages
- Trade press coverage of product launches and feature releases (TechCrunch, relevant vertical publications)
- Reddit and community forums where users discuss the product category

**Internal Sources** *(company data — use where available)*
- Customer support ticket data — summarised themes from the past 12 months (request from the support team; do not pull raw ticket data without permission)
- NPS verbatim responses, especially low scores (0–6) — filter for product-related comments
- Sales lost-deal reasons from CRM, filtered for deals lost to competitors
- Product analytics — feature adoption rates for existing functionality (which features are rarely used)

**Sources to Avoid**
- Social media posts (Twitter/X, LinkedIn posts) without corroboration from a more structured source
- Individual blog opinions or opinion pieces not backed by data or direct user evidence
- Sources older than 36 months — the category moves quickly and older data may reflect a market that no longer exists
- Competitor marketing materials as a proxy for actual feature parity (what they advertise and what they ship are not always the same)

---

## 5. Analysis Frameworks

**Required Frameworks**

- **Kano Model:** Categorise each identified feature gap into one of three buckets: *Basic Need* (users expect it and are dissatisfied if it's absent), *Performance Need* (more of it is better — users value it proportionally), or *Delight Feature* (unexpected — users are pleasantly surprised, but its absence is not a dealbreaker). This categorisation must be grounded in evidence from user reviews and support data, not in team opinion. All feature gaps in the primary deliverable must have a Kano category assigned.
- **Feature Comparison Matrix:** A structured table with competitors as columns and feature areas as rows. Score each cell as *Yes* (fully supported), *Partial* (limited or workaround required), or *No* (not available). This becomes the core supporting data table for the primary deliverable.

**Optional Frameworks** *(apply if relevant and time permits)*

- **Jobs-to-be-Done (JTBD):** If time permits, map the top feature gaps to the underlying job the user is trying to accomplish, not just the feature itself. This reframes the gap from "we're missing feature X" to "users can't accomplish job Y reliably." This framing is particularly useful for the executive presentation.

**Framework Guidance Notes**
The Kano Model categorisation is the most important output in this spec — it is what turns a list of feature gaps into a prioritised roadmap input. It must be evidence-based. If a feature gap cannot be assigned a Kano category with at least two supporting data points (e.g., a user review quote + a support ticket theme), flag it as "Insufficient data" rather than forcing a categorisation.

---

## 6. Outputs Expected

**Primary Deliverable**
A 2–3 page written summary structured as follows:
- Section 1: Top five prioritised feature gaps, each with (a) a description of the gap, (b) supporting evidence from at least two sources, and (c) a Kano category
- Section 2: A single recommended starting point for the roadmap discussion, with a one-paragraph rationale
- Section 3: Two to three secondary gaps worth monitoring but not immediately prioritising

**Supporting Deliverables**
- Raw Feature Comparison Matrix as a linked spreadsheet or embedded table (all competitors × all feature areas reviewed)
- Full list of sources used, with links where available

**Audience**
Product managers and the Head of Product as primary audience. The summary may be shared with executive leadership if the roadmap recommendation escalates to a leadership decision.

**Format**
Google Doc for the written summary. The Feature Comparison Matrix may be embedded as a table in the doc or linked as a separate Google Sheet — use whichever is more readable given the number of competitors and features covered.

**Review Process**
The researcher drafts the output and shares it with the Product Strategy Team lead for a first review. One round of feedback expected before the output is shared with the broader product team. If the output will be presented to executive leadership, a second review by the Head of Product is required.

---

## 7. Notes and Assumptions

**Key Assumptions**
- The competitor set (the specific products included in the Feature Comparison Matrix) is defined by the product team before research begins. If it is not defined, the researcher should default to the three competitors most frequently mentioned in the past 90 days of CRM lost-deal data.
- "Feature gap" in this spec refers to functional capabilities — not design quality, performance, or integrations, which are separate research topics.
- The researcher is not expected to conduct any primary user interviews for this spec. If primary research is needed, a separate user insights spec (UI-prefix) should be created.

**Related Specs**
- CI-001 — Competitive Landscape Research (covers broader competitor positioning and strategic moves; designed to complement this spec and can be run in parallel for a comprehensive strategy review)

**Links and References**
- Internal product wiki and feature list — link to be added by the researcher at project start
- CRM lost-deal dashboard — link to be added by the requesting team
- G2 category page — link to be added at project start

**Revision Notes**

| Version | Date | Summary of change |
|---|---|---|
| 1.0 | 2026-03-25 | Initial release |
