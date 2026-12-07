# Day 5 — Post-marketing safety and Phase 1 assessment

Date: 2026-12-07 | Status: Completed; targeted review required | Overall: L3, selective L4

## Learning objectives
Apply regional reporting rules, distinguish solicited and spontaneous reports, handle special situations and literature, interpret ACKs, and evaluate CRO and AI system performance.

## Key concepts and practical application

### Regional reporting (routine spontaneous postmarketing cases)
| Case origin / category | EU | US FDA | Health Canada |
|---|---|---|---|
| Serious unexpected | Worldwide, 15 days | Worldwide, 15 days | Worldwide, 15 days |
| Serious expected | Worldwide, 15 days | Domestic generally periodic; foreign generally not required | Domestic, 15 days; foreign generally not required |
| Non-serious | EEA, 90 days | Domestic generally periodic; foreign generally not required | No routine mandatory individual report |

Apply local reference labeling, not automatically CCSI, for regional expectedness. CCSI is the designated global listedness reference in the exercise. US rules depend on product category and applicable reporting arrangements. Aggregate surveillance is distinct from individual submission. These are study rules, not a validated production decision matrix.

### Follow-up, amendments and dates
- SR01: DOB confirming existing age was treated as non-significant in context; recovery and discharge were significant. Significant follow-up can trigger a new reporting clock; assess actual information and reportability.
- SR02: Wrong coding (pulmonary oedema instead of pulmonary embolism) requires correction/amendment rather than nullification and new initial; retain worldwide case ID. No new reporter information means no artificial new receipt date.
- SR03: Actual receipt Nov 10, entry Nov 13, accepted Nov 27: deadline Nov 25, two days late. Correct erroneous receipt dates as supported by source history. Correction reveals historical lateness; it does not create it. Document deviation and assess impact. E2B field-level details and automated retrospective recalculation remain to be verified.

### MedDRA and SMQ
Hierarchy: SOC → HLGT → HLT → PT → LLT. A PT has one primary SOC and may have secondary SOC links. Primary-SOC-only searches can miss relevant events; deduplicate cases when using multiaxial retrieval. Narrow SMQ emphasizes specificity; broad search includes narrow and broader terms to improve sensitivity, increasing review workload. Retrieved cases are not necessarily confirmed diagnoses, causal cases or incidence estimates. Exact hierarchy and current SMQ release require verification.

### Solicited reports
PSP scheduled contacts are solicited. Assess causality; a suspected non-serious EEA reaction can require 90-day submission. In the exercise, reporter-related serious AKI remained reportable despite MAH disagreement; preserve both assessments.

### Special situations
| Situation without suspected ADR | Routine handling |
|---|---|
| Pregnancy exposure | Record and follow outcome; generally no valid regulatory ICSR solely from exposure |
| Overdose, medication error, misuse, abuse, occupational exposure | Collect and evaluate; generally no routine individual submission without suspected ADR |
| Ordinary lack of efficacy | Collect and evaluate; generally no routine submission without ADR |
| Contraceptive failure, vaccine failure, LOE in critical/life-threatening conditions | Special EU reporting considerations; 15 days where applicable, even without specified seriousness |

Product-specific requirements and clinical circumstances can change handling. A codable term does not automatically establish a valid regulatory ICSR. Pregnancy follow-up with suspected congenital malformation is serious; in PM014, first qualifying information June 15 2027, deadline June 30. Preserve original exposure history.

### Literature and ACK
- PM017: abstract identified by contracted CRO Dec 3 with all validity criteria; deadline Dec 18. Publication Dec 1, full text Dec 5, transfer Dec 7 and entry Dec 8 do not reset clock.
- PM018: aggregate counts (12 headache, 8 nausea, 3 PE, 2 AKI) do not justify 25 individual ICSRs without patient-level identifiability. Patients may overlap, but all occurrences cannot be from one patient because headache alone affects 12. Retain for aggregate evaluation and seek clarification where appropriate.
- PM019: Dec 21 rejected, deadline Dec 22, accepted Dec 23: one day late. Distinguish transmission from acceptance and message-level from case-level ACK. AA/AE/AR and CA/CR were introduced; verify technical definitions before operational use. Accepted gateway receipt date, not merely ACK arrival, is relevant to timeliness.

## Integrated assessment
FA01: 7/8 provisional equal-weight score. Initial Canadian non-serious expected nausea Dec 1: valid but no routine individual submission to EU/FDA/HC. Serious pancreatitis Dec 4: EU (serious worldwide), FDA (serious unexpected against USPI), HC (domestic serious). Deadline Dec 19; rejected Dec 17, accepted Dec 20, one day late. CCSI unlisted. User incorrectly selected EU and HC for initial reportability; other answers credited, oversight response partial.

FA02: User challenged KPI calculation, inclusion/exclusion, correction handling and conventions. Selective L4. Findings: incorrect Day 0 (3), late ACK resolution (2), FDA overreporting (4), missed EEA non-serious submissions (5), misclassified follow-up (6). Counts may overlap. Recommended response: correct KPIs and cases, verify regulatory impact, document deviation, retrospective scope, RCA, risk-based CAPA and effectiveness checks. These latter steps were taught, not independently demonstrated in this answer.

FA03: User rejected 99% overall accuracy as sole production criterion and proposed intended-function metrics. Selective L4. Critical failures may propagate across functions; not necessarily independent root causes. Recommended metrics: validity false acceptance/rejection, coding clinical significance, seriousness sensitivity, expectedness accuracy, missed mandatory submissions, deadline errors. Add challenge tests, end-to-end validation, human oversight, monitoring and change control. No universal numerical threshold asserted.

## Assessment record
| Exercise | Demonstrated result |
|---|---|
| SR01–03 | L3 follow-up/amendment; selective L4 clock and oversight |
| SR04–06 | Guided L2 MedDRA, SMQ, reference listedness |
| PM007–010 | Mixed regional reporting; reinforce foreign non-serious and serious expected |
| PM011–012 | L3 solicited classification and conflicting causality; initial causality gap |
| PM013–016 | Mixed special validity; correct pregnancy outcome and contraceptive exception |
| PM017–019 | L3 literature and ACK; selective L4 clock/KPI |
| FA01–03 | 7/8; selective L4 evaluation, incomplete remediation and controls |

## Regulatory basis and open questions
See the [cumulative regulatory reference log](../regulatory-reference-log.md). Prior lesson source-verification claims are not independently reproduced during this file compilation. E2D(R1) implementation, exact E2B fields, MedDRA release and PBRER reference conventions remain open. Do not use these notes as a substitute for current approved SOPs or regulatory sources.

Related cumulative records: [competency profile](../competency-profile.md), the local private study tracker, and [spaced-repetition schedule](../spaced-repetition.md).

## Key takeaways
Validity, seriousness, reportability and acceptance are separate decisions. A correction cannot erase historical lateness. Overall KPI/AI accuracy can conceal critical failures. Prioritize independent source retrieval and regional exceptions.
