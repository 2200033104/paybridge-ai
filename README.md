# PayBridge AI
**Tagline:** Know your cost. Prepare your payment. Reach your university on time.

PayBridge AI is a concept prototype for the Paytm Cross-Border and International challenge. It focuses on Indian students and families planning overseas university tuition payments.

## Run locally
1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. No build step or API key is required.

## Prototype features
- Tuition amount and currency planning for USD, GBP, CAD and AUD
- Estimated INR total with a transparent fee breakdown
- Editable illustrative exchange rate and transfer fee
- Student document-readiness checklist
- Deadline planning reminder using an illustrative five-day planning window
- Rule-based payment preparation copilot

## Important limitations
This is a front-end concept prototype. It does not connect to Paytm, banks, payment networks, live FX feeds, identity verification or document-validation services. Rates, fees and timelines are user-entered or illustrative. It does not initiate or receive real payments and is not financial, legal or tax advice.

## Proposed production architecture
- Frontend: React / TypeScript
- API: Python + FastAPI
- Data: PostgreSQL
- AI layer: retrieval-grounded LLM assistant with refusal/escalation rules
- Integrations: authorised cross-border payment provider, FX quote provider, university payment instructions and status webhooks (subject to partnerships and compliance approval)

## Responsible design
- Display quote timestamp, source, expiry and all known charges before confirmation.
- Never promise a delivery date; show provider estimates and uncertainty.
- Never collect/store identity documents in this demo.
- Do not make eligibility, legal or tax determinations with an LLM.
- Require regulated partners and appropriate compliance controls before any real-money functionality.

## Suggested demo walkthrough
1. Enter a tuition amount and choose destination currency.
2. Change the illustrative exchange rate and transfer fee; observe the total INR estimate.
3. Select a deadline and see the planning buffer.
4. Toggle document checklist items.
5. Ask the copilot about documents, forex or delays.

## Pitch
See `PayBridge_AI_Pitch.pdf` for the concept pitch.
