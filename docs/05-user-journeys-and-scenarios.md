# User Journeys & Scenarios

**Status:** Illustrative scenarios and hypothesized journeys, not observed user behavior.

## 1. Representative needs

| User type | Goal | Key uncertainty |
| --- | --- | --- |
| Recent graduate (primary) | Identify suitable development programs and prepare applications | Which program and intake match academic and graduation conditions? |
| Final-year student (secondary) | Locate internship or cooperative training that meets university requirements | Is the program designed for enrolled students, and does it meet university rules? |
| Early-career seeker (secondary) | Confirm whether prior experience still permits application | Are experience or graduation-year thresholds disqualifying? |

These are scenario archetypes, not research-derived personas.

## 2. Hypothesized current journey and proposed alternative

| Stage | Possible current activity | Potential friction (unvalidated) | Proposed Masari support | Desired outcome |
| --- | --- | --- | --- | --- |
| Discover | Search platforms, employer sites and announcements | Repeated search or inconsistent listings | Curated records and filters (FR-01, FR-02) | Relevant shortlist |
| Evaluate | Read requirements in multiple formats | Difficulty interpreting different thresholds and cohorts | Source-linked criteria (FR-03) | Clear known and unknown requirements |
| Compare | Switch between tabs or make personal notes | Missing or non-comparable fields | Consistent comparison (FR-04) | Informed selection |
| Apply | Visit official provider page and submit if eligible | Incomplete or outdated application info | Official link and status caution (FR-01, FR-05) | Correct external application channel |
| Track | Use calendar, notes or existing platform | Multiple statuses or uncertain dates | Manually maintained tracker and deadline indicators (FR-05, FR-06) | Clear next action |
| Revisit | Check provider announcements or prior notes | Stale information and changed dates | Source review and correction (FR-07) | Trustworthy update path |

Research is needed to establish actual activities, pain points, emotions and priorities. The journey does not assert that existing tools fail.

## 3. Scenario A — Graduate comparing opportunities

**Context:** A fictional recent graduate wants to compare two development programs with different GPA and experience conditions.  
**Goal:** Create an informed shortlist before visiting official providers.  
**Related requirements:** FR-01–04, FR-08 (later).

1. Filter for graduate programs and review two source-linked records.
2. Read eligibility thresholds in their original grading scales.
3. Select the programs for comparison.
4. Identify unknown duration/benefit information and edition-specific criteria.
5. Save a candidate and visit the official provider to verify the current intake.

**Exception:** A grading scale or graduation year is not directly comparable. Display the original value and prompt verification; do not convert or approve eligibility automatically.  
**Success:** The applicant can explain why a program appears relevant without claiming confirmed eligibility.

## 4. Scenario B — Student checking internship requirements

**Context:** A fictional final-year student needs a university-recognized practical training placement.  
**Goal:** Find student-specific opportunities and understand requirements.  
**Related requirements:** FR-01–04.

1. Filter for student internships or cooperative training.
2. Review university enrollment, training and academic criteria.
3. Compare known training duration and conditions.
4. Confirm the provider's intake status and ask the university about credit requirements.
5. Save the selected opportunity only if it is worth further investigation.

**Exception:** The official page says enrollment is closed or the next intake is unknown. Show the record as closed or verify intake; do not label it open.  
**Success:** The user distinguishes a student training route from a graduate-only route.

## 5. Scenario C — Applicant managing deadlines

**Context:** A fictional applicant has several saved programs, an upcoming deadline, an unknown deadline and an already submitted application.  
**Goal:** Identify the next action without confusing provider status with personal progress.  
**Related requirements:** FR-05–07; FR-10 is a later option.

1. Add saved opportunities to a personal tracker and enter only provider-confirmed deadlines.
2. Update personal status manually when an application is submitted.
3. Review approaching deadline indicators and unknown-date prompts.
4. Visit official sources to confirm or correct date changes.
5. Close a record when no further application action is required.

**Exceptions:** A deadline has passed, a date is missing, or a previously saved listing changes. Show the relevant action, do not invent dates, and never suggest applying again to a submitted item solely because its deadline is near.  
**Success:** The user differentiates a due application, a date to verify and an item requiring no new application action.

## 6. Navigation logic (conceptual, not UI design)

Discovery → read source-linked details → compare or save → verify current intake on official provider → apply externally if appropriate → update personal tracker → review dates and status.

If an eligibility criterion is unclear, return to the provider. If an intake is closed or unverified, do not imply that an application is possible. If a deadline is unknown, verify it before planning.

The Excel workbook demonstrates selected data and tracking behavior, not the entire proposed service.
