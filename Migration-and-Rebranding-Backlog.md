**Status:** Draft for team and customer review  
**Date:** 27 November 2026  
**Estimate unit:** Developer-day (8 hours)  
**Scope:** Adapt the existing application for a new NGO, deploy an independent instance and prepare it for handover.

## 1. Objectives and constraints

Reuse the existing React/TypeScript frontend, ASP.NET Core backend, SQL Server database and deployment infrastructure wherever practical. Preserve existing functionality unless explicitly changed. Support Ukrainian and English, responsive layouts and administrative content management. Keep the original customer instance and its data isolated from the new deployment.

The estimates below are the team's supplied estimates, not a new code-level assessment. FE/BE ownership and dependencies are proposed and must be validated by the team. No repository changes are implied by this document.

## 2. Functional backlog

| ID | Work item | Primary ownership | Dependencies | Dev-days |
|---|---|---|---|---:|
| RB-01 | Brand fonts | FE | Brand assets | 3 |
| RB-02 | Brand colour palette | FE | Brand assets | 3 |
| RB-03 | History, research, infographic and visibility | FE + BE | RB-05 shared visibility design; RB-07 route design; customer infographic requirements | 10 |
| RB-04 | Team member description hyperlinks | FE + BE | Existing editor assessment | 2–3 or 8 |
| RB-05 | Hide/unhide Events and News | FE + BE | Visibility design | 2 |
| RB-06 | Rename Results to Documents | FE; BE if required | Approved terminology | 1–2 |
| RB-07 | Rename Hippotherapy to Programmes | FE; BE if required | Approved terminology | 3 |
| RB-08 | Two-column programme listing | FE | RB-07 | 4 |
| RB-09 | Reporting chart titles | FE (A); FE + BE (B) | Customer decision; coordinate with RB-11 | 2 or 8 |
| RB-10 | Rename Victory Stories to Publications | FE; BE if required | Approved terminology | 2 |
| RB-11 | Editable block titles and What They Say About Us | FE + BE | RB-10; coordinate with RB-09 | 10 |
| RB-12 | Remove telephone number | FE; BE if required | Confirm removal scope | 1 |

### RB-01: Brand fonts

Integrate licensed web fonts, preferably WOFF2, using shared typography styles. Verify Ukrainian and English glyphs, headings, body text and responsive layouts.

**Acceptance:** Approved fonts appear consistently across the agreed public and administrative surfaces; no clipping or layout regression occurs.

### RB-02: Brand colour palette

Update shared colour tokens and component styles, including backgrounds, buttons, borders and interaction states.

**Acceptance:** Colours match the approved brandbook; text and controls remain readable, with contrast checked against the agreed WCAG target.

### RB-03: History, research, infographic and visibility

Remove History from standalone navigation and integrate its content into Programmes. Preserve content management and localisation. Add a research section with publication management, PDF or external links and ordering. Adapt the infographic according to approved requirements. Provide administrative visibility controls and define the behaviour of the former route.

**Acceptance:** History and research appear in the agreed location; administrators can manage research entries and toggle the agreed visibility scope; the infographic matches the approved design; old links behave as agreed.

**Open:** Whether History is a single shared content block or belongs to a particular programme; exact infographic data and design; whether visibility applies to the old page, embedded block or both.

### RB-04: Team member description hyperlinks

Assess the existing editor and description storage. Reuse the hyperlink mechanism from Victory Stories where feasible. Support safe rendering, URL validation and localisation.

**Acceptance:** Administrators can add, edit and remove links in team descriptions; links render correctly in both languages; unsafe HTML and URL schemes are rejected.

**Estimate decision:** 2–3 days is the alternative team estimate; retain 8 days until the existing implementation and required changes are confirmed.

### RB-05: Hide/unhide Events and News

Introduce an administrative visibility setting. Hide navigation, footer links and homepage references when disabled. Define direct-route and public API behaviour; preserve administrative access and stored content. Coordinate the shared visibility mechanism with RB-03.

**Acceptance:** An authorised administrator can disable and restore the section without a deployment; disabled content is not exposed through agreed public entry points; restoration preserves content.

### RB-06: Rename Results to Documents

Rename the existing reporting block rather than creating an additional block. Update relevant labels and localisation while retaining document management and PDF functionality.

**Acceptance:** Documents replaces Results on the agreed public and administrative screens; existing document operations continue to work.

### RB-07: Rename Hippotherapy to Programmes

Update navigation, headings, administrative labels and localisation. Plan `/programs` as the public route, with redirects from legacy routes and updated internal links and SEO metadata. Retain existing internal models and APIs unless a change is necessary.

**Acceptance:** The new terminology is consistent; existing programme content remains accessible; legacy links resolve correctly.

### RB-08: Programme listing layout

Reuse event-card and grid patterns where appropriate. Display two programme cards side by side on desktop and a responsive single-column layout on narrow screens. Avoid hard-coding the number of programmes.

**Acceptance:** Cards display the agreed image, title, summary and detail link; the layout works for two programmes and remains usable if the number changes.

