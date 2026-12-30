# Product Scope & Requirements

**Status:** Proposed v1 concept — not implemented as a digital service  
**Audience:** Product, research and delivery stakeholders

## 1. Product objective

Support recent graduates and final-year students in Saudi Arabia in making informed decisions about development programs and internships, without replacing application channels or guaranteeing eligibility. Explore improvements in search effort, decision clarity and deadline awareness; no outcome has been measured yet.

## 2. Scope and priorities

Priorities are provisional: **Must** = necessary for a coherent initial pilot; **Should** = valuable if validated and feasible; **Could** = optional later; **Won't now** = explicitly excluded from initial scope.

| Priority | Capability |
| --- | --- |
| Must | Curated source-linked listings, structured criteria, discovery filters, comparison, manual tracking, deadline indicators, and content review workflow |
| Should | Guided eligibility checklist with uncertainty explanations; bookmarking and export if pilot feedback supports them |
| Could | Rule-based matching, opt-in reminders and bilingual expansion based on feasibility and research |
| Won't now | Direct application submission, employer recruitment portal, automatic eligibility approval, CV collection, paid services, scraping or live provider integrations |

The spreadsheet is a limited concept demonstration of listing, comparison fields, manual tracking and deadline calculation. It is not the proposed service or proof of validated demand.

## 3. Functional requirements

| ID | Requirement | Need | Priority | Acceptance criteria for a future pilot |
| --- | --- | --- | --- | --- |
| FR-01 | Publish structured opportunities with official source, category, provider, eligibility, intake status and review date. | UN-01, UN-02 | Must | Every visible record has a provider URL, review date and status; missing fields explicitly marked unknown. |
| FR-02 | Support browsing and filtering by opportunity type and known qualification, discipline and location. | UN-01, UN-04 | Must | Applied filters are visible and resettable; unknown values are not silently treated as ineligible; empty results offer a reset. |
| FR-03 | Show official criteria for a selected record, distinguishing mandatory, optional and unknown items. | UN-02 | Must | Published thresholds retain original scales; users can identify the source and any missing criteria. Records with incomplete data never imply eligibility approval. |
| FR-04 | Compare two or more selected programs on consistent attributes. | UN-03 | Must | Users can compare at least two records by type, eligibility, duration, benefits, intake and review date; unknown and non-comparable fields are marked rather than given invented values. |
| FR-05 | Save opportunities and manually update application status. | UN-05 | Must | Users can add, edit and remove saved items; status is explicitly user-entered; official application links remain separate from tracker states. |
| FR-06 | Display deadline action indicators for verified dates. | UN-06 | Must | Past, today, within seven days, later and unknown dates are distinguished. Submitted/interview/completed records do not suggest applying again. Unknown dates prompt verification. |
| FR-07 | Review source data and manage outdated records. | UN-01, UN-02, UN-06 | Must | A reviewer can flag unclear, stale or closed intakes; unverified records are not labeled open. Source and review history are retained. |
| FR-08 | Provide a guided eligibility checklist for explicit conditions. | UN-02, UN-04 | Should | User-entered answers distinguish apparent fit, apparent mismatch and unresolved criteria; provide reasons and link to provider. No guarantee or unsupported GPA conversion. |
| FR-09 | Suggest relevant opportunities using optional user-selected criteria. | UN-04 | Could | Each suggestion explains the contributing criteria; missing information does not cause hidden rejection; user can override or clear preferences. |
| FR-10 | Send optional deadline notifications for saved, verified deadlines. | UN-06 | Could | Users choose whether and when to receive reminders; opt-out is honored; date edits update or cancel pending reminders; no notifications for unknown dates. |

## 4. Business rules and data model

| Field / entity | Rule |
| --- | --- |
| Opportunity ID, provider, program name, category | Required; edition/intake identifier used where available to separate cohorts. |
| Official source and review date | Required for public listings. Link to current provider source, not an unsupported third-party summary. |
| Education, discipline, GPA scale, experience, language, other criteria | Preserve provider's wording meaning and units; do not assume criteria that are absent. |
| Duration, benefits, location | Optional, distinguish not captured from not applicable; verify with provider. |
| Application opening / closing dates | Date only if provider confirms the relevant intake; if unavailable store null. Time and timezone may be unknown. Do not infer a future date from a previous cohort. |
| Intake status | Open only with current verified evidence; otherwise Closed / Verify intake / Unknown. Historical events remain identifiable. |
| Last reviewed / freshness | A human owner must reassess active listings before pilot and whenever official changes are identified. |
| Saved record | Personal status (Saved, Preparing, Applied, Interview, Closed), optional notes and confirmed deadline; separate from provider intake status. |
| Deadline action | Based on selected review date, valid deadline and personal status. If date is missing, verify rather than guess; overdue records are flagged only if still actionable. |
| Data responsibility | Provider determines official eligibility, application outcome and dates; Masari is informational. |

## 5. Proposed quality and operational requirements

| ID | Requirement / test target |
| --- | --- |
| NFR-01 Accuracy | 100% of displayed listings have a source and review date; sample all open-intake claims and compare them with provider sources before a pilot. |
| NFR-02 Privacy | Collect only necessary information; optional matching input must be editable/deletable. Public portfolio contains no personal data or real application history. Conduct privacy review before any account-based pilot. |
| NFR-03 Accessibility | Pilot core tasks must be usable by keyboard and readable without relying solely on color; evaluate with accessibility checks and user feedback. |
| NFR-04 Clarity | Every unknown or uncertain criterion is explicitly labeled; official source and eligibility disclaimer are available on relevant views. |
| NFR-05 Maintainability | Define content ownership, review cadence and correction process; log source and status changes. Set a workload threshold after observing a maintenance trial. |
| NFR-06 Reliability | Test date calculations at yesterday/today/seven/eight days, unknown date and submitted states; avoid loss of saved status when provider information changes. |
| NFR-07 Language | Evaluate Arabic/English content needs with target users; retain source language meaning. Portfolio documentation remains English. |

## 6. Proposed success measures

Targets below are planning proposals, not measured outcomes or commitments.

| Measure | Definition | Initial evaluation |
| --- | --- | --- |
| Discovery task completion | Participants finding two potentially relevant opportunities without assistance / participants attempting task | Compare baseline workflow with concept; proposed pilot target at least 80% |
| Eligibility interpretation | Participants correctly identifying both known and unresolved requirements / participants attempting task | Review errors; proposed at least 80% and zero false guarantees |
| Decision effort | Median time for equivalent find-and-compare task, plus reported difficulty | Establish baseline; investigate improvement without sacrificing accuracy |
| Tracking accuracy | Correctly identified next action across synthetic date/status cases / cases attempted | Proposed 100% on deterministic test cases |
| Source completeness | Listings with official source and review date / displayed listings | 100% proposed launch gate |
| Continued value | Qualitative evidence that users would replace or complement their existing workflow | Interview evidence and consent-based follow-up; no invented retention |

## 7. Dependencies and decisions

Data access, provider permissions/terms, maintenance capacity and evidence of value are prerequisites. Automated matching and notifications require separate design, feasibility, privacy and error-prevention review. No technology stack, interface design or development budget is assumed.

Consult the [research plan](03-research-validation-plan.md) and [roadmap](06-product-roadmap.md) before changing priorities.
