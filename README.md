# Mutalba · مطالبة — motor claims desk

**Live site:** https://omnyaatef22.github.io/OMNA-Mutalba/
Part of [OMNA Automation Studio](https://omnyaatef22.github.io/OMNA-Automation-Projects/).

Mutalba handles a motor-insurance claim from the roadside to the decision:

1. **Report.** The customer fills in a phone form with the policy number, date, place, what happened and up to 3 photos.
2. **Check cover with rules, not AI.** Mutalba checks that the policy exists and was active that day, and that the cover type pays for own damage: third-party policies don't (clauses 2–3). It also checks whether the claim was reported within 7 days (clause 7).
3. **Read the damage.** Gemini lists the parts it can actually see and says whether to repair or replace each one. It also judges whether the damage fits the customer's account and whether the photos look like genuine, recent photos of a real car.
4. **Price it.** Parts come from an indicative Egyptian price list by car class (economy, mid, premium). Labour is charged at the best-rated approved garage's hourly rate, plus paint. Then the deductible is applied (glass has none, clause 5), the sum insured caps the amount, and a possible total loss is flagged (over 75% of the sum insured, clause 9).
5. **Score red flags in the open.** Each classic fraud indicator adds points with a sentence behind it:
   - a new policy
   - repeat claims
   - a late report
   - a story that doesn't match the damage
   - doubtful or reused photos
   - a very high estimate
6. **Route.** There are four routes:
   - **fast track:** covered, payable up to 15,000 EGP, no red flags and reported on time. Approved at once, with the garage authorised.
   - **adjuster:** covered but needs a person's review.
   - **investigate:** 40 points or more.
   - **decline review:** not covered as filed.

   A score never refuses a claim on its own.
7. **Decide.** Adjusters approve, ask for information or decline from email links, each behind a confirm page. Declines and requests must give a reason, which the customer receives.
8. **Track.** Each claim has a private tracking code. Adjusters get a morning queue that shows the claims past their SLA, plus weekly KPIs.

All data lives in one Google Sheet with these tabs: Policies, Claims, Events, Garages, Settings and Errors. Messages go out by email and Telegram. Mutalba does not use SMS.

## Workflows (6 · 103 nodes)

| File | What it does |
|---|---|
| `mutalba-0-setup.json` | Run it once. It creates the sheet with sample and demo policies, garages, a claims history, the policy wording and the price list. |
| `mutalba-1-claim-assessment-engine.json` | Sub-workflow: cover rules, Gemini photo assessment, estimate, red flags and route. |
| `mutalba-2-claim-intake.json` | Form `/form/mutalba-claim`: files the claim, approves fast-track claims and emails the adjuster and the customer. |
| `mutalba-3-adjuster-decisions.json` | `GET/POST /webhook/mutalba-decision`: approve, ask for information or decline, each with a confirm page. |
| `mutalba-4-sla-reports-errors.json` | The 08:10 queue, Sunday KPIs and the error workflow. |
| `mutalba-5-website-live-api.json` | `mutalba-demo-claim` (10/h, demo policies only), `mutalba-track`, `mutalba-board`, `mutalba-ask` (20/h). |

## Setup
1. Import every file into n8n. Connect these credentials: Google Sheets OAuth2, Gmail OAuth2, Google Gemini (PaLM) API and Telegram (optional).
2. Run **Mutalba 0** and copy the spreadsheet ID it returns. Replace `YOUR_SPREADSHEET_ID` in workflows 1–5 with that ID.
3. Replace `YOUR_ENGINE_WORKFLOW_ID` with the ID of Mutalba 1.
4. Set **Mutalba 4** as the error workflow of the others.
5. In the **Settings** tab, fill in:
   - `adjuster_email`
   - `telegram_chat_id`
   - `n8n_base`
   - `site_url`
   - `fast_track_limit`
   - `fraud_review_score`
   - `sla_hours`
6. Publish workflows 1–5.

The insurer, policies and garages are fictional samples, and the prices are indicative. This is a demonstration, not insurance advice.

Built with n8n by Omneya.