### RB-09: Reporting chart titles

**Option A (2 days):** Replace hard-coded chart titles and update localisation. Future changes require a code change and deployment.

**Option B (8 days):** Persist localised titles, expose authorised management APIs and add administrative editing. Public charts consume saved titles. Coordinate with RB-11 to avoid duplicated title-management infrastructure.

**Acceptance:** Titles match approved wording in both languages. For B, administrators can update titles without deployment and existing chart data and calculations remain unchanged.

**Open:** Whether axis labels, legends, units or chart data are also editable. These are excluded from the current estimate.

### RB-10: Rename Victory Stories to Publications

Update public and administrative labels, localisation, internal links and SEO metadata. Plan `/publications` as the public route and redirect legacy links.

**Acceptance:** Publications replaces Victory Stories consistently without loss of existing content or functionality.

### RB-11: Editable block titles and What They Say About Us

Provide administrative editing of localised block titles. Add a media coverage block containing an image and external resource URL per item. Reuse image upload and content-management infrastructure; support create, edit, delete and ordering operations.

**Acceptance:** Authorised administrators can manage titles and media entries; public content updates without deployment; external links open safely in a new tab; both languages and responsive layouts work.

**Open:** Whether editable titles apply only to Publications or to other pages as well. The estimate assumes Publications only.

### RB-12: Remove telephone number

Remove the telephone number from agreed public surfaces and related links. Confirm whether contact forms, validation, administrative fields or stored data are affected before changing them.

**Acceptance:** The number is absent from agreed locations and unrelated contact functionality remains operational.

## 3. Estimate scenarios

Fixed items total **38 developer-days**. Variable items are RB-04, RB-06 and RB-09.

| Scenario | RB-04 | RB-06 | RB-09 | Total |
|---|---:|---:|---:|---:|
| Minimum, static chart titles | 2 | 1 | 2 | 43 |
| Minimum, editable chart titles | 2 | 1 | 8 | 49 |
| Conservative, static chart titles | 8 | 2 | 2 | 50 |
| Conservative, editable chart titles | 8 | 2 | 8 | 56 |

Functional adaptation: **43–56 developer-days (344–448 hours)**. These are alternative scenarios, not additive estimates. No savings from shared implementation have been deducted. Validate overlap between RB-03/RB-05 and RB-09/RB-11 before committing.

## 4. Migration and operational backlog

The following items are proposed additions, not part of the 43–56 day functional estimate.

| ID | Work item | Ownership | Dependencies | Estimate |
|---|---|---|---|---|
| MG-01 | Confirm hosting, domain ownership, access and operating budget | DevOps + customer | Customer decision | TBD |
| MG-02 | Audit branding assets, logo, favicon, metadata and organisation references | FE + customer | Brand assets | TBD |
| MG-03 | Define clean database or approved data migration; isolate original customer data | BE + customer | Data policy | TBD |
| MG-04 | Configure new payment provider account, credentials, callbacks and donation details | BE + FE + customer | Payment decision | TBD |
| MG-05 | Provision infrastructure, Docker deployment, SQL Server, DNS/TLS, CI/CD, backups and monitoring | DevOps + BE | MG-01, MG-03 design | 3.5–6 (preliminary) |
| MG-06 | Populate approved new customer content and translations | Customer + FE/BE support | Functional changes, MG-03 | TBD |
| MG-07 | Full regression, security and accessibility checks; verify backup restoration | QA + FE + BE | Functional changes, MG-05 | TBD |
| MG-08 | Customer UAT and acceptance | Customer + QA | MG-06, MG-07 | TBD |
| MG-09 | Production cutover, rollback readiness and handover | DevOps + team | MG-08 | TBD |

Known subtotal including preliminary deployment estimate: **46.5–62 developer-days**, excluding all TBD items. This is not a complete migration estimate. Avoid double-counting deployment checks and final regression work.

## 5. Blocker-aware prioritisation and delivery sequence

**Current blocker:** Figma access is unavailable. Visual implementation requires both access and approved designs. Existing UI patterns may be reused for non-visual functional changes, including administrative interfaces, subject to team confirmation.

| Priority | Meaning |
|---|---|
| P0 | Resolve blockers and scope decisions |
| P1 | Design-independent work; start once functional prerequisites are met |
| P2 | Partially blocked; split into independent technical and visual work |
| P3 | Blocked by design approval |
| Later | Release-dependent work |

### 5.1 Functional priorities

