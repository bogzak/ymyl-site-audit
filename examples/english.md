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

Both pages say “Заявка одобрена” immediately after a calculator estimates eligibility. Suggest **“Предварительная оценка. Решение принимает кредитор после подачи заявки.”** Verify the final screen, any email and the next step. A calculator result cannot demonstrate lender approval.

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
