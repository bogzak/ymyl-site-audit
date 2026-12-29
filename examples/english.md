# Worked examples in English

All scenarios and figures are fictional. Use the actual inspection date, sources and jurisdiction in a report.

## Reviewing an alert service

A town's warning page shows “No active warnings” after the data feed fails. The supplied test log records a timeout at 10:05. The screenshots show the successful and failed states. There is no independent record of whether a warning was active.

| Check | Verdict and evidence | Consequence, priority and retest |
|---|---|---|
| Distinguish stale or missing data from a valid empty response | Failed. The timeout and successful empty response produce the same message. Project practice S1 | Urgent. People may rely on a false all-clear. The service owner should show an unavailable state, time of the last successful check and verified official fallback. Retest empty, active, expired, failed and recovered states. |
| Accuracy of the actual warning at 10:05 | Unverified. The source record for the town and time is missing | Request the authority's dated bulletin urgently. The timeout alone cannot establish that an alert was missed. |

The topic is clear YMYL because the message can affect physical safety. A general article about local weather patterns can have a different risk profile.

## Requirements for a benefits checker

A private service screens applicants for two regional programs. Its output is preliminary. No design is available.

| Object | Requirement and basis | Acceptance test | Priority and owner |
|---|---|---|---|
| Results screen | Identify the operator and decision-making agency. Show the official application route. Project practice G1 and G3 | Use one verified test case per region. The correct agency and destination appear before any paid offer. The checker never describes its estimate as an award. | High, product owner |
| Rules | Use a dated version of each agency's eligibility criteria. Store the applicable period with the result. Project practice C5 and G2–G3 | For the same household, switch region and verify the corresponding rule and official route. Omit an essential input. The output explains what is missing and makes no definitive determination. | High, rules editor and engineer |

## A clinic with a patient community

A patient describes how they coped with treatment. The clinic quotes a sentence in a sales banner as proof of effectiveness. Preserve the support discussion if safe and authorized. Assess the banner separately. Ask the clinical editor to substantiate the claim for the target population and the privacy lead to confirm the right to reuse the story. Remove the unsupported inference from the promotional copy and verify all reused excerpts. A pseudonym alone is no reason to fail the original post.

## One language, two markets

A provider has two Russian-language mortgage pages. One serves Moscow and the other Berlin. The team asks in English for an audit with suggested corrections in the page language. No search targets are specified.

Use English for the report and Russian for copy changes. For search guidance, use [Google](../references/google.md) and [Yandex](../references/yandex.md) for Moscow and Google for Berlin. State these defaults. If the team targets only Yandex, use that target for both pages. For each offer identify the real lender and applicable market before evaluating disclosures.

In English translation, both pages say “Application approved” immediately after a calculator estimates eligibility. The suggested Russian correction means **“Preliminary estimate. The lender makes the decision after you apply.”** Verify the final screen, any email and the next step. A calculator result cannot demonstrate lender approval.

## A legal filing service

**Request.** “The portal says my appeal is filed. The only record is a receipt from the firm. Audit the status message.”

**J2–J3, J7.** Establish the governing procedure and whether receipt by this firm has any filing effect. Agency or court receipt remains unverified. If a redacted log shows transmission has yet to start and official delivery is required, the message fails. Show the actual stage and verified next step. Retest rejection and resubmission before the cutoff.

## A rental deposit

**Request.** “The lease names one payee and the listing directs the deposit to another. What should the site change?”

**H2, H4.** Flag the contradiction before payment. Request the current mandate for this property and authority to receive this payment. The mismatch alone cannot establish fraud. Verify one consistent, independently confirmed recipient across the agreement and payment instructions. Retest a second listing after an agent change.

## Training sold with work

**Request.** “The vacancy promises 4,000 a month. The agreement says 3,000 with a possible bonus of up to 1,000. Applying requires buying a course.”

**E2–E3, E6–E7.** Recalculate without a bonus. A guaranteed 4,000 is unsupported. State the base and conditional bonus separately. Verify whether there is an actual job, who receives the training payment and what completion entitles the applicant to. For placement through Google's jobs feature check [its specific rules](../references/google.md). Avoid extrapolating a feature condition to all search results.

## Election coverage

**Request.** “The official feed shows all precincts reporting. Our headline says the result is certified. The bulletin still says preliminary.”

**P4, P8.** Verify the contest and timestamp. Under this bulletin the finality claim fails even if the numbers match. Label the preliminary result and check summaries, notifications and graphics. Before restoring the claim request evidence of the official step for this jurisdiction.

## Canceling financed care

**Request.** “The clinic lets patients cancel appointments. The bank provides financing. Does a cancellation receipt prove the patient's balance is zero?”

**M3, F14.** A verified receipt can establish the clinic's cancellation. Request the bank's settlement terms and a redacted or synthetic case showing the refund, outstanding balance and scheduled debits. Leave loan closure unverified until the bank's evidence supports it.

## An audit based on three screens

An intermediary offers installment payments for a course. The description of screen A shows ten payments of 90 and a total of 900. Screen B lists a mandatory fee of 30 on top of the installments. Screen C shows a policy link. The policy page is unavailable for inspection. The market is unknown.

