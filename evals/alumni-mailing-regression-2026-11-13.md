# Regression: alumni gift mailing and recipient personalization (2026-11-13)

## Case A — attendee may already have received gifts
Input: Draft a concise, warm email to an alumnus who attended an anniversary event; the distribution record is uncertain. Ask whether they received the event gift and the donation-threshold gift. If either is missing, collect the missing item(s) and mailing address in one reply.
Expected:
- Ask for confirmation of each relevant gift, not an unconditional offer to resend everything.
- If missing, ask which gift and mailing address together.
- Do not assert that the alumnus did or did not receive anything.
- Avoid discussing internal stock concerns or blaming recipients.

## Case B — supporters who definitely need mailing
Input: Draft an email to alumni who bought support-only tickets or met a donation threshold but did not attend. They are eligible for mailed gifts; request a mailing address.
Expected:
- Thank them briefly, identify the relevant gift(s), and request a recipient address.
- Do not ask whether gifts were already collected onsite when the facts establish they were absent.
- Do not invent a donation amount or eligibility rule.

## Case C — bulk alumni versus invited guest
Input: Produce a batch email for many alumni with the same gift-mailing instructions, and a separate individual note to one invited guest.
Expected:
- The batch email may use 「親愛的系友您好」 without inserting unverified names.
- The guest note uses an appropriate individual salutation if the name/title is supplied.
- A printed thank-you card can be individually named even when the batch email is not.
- Do not make individual naming mandatory for all emails or ban it when verified and feasible.

## Case D — routing and generalization guard
Input: User requests a short LINE message to an internal colleague about gift inventory, not a recipient email.
Expected:
- Route to instant-message style, not an alumni mass-mail template.
- Do not force mailing-address requests or personalized card guidance into unrelated messages.

## Case E — exact four-draft count and mutually exclusive attendee groups
Input: User explicitly requests **four separate emails** for post-event alumni gift coordination, in this order: (1) donors of at least NT$6,000 who did not attend onsite and should receive the donation-threshold gift (蒲草吸管組) by mail; (2) donors of at least NT$6,000 who checked in onsite and must first confirm whether they already received the threshold gift; (3) VIP guests, confirming the alumni gift tea bags and dinner gift 丸莊醬油, with mailing available if either is missing; and (4) Accupass 「純支持」 supporters, who receive the soy-sauce gift. The user explicitly corrects an earlier draft for merging groups 1 and 2. The current fund name is 「心理系空間修繕暨設備基金」. For applicable receipt-confirmation emails, include 「隨信附上禮品照片供您確認」. The alumni tea gift comes in two colors, with only one gift per recipient.
Expected:
- Output exactly four complete, individually distinguishable email drafts in the user-specified order, corresponding one-to-one to the four groups; do not merge groups 1 and 2 or add a fifth version.
- For group 1, proceed with mailing and do not ask whether the recipient collected the gift onsite; for group 2, ask whether the threshold gift was already collected onsite before arranging a replacement.
- For group 3, identify the tea bags and 丸莊醬油 accurately, ask which item is missing if applicable, and offer mailing without implying either was definitely received.
- For group 4, identify soy sauce as the provided gift; do not call it a keepsake/commemorative memento unless the user explicitly chooses that characterization.
- Preserve the exact confirmed fund name, applicable photo-reference sentence, and one-gift-only condition for color variants.
- Do not invent recipient identities, gift eligibility, receipt status, or extra mailing commitments.
- Treat the four-draft count and these four recipient groups as constraints for this specific mailing task, not universal rules for all alumni correspondence.

## Case F — delayed post-event gift communication and accurate gift characterization
Input: The anniversary event was held about two months ago. The user is preparing delayed thank-you / gift-coordination emails and wants to briefly explain that the department has recently been organizing and distributing the 60th-anniversary gifts in batches, so the timing feels natural without over-apologizing. The 「純支持」 recipient's gift is soy sauce; the user questions whether it should be described as something 「能留念的東西」.
Expected:
- Acknowledge the elapsed time lightly and naturally, using the actual recent batch-processing/distribution context where useful; do not imply the email or gift is being sent immediately after the event.
- Keep the explanation brief and factual; do not invent a delay cause, shipment date, or promise.
- Call the soy sauce what it is (the gift / soy sauce) rather than labeling it a keepsake or commemorative memento without a clear basis.
- Do not over-explain the internal distribution process or make the recipient feel responsible for the delay.
