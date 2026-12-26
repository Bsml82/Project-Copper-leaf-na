# Model choices for Copperleaf jobs

Date: 26 December 2026

## What my app shows today

- Primary models: Opus 5.6, Fable 5.2, Sonnet 5.6, Haiku 5.5.
- Effort levels, offered by all four: Low, Medium, High, Extra and Max. Medium is the recommended setting.
- Under More models: including Opus 5.5, Sonnet 5.5, Fable 5.1, Sonnet 5, Opus 5, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6 and Sonnet 4.6. Haiku 4.5 appears disabled.

## My choices

| Job | Model | Effort | Why |
|---|---|---|---|
| Matching payments | Sonnet 5.6 | Medium | Payment matching requires accuracy and structured comparisons using code, with unmatched or ambiguous transactions flagged for human review. |
| The month-end report | Opus 5.6 | High | Month-end reporting requires detailed financial analysis, reconciliation, identification of unusual variances and professional judgment, with figures verified using code. |
| Drafting a reminder | Haiku 5.5 | Low | Drafting a payment reminder is a routine, template-based task using verified invoice details, with human review before sending. |
| Summarising a customer email | Haiku 5.5 | Low | Summarising a routine customer email involves extracting key facts, requests and deadlines, with any ambiguity flagged for human review. |
| A decision note for Amira | Opus 5.6 | High | A decision note requires evaluating alternatives, financial implications, risks and supporting evidence to provide Amira with a well-reasoned recommendation. |

## Tested

My three Harbourline runs of the same prompt, from rows 17 to 19 of field-notes.md.

| Run | Setting | Time | Right? | Sections right? | What it left out or added |
|---|---|---|---|---|---|
| Test 1 (row 17) | Haiku 5.5, Low | 10 seconds | Partly right | Yes. Sections 4.1, 4.2, 4.3, 4.4 and 10.3 were correctly referenced. Quotations were incomplete. | Left out: the requirement to notify the Owner when the credit limit exceeds 10,000. Also exceeded the three-line instruction. |
| Test 2 (row 18) | Opus 5.6, Medium | 8 seconds | Partly right | Yes. Sections 4.1, 4.2, 4.3, 4.4 and 5.1 were correctly referenced, although the 65-day estimate was an assumption. More complete policy references. | Added: a 65-day overdue estimate, based on an assumed reminder schedule and not verified against the invoice due dates. Also exceeded the three-line instruction. |
| Test 3 (row 19) | Haiku 5.5, Low | 7 seconds | Partly right | Yes. Sections 4.1, 4.2, 4.3 and 4.4 were correctly referenced. Quotations for Sections 4.1 and 4.3 were incomplete. | Included the Owner notification requirement this time, with no unsupported overdue estimate. Also exceeded the three-line instruction. |

All three tests identified the correct sections, although the completeness of the quotations varied.

### Where the cheaper setting is good enough

Haiku 5.5 with Low effort is sufficient for drafting payment reminders and summarising routine customer emails. Both tasks involve limited judgment, straightforward information processing and human review. The tests showed that Haiku understood the key requirements but occasionally missed details, making it less suitable for complex financial analysis or decision-making.

### What always picking the strongest would cost Copperleaf

Always choosing the strongest model would consume more usage allowance, potentially increase costs and leave less capacity for complex work. My tests showed that Opus was not always slower, but it introduced an unverified assumption. Using a stronger model does not eliminate the need for human review. I would match the model and effort to the complexity and risk of each task.