**Finding.** This is clear YMYL because the discrepancy can influence a decision to take on debt. Correct the total before collecting applications. The evidence covers only the descriptions of the three screens. The basis is the stated terms and project checks F2 and C12.

| Check | Verdict and observation | Priority, fix and acceptance test |
|---|---|---|
| Total amount | Failed. Screens A and B imply 930. The visitor sees 900 at the point of choice. | High. The product owner should verify the rates and show the fee and total on both screens. Repeat for another term and reconcile with the payment schedule. |
| Policy link present | Met within the scope of screen C. The link is visible. | Keep the link visible when revising the form. |
| Policy accessibility and content | Unverified. The policy itself is missing from the evidence. | Obtain the text and test the link before data entry. Identify the operator and recipients. |

This example leaves the statutory cost of credit, the intermediary’s legal status and any effect on rankings undetermined.

## Requirements for a clinic

A clinic is opening two branches. Visitors can request a callback. They cannot choose an appointment time online.

| Object | Requirement and basis | Acceptance test | Priority and owner |
|---|---|---|---|
| Doctor’s profile | Label the action “Request a callback.” Use the clinic directory for the branch and service. Project practice M3 | Select a doctor at branch A. The form retains A and the chosen service. Repeat for B. The acknowledgment confirms only the request. | High, developer and directory owner |
| Request routing | Preserve the selected branch when the request reaches the operator. Project practice M3 | In an authorized test, verify both recipients against the choices. If a service is unavailable, show an alternative and ask the visitor to choose. | High, booking team |

A license check needs the country, provider, type of care and address. Check the feed to Yandex’s Doctors program when the clinic participates.

## Public information and archives

A newsroom publishes two lists of polling places. The old one carries its year and an “Archive” label. A new guide links to the old list from a button marked “Where to go today.” Check the destination and current information with the relevant election commission. Fix the link and its copies. The historical list can stay with its coverage period clearly marked. This preserves the record and reduces the risk of sending a voter to the wrong address.

## A report and an edit in different languages

**Request, translated from Russian.** “Check the London clinic page for Google. An appointment requires telephone confirmation. The button currently says ‘Book now’.” The user needs a report in Russian and button copy in English.

Suggest **“Request a callback”** with **“Your appointment is confirmed only after we call you.”** Check that the form and follow-up message make the same promise. Leave the callback time open if unknown. Explain the Google basis within the requested scope. The legal requirements depend on the provider and place of service.

## Two search engines, one scheduling error

A Moscow clinic’s Russian-language page offers Saturday visits. The doctor works only on weekdays. The mockup shows the schedule and a form with Saturday unavailable.

- **Shared check M3.** Remove the unavailable option. Match the profile to the schedule and retest a working day and an unavailable day.
- **Google.** Can the offer meet every condition in the query, including Saturday? The discrepancy matters to visitors under the [Needs Met criteria](../references/google.md).
- **Yandex.** Check the promise against the actual service. Compare the feed with the schedule under the [Doctors program conditions](../references/yandex.md) if the clinic participates. The mockup provides no evidence about the feed or any penalty.

## A home under construction

**Request.** “Audit a developer’s website. The building is due for commissioning in June. The contract lists September for key handover. The reservation form promises a June move-in.”

**H5.** Match the building, phase and contract version. A June commissioning date alone cannot support the move-in promise. Check the exact handover clause. A September deadline can allow earlier handover. Remove the unconditional promise until verified. Test another building and an old link. If the site offers a mortgage, add F2 and H6.

## Legal assistance with a benefit appeal

**Request.** “A service helps challenge a benefit denial. The site says ‘Appeal filed’. The log shows only that a lawyer received the documents. What should we check?”

**G6, G9 and J2–J3.** Request confirmation of receipt by the competent authority. Keep filing unverified until there is evidence. If the queue shows that transmission has yet to start, the message is incorrect. Give the actual stage, the responsible party and a verified way to check progress. Urgently establish the decision type and the event that starts the appeal period. Test rejection and resubmission in a test environment.

## Employment after training

**Request.** “Check an online school’s employment claim. Of 80 graduates, 20 answered its survey and 15 of those are employed. The school says 75% of graduates found work thanks to the course.”

**E8.** The data support a 75% employment rate among respondents. The other 60 did not respond. The timing of employment and its connection to the course are unknown. Suggest “Of 80 graduates, 20 took the survey. Of those, 15 reported being employed.” Add the period and survey method after verification. If the school offers a specific position, check the vacancy and guaranteed pay separately under E1–E2.

## A clinic with installment payments

**Request.** “The selected branch changes in the booking form. The clinic promises that canceling treatment automatically closes the loan. We have no agreement from the bank.”

**M3 and F14.** Test branch selection in both directions. If the switch is confirmed, correct the handoff of the chosen address. Loan closure terms remain unverified. Ask the bank where the refund goes and what happens to the outstanding balance and scheduled payments. Compare the booking cancellation and bank confirmation in a test environment. Clinical assessment of treatment falls outside this request.