| ID | Work item | Priority | Status / prerequisite | Dev-days |
|---|---|---|---|---:|
| RB-04 | Team hyperlinks | P1 | Start editor assessment; confirm estimate | 2–3 or 8 |
| RB-05 | Events visibility | P1 | Ready; agree shared visibility contract | 2 |
| RB-06 | Documents rename | P1 | Ready; reuse existing layout | 1–2 |
| RB-07 | Programmes rename | P1 | Ready; confirm route contract | 3 |
| RB-10 | Publications rename | P1 | Ready; confirm route contract | 2 |
| RB-12 | Remove telephone | P1 | Confirm removal scope | 1 |
| RB-09 | Chart titles | P1 | Customer must select A or B; approve wording | 2 or 8 |
| RB-03 | History, research and infographic | P2 | Split technical and visual work | 10 |
| RB-11 | Editable titles and media coverage | P2 | Split technical and visual work | 10 |
| RB-01 | Fonts | P3 | Figma, approved fonts and licences | 3 |
| RB-02 | Colours | P3 | Figma and approved palette | 3 |
| RB-08 | Programme layout | P3 | Approved layout and responsive design | 4 |

Design-independent scope: **13–26 dev-days**, including tasks awaiting functional decisions. Partially blocked parent items: **20 dev-days**. Fully design-blocked items: **10 dev-days**. Total remains **43–56 dev-days**. The ready portion of partially blocked items is not separately estimated.

### 5.2 Split partially blocked items

| Subtask | Work | Status / dependency |
|---|---|---|
| RB-03.1 | Shared visibility mechanism | Agree contract with RB-05; count shared implementation once |
| RB-03.2 | Research model and API | Confirm research fields and placement semantics |
| RB-03.3 | Research admin management | After RB-03.2; reuse existing UI |
| RB-03.4 | Public History integration | Design blocked; RB-07 |
| RB-03.5 | Infographic redesign | Design and data requirements blocked |
| RB-03.6 | Public research section | Design blocked; RB-03.2 |
| RB-11.1 | Dynamic block title management | Confirm scope; coordinate RB-09 option B |
| RB-11.2 | Media coverage model and API | Ready for technical design |
| RB-11.3 | Media coverage admin management | After RB-11.2; reuse existing UI |
| RB-11.4 | Public media coverage block | Design blocked; RB-11.2 |

Subtask estimates must be allocated by the team within the parent estimates, not added to them. Admin work is assumed to reuse existing UI conventions. If the customer requires an admin redesign, reclassify the affected work.

### 5.3 Migration priorities

| ID | Priority | Status / prerequisite |
|---|---|---|
| MG-01 | P0 | Customer hosting and domain decision |
| MG-03 | P0 | Start data isolation and migration analysis |
| MG-04 | P1 | Customer payment credentials and decision |
| MG-05 | P1 | After MG-01 and MG-03 design |
| MG-02 | P3 | Visual asset audit partially blocked; inventory existing references now |
| MG-06 | Later | Approved content and relevant functionality |
| MG-07 | Later | Integrated staging and completed adaptation |
| MG-08 | Later | Content and regression checks complete |
| MG-09 | Later | UAT acceptance |

### 5.4 Revised delivery sequence

| Phase | Work | Exit condition |
|---|---|---|
| 0. Unblock | Obtain Figma access and approved designs; resolve customer decisions; assess editor, visibility and title contracts | Independent work scoped; visual approval tracked separately |
| 1. Design-independent delivery | RB-04, RB-05, RB-06, RB-07, RB-10, RB-12; RB-09 after decision; eligible RB-03/RB-11 subtasks | Functional acceptance for independent work |
| 2. Parallel migration preparation | MG-01, MG-03, MG-04, MG-05 when prerequisites are met | Independent staging infrastructure ready |
| 3. Visual adaptation | RB-01, RB-02, RB-08, remaining RB-03/RB-11, visual MG-02 | Approved designs implemented and verified |
| 4. Release and handover | MG-06 through MG-09 | Customer acceptance and operational ownership confirmed |

Phases 0–2 may overlap. Figma is not a gate for design-independent implementation. Do not assign blocked visual issues to active sprint capacity until designs are approved. Dates and allocations remain TBD.

## 6. Decisions required from the customer

| Decision | Required input |
|---|---|
| Branding | Brandbook, licensed fonts, logos, approved colours and terminology |
| History and research | Placement, visibility rules, research fields and infographic specification |
| Team descriptions | Link behaviour and any additional formatting requirements |
| Reporting | Static or editable chart titles; confirm Documents replaces Results |
| Publications | Scope of editable block titles and media coverage content |
| Contact information | Exact locations and fields from which telephone information must be removed |
| Infrastructure | Hosting provider, budget, domain ownership and ongoing administrator |
| Data and payments | Approved migration scope, new organisation credentials and payment arrangements |

## 7. Definition of Done

Each item has approved acceptance criteria, reviewed code, appropriate automated or manual tests, verified localisation and responsive behaviour where relevant, and updated documentation. Database changes include migration and rollback considerations. Administrative changes enforce authorisation and validate input. Release readiness additionally requires an independent deployment, approved data, tested backups, production configuration, customer acceptance and documented operational ownership.

## 8. Planning notes

The backlog is based on the supplied customer request table and team estimates. Proposed ownership, dependencies, migration tasks and acceptance criteria are planning assumptions, not verified repository findings. The team should confirm them before sprint allocation. No final delivery date or commercial commitment is established by this draft.

