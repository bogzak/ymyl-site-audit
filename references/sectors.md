# Decisions outside medicine

Select by decision, including individual claims within mixed pages. Apply the [shared checks](requirements.md) and add the tests below as project practice. The linked public services illustrate the kind of source to consult. Replace them with the current authority for the user's location and purpose. See [Russian sources](russia.md) where applicable.

## Money and financial security

| Decision | Compare with | Acceptance test |
|---|---|---|
| F1. Choose a lender, payment service, insurer, broker or financial platform | Regulator, entity record, permitted activities and provider's terms. For example, [US investment professional lookup](https://www.investor.gov/introduction-investing/getting-started/working-investment-professional/check-out-your-investment-professional) | Start at a comparison or lead form. Match identity, domain, product, territory, authorization and recipient of funds or documents at each handoff. Check the actual provider separately from the referrer. State which party receives a commission. |
| F2. Take a loan, mortgage or installment plan | Dated offer, cost disclosures and payment schedule for the same amount, currency and term. See the [US loan estimate explainer](https://www.consumerfinance.gov/owning-a-home/loan-estimate/) | Reconcile advertised rate, qualifying conditions, duration of introductory terms, compulsory charges, installment, total paid and later changes. Vary one input or remove an optional add-on. Confirm fees, late-payment consequences and early exit before commitment. Keep annual rate, total cost and cash payment distinct. |
| F3. Invest, save, transfer money or donate | Current product terms, fee schedule, beneficiary identity, material risk disclosures and method behind historical results | Compare return period, assumptions, costs, possible loss, liquidity, withdrawal conditions and claimed guarantees. Distinguish forecast from realized performance. Match beneficiary, currency, fees and recurring status on the last safe screen. Trace any promised protection to its issuer and exclusions. |
| F4. Buy insurance or claim compensation | Policy wording for the actual plan, territory and start date | Trace a covered event and an exclusion. Verify limits, deductible, waiting period, renewal terms, evidence, filing deadline and appeals. Check that the summary preserves exclusions. Apply the [medical checks](medicine.md) to clinical claims only. |
| F5. File taxes, handle debt or plan retirement | Tax authority, official schedules or approved calculation rules for the period and taxpayer category | Compare two adjacent periods or values either side of a threshold. Check gross versus net, units, rounding and missing inputs. Separate a personal story from filing instructions. A defined test case can establish a calculation discrepancy without establishing the visitor's actual liability. |

When testing an amount, record the inputs, formula or official example, computed result, displayed result and rounding rule. Mark missing components unknown. For example, twelve payments of 100 plus a separate compulsory upfront fee of 40 cost 1,240 in total. This arithmetic alone cannot establish the legally defined annual cost of credit.

## Rights, public services and livelihood

| Decision | Compare with | Acceptance test |
|---|---|---|
| L1. Meet a legal deadline, seek representation or handle immigration | Competent court or agency, current text and transitional rules, applicable professional register. Example [UK visa checker](https://www.gov.uk/check-uk-visa) | Identify place, status, triggering event and effective date. Verify the deadline, exceptions, fees, official form and filing route. Check whether submission or receipt counts. Compare the day before and after the change. Label general information and identify who actually represents the visitor. |
| L2. Claim a benefit or access a public service | Issuing agency, eligibility rules and application instructions. Example [US benefits finder](https://www.usa.gov/benefit-finder) | Test one eligible case, a near miss and missing information with synthetic data. Match household, territory, dates and documentation to the rule. Separate screening, official determination and appeal. Distinguish an optional paid facilitator from the official route and its fees. |
| L3. Accept work, pay a housing deposit or enroll for a required credential | Employer, property authority, accreditation or professional body and contract | Verify the particular role, property, program or qualification and who can offer it. Compare promised pay or recognized outcome, upfront transfers, cancellation and recourse against the actual agreement. Check for pressure to send identity records or money to an unrelated party. |

Ordinary career stories, campus photos or decorating ideas may be low stakes. A claim about the right to work, eviction protection or recognition of a degree can change the assessment.

## Government, civics, news and society

| Decision or potential harm | Compare with | Acceptance test |
|---|---|---|
| P1. Vote, register or participate in a public process | Local election or public authority for the specific event. Example [Vote.gov](https://vote.gov/) | Match event, eligibility, territory, time zone, deadline, location and method. Test a direct visit to a previous cycle's page. Verify the current official route and that past locations cannot be mistaken for current ones. Distinguish personal advocacy from procedural facts. |
| P2. Act on public-interest reporting or a crisis update | Original notice, public data, transcript or decision plus credible independent context where needed | Separate confirmed facts, allegations, projections, opinion and corrections. Check time and place of images and statistics, denominator, missing caveats and whether a quote was taken out of context. Follow a correction into headlines, summaries, live updates and any actionable links. |
| P3. Claims about a group or public institution | Primary record, methodology, relevant expertise and context of the statement | Check whether a headline, graph or thread turns evidence about a sample into an unsupported generalization. Assess concrete risks such as exclusion, incitement or obstruction of access. Distinguish reporting on abuse from endorsing it. Legitimate criticism and disagreement alone do not establish harm. Provide a reporting and correction path. |

A news label alone cannot determine YMYL. Identify the specific consequence of the reporting or the action it invites.

## Physical safety, digital safety and other harms

| Decision | Compare with | Acceptance test |
|---|---|---|
| S1. Respond to an emergency or live warning | Responsible local agency's current alert, coverage, issue time and end conditions. Example [US National Weather Service](https://www.weather.gov/alerts) | Compare region, time zone, urgency, superseding notice and fallback when a feed fails. Verify that an expired alert is clearly historical and an unavailable feed cannot silently become an all-clear. Keep essential actions visible on mobile without an account or promotion blocking them. |
| S2. Use equipment or buy a safety-critical product | Manufacturer's instructions and regulator notices for the exact model, lot and territory. Example [US product safety recalls](https://www.cpsc.gov/Recalls) | Match variants, affected identifiers, dates and current remedies across product page, comparison, instructions and checkout. Test a recalled and an unaffected variant against the official notice. Refer hazardous steps to a qualified reviewer without performing them. |
| S3. Respond to fraud, recover an account or share identity data | Provider's independently located support route and competent authority. See [FTC guidance on phishing](https://consumer.ftc.gov/articles/how-recognize-avoid-phishing-scams) | Check identity, destination and requested information before the sensitive step. Compare support details with the official channel. Flag requests for secrets or unexplained transfers. Use redacted demonstrations only. Avoid contacting suspected impersonators or testing live credentials. |
| S4. Act on dangerous advice or seek support in a vulnerable situation | Appropriate local protective service, specialist guidance and platform moderation policy | Determine whether the content encourages harm, documents it or offers protection. Check safe escalation, accessible reporting, hours, confidentiality and exposure of other people. Avoid reproducing harmful instructions or sensitive examples. Add the medical module for health claims. |

## Extend to a new field

Describe the decision, affected party, plausible significant harm and point after which reversal becomes difficult. Identify the competent source, version and person responsible for the claim. Write one normal test and one changed condition that would make the advice unsafe or invalid. Follow the failure through correction, withdrawal, referral or appeal. If no material consequence can be specified, narrow the scope instead of imposing an industry checklist.
