# Changelog

## Unreleased

### Maintenance
- Corrected the alumni four-email regression's category ordering to match the user's actual four groups (threshold donors absent onsite; threshold donors checked in; VIP guests; Accupass 「純支持」 supporters), and added a focused delayed-distribution case: explain the two-month gap briefly through recent batch gift processing without inventing a cause, and do not mislabel soy sauce as a keepsake. (2026-12-17)
- Added a narrowly scoped LINE regression and agent rule: preserve order and separate message blocks when the user explicitly marks blank lines as separate sends; do not infer that all paragraph breaks are message boundaries. No global routing change. (reviewed 2026-12-14)
- Added one focused regression for repeated external-partner honorarium payee onboarding requests (2026-11-19 and 11-20): preserve both required bank documents, relay responsibility, and conditional transfer fees without inventing amounts or universalizing bank-specific rules. No global knowledge or routing change.
- Added a targeted faculty LINE reminder regression for expiring internship-visit expense funding: distinguish the response deadline from the spending forecast horizon, request both planned and unused amounts, and avoid overstating reallocation consequences or assuming the full budget is unspent.
- Added a focused regression for a final applicant reply after an equipment test is declined: when the earlier explanation has already been sent, acknowledge briefly and only remind the applicant to keep their phone reachable on interview day, without reopening settled scheduling or inventing a call commitment.
- Added a focused online-interview laptop-advice regression case from the 2026-11-16 wording correction: give connection stability and possible surroundings check as reasons before recommending a laptop, describe the check conditionally and naturally, and avoid turning the recommendation into a universal requirement. Existing admissions-separation guidance remains unchanged.
- Added a focused partner-visit final headcount/meal regression case for the new scenario rule: distinguish registered participants from the additional leader, preserve dietary counts, and keep optional speaker meals and signature requirements conditional; do not generalize these event-specific quantities.
- Added a focused regression case for separating department interview coordination from unresolved Admissions requirements: include a neutral conditional reminder without guessing the other unit's email contents or assuming department contact replaces required replies; documents the existing scenario rule without generalizing it to all student emails.
- Added a narrowly scoped fixed-time confirmation rule and regression case for video-interview equipment testing: ask whether the already proposed time works (not for a preferred time), and send the meeting link only after confirmation. This does not override open-ended scheduling requests.
- Added focused alumni gift-mailing and recipient-personalization regression cases covering uncertain onsite receipt, confirmed mail recipients, batch versus individual salutations, and routing boundaries; complements the two 2026-11-13 knowledge updates without making them universal rules.
- Added a narrowly scoped targeted faculty compliance-reminder pattern and regression case based on the 2026-11-11 information-security training request: preserve the exact outstanding course/deadline, separate practical guidance from the forwarded source notice, and avoid inventing missing details.
- Added two focused regression cases for the 2026-11-10 honorarium/payee-flexibility guidance and compact administrative email structure, without expanding either preference into a universal template.
- Documented the 2026-11-10 honorarium-request guidance already added to scenario rules: acknowledge partner support, explain available funding, allow payee selection and full-amount allocation, and request only necessary highlighted reimbursement details.
- Documented the 2026-11-10 compact-email style refinement already added to style rules: prefer 2–3 cohesive paragraphs for straightforward administrative requests without losing necessary context or action items.
- Added regression coverage for natural, brief role introductions in external school-visit replies, preserving confirmed activities and asking for arrival time without inventing a schedule; complements the existing style rule without expanding it to all emails.
- Added a focused regression case for changing an already-agreed external speaker date: preserve the stated reason and alternatives, keep apology proportionate, and maintain a consistent natural tone without inventing a confirmed replacement.
- Added a narrowly scoped hospital official-letter reissue safeguard and regression case: verify original dispatch facts, avoid treating recipient-side missing attachments as failed delivery, and obtain a one-pass draft/attachment confirmation before reissuing without inventing dates or checklist items.
- Connected the existing PDF/image/spreadsheet ingestion policy to Manager context selection, team configuration, and project instructions; added an attachment-dependent email routing case so spreadsheet corrections cannot bypass source verification.
- Added a targeted Traditional Chinese name-list transcription safeguard after a reported misreading: verify each character against the image, flag uncertainty rather than guess, and format Word-table paste lists one name per line. Added a text-only fidelity/format regression without pretending it tests image recognition.
- Corrected an over-narrow insurance-claim payer rule: the original user request explicitly asked to confirm who advanced payment *in the same email* as the aggregate-total spreadsheet correction. Keep the format-only no-payer safeguard, but honor explicit combined requests; added a contrasting regression case with the stated total and placement instructions.
- Narrowed the insurance-claim payer check to situations where reimbursement recipient identification actually matters; a format-only spreadsheet correction must not add an unrelated question about who advanced payment. Updated the regression case accordingly.
- Fixed an attachment-less insurance spreadsheet regression case that previously required impossible file inspection: test now uses the user's stated workbook/example difference and explicitly forbids claims of independent verification; actual attachments still require inspection under the ingestion policy.
- Added spreadsheet-based administrative drafting safeguards after an insurance reimbursement correction: verify the workbook against its example, preserve the required individual-to-total aggregation direction, and ask who advanced payment without guessing; added a focused regression case.
- Aligned hospital first-contact knowledge with the existing regression test: distinguish student pre-placement submissions, official-letter attachments, and separately submitted documents; treat known document categories as questions rather than confirmed requirements.
- Strengthened the first-contact hospital internship regression case to require 正本/副本 routing, branch mailing address, conditional umbrella-agreement/new-contract checks, and specific pre-placement versus official-letter attachment questions (e.g., health exam and insurance) without assuming branch procedures.
- Added first-contact hospital internship coordination guidance: confirm official-letter routing, verify whether an existing multi-year agreement applies, conditionally request a new contract copy for school sealing, and ask for required supporting documents without assuming branch procedures are identical.
- Clarified two-stage group scheduling: check internal date exclusions before a wider poll, and added a regression case preventing known unavailable dates from being offered as options.
- Added reusable donation/fundraising administration guidance and routing/regression coverage for confirming an uncertain fund designation without implying payment or receipt verification.
- Connected recurring work-domain guidance to Manager context selection and `config/team.yaml`; added a routing regression case for hospital internship-contract coordination.
- Added a regression case ensuring one-line event/poster copy retains quantity limits, reservation eligibility, and cutoff times; normalized Traditional Chinese wording in an existing regression check.
- Removed an unrequested scheduling commitment from a generic LINE group-message example and strengthened its regression case; the draft should ask availability without promising additional action.
- Aligned a historical good-pattern example with the complete one-message coordination rule, and removed an implied follow-up promise from the generic template.
- Added a regression case protecting well-written user drafts from unnecessary rewrites.
- Corrected over-restrictive singular-question guidance in email, faculty, and follow-up rules; added a regression case to preserve complete one-message coordination when multiple questions are necessary.
- Synced automation documentation with the user's accepted hourly self-optimization schedule while retaining the Monday weekly deep review.
- Clarified that a review with no meaningful changes should leave repository files untouched and recurring maintenance should remain active.

## 0.1.0 — 2026-10-28

Initial architecture created from historical conversations in the writing project.

### Added
- ChatGPT project-level instructions file (`PROJECT_INSTRUCTIONS.md`) defining Manager behavior, GitHub synchronization, attachment ingestion, and proactive learning.
- Manager as the single user-facing entry point.
- Email, instant-message, formal-admin, announcement, editor, and critic specialists.
- Routing and collaboration rules.
- Durable style, recipient, scenario, terminology, and recurring-work-domain knowledge.
- Redacted good/anti-pattern examples.
- Routing and style regression cases.
- PDF/image text-ingestion policy.
- Incremental-learning and weekly-review protocols.
- Project-level proactive update contract.
- Documented weekly automated maintenance schedule.

### Core learned behavior
- natural, concise, complete administrative writing;
- avoid bureaucratic tone and accidental hierarchy;
- reduce unnecessary back-and-forth by making the requested action explicit;
- preserve hard deadlines/rules;
- avoid repeating known thread context;
- never invent facts or future commitments;
- make multiple requested versions genuinely different.
