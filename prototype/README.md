# AI Car Repair Assistant with Verified Outcomes: Working Prototype

CS3151 Software Engineering, Effat University, Fall 2026
Team: Anosha Kanwal (leader), Amira Atiah, Busra Suleymanoglu

Live prototype: https://claude.ai/artifact/UXZm6xEDcv1iMqdiQcRmeV

## What it is

A single-page web app (`index.html`: HTML, CSS and JavaScript in one file, with no build step and no external libraries). It covers the full trust-verification loop described in the SRS (Section 11.3):

AI triage → safety level → matched shops → quotes (fixed price, estimate or inspect first) → revised quote approved in the app → job outcome → price confirmation → 7-day fix check → shop scores and AI accuracy, plus disputes.

There are three roles, switched with the buttons at the top:

- **Driver**: describes the problem, answers follow-up questions, sees the triage result and safety level, compares shops on the map, sends the case, compares replies, books an inspection, accepts a quote, approves or declines extra work, confirms the price and the fix, and can dispute a job.
- **Workshop**: sees the symptom summary and areas to check (not the AI's verdict), replies with a fixed price (default), an estimate or "inspect first", requests approval for extra work, records the outcome, and sees its own verified record.
- **Admin**: AI accuracy per specialty with the below-60% safeguard, ranking weights, workshops (verify or add), disputes and the audit log.

## How to run it

1. **With the real AI (recommended):** open the live link above while signed in to Claude. The page asks Claude for the follow-up questions and the triage result, and saves cases in a shared database, so all three roles see the same data.
2. **Offline:** open `index.html` in any modern browser. The AI is not available there, so the app uses its degraded mode (NFR-03): the driver chooses the specialty manually. Everything after that works, with data kept in memory until the page is reloaded.

## Code map (inside `index.html`)

| Section (search for the comment) | What it does | SRS link |
|---|---|---|
| `reference data` | 8 specialties, maintenance services, 20 fictional Jeddah workshops with sample history, sample AI accuracy | 11.3 |
| `helpers` | Formatting, distance, IDs | |
| `store` | Shared database when available, in-memory otherwise; write queue; audit log | FR-26, FR-29 |
| `scores and AI accuracy` | Quote-held, unapproved-increase, first-time-fix and fixed-price rates; 90-day accuracy; safeguard threshold | FR-20 to FR-22 |
| `safety rules` | Red-flag rules; the highest of the AI, driver and rule levels applies | FR-05, FR-06 |
| `ranking` | Weighted score (record 40, time 30, budget 20, open now 10), New label, up to 3 reasons | FR-08 to FR-11 |
| `AI calls` | Follow-up questions and triage with a 20 s timeout; confidence gating | FR-02 to FR-04, FR-07 |
| `DRIVER`, `WORKSHOP`, `ADMIN` | Screens for each role | UC-01 to UC-11 |
| `actions` | Every button and form: send, quote, book, accept, revise, outcome, confirm, fix check, dispute, admin changes | |

## What is simulated

As listed in SRS Section 11.3:

- The 20 workshops and their history are made up.
- The map is a schematic of Jeddah, and travel time is estimated from straight-line distance instead of Google Maps.
- Notifications appear in the app only.
- The 7-day fix check uses a "Skip 7 days" button.
- The 48-hour quote expiry and the 14-day dispute limit are not enforced.
- The audit log has no hash chain (NFR-14).
- Demo shortcuts ("Shops reply now") let one person run a whole case alone.
