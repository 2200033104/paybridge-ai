# PayBridge AI — Architecture & Demo Notes

## User
Indian student / parent paying an overseas university tuition invoice.

## Journey
University invoice → enter amount/currency/deadline → compare total-cost components → check document readiness → review timing risks → proceed only through an authorised payment partner → receive status updates.

## Key differentiator: Tuition Payment Readiness Intelligence
A combined view of:
- **Cost readiness:** amount, FX rate, fees, quote timestamp/expiry (future live integration)
- **Document readiness:** checklist mapped to provider-specific requirements (future verified rules)
- **Deadline readiness:** provider estimate + weekends/holidays + university posting buffer (future data integrations)
- **Decision support:** explain gaps and recommend the next safe action, not execute a payment autonomously

## Data flow (proposed)
Student UI → PayBridge API → Cost engine / deadline engine / checklist service → grounded AI copilot → authorised partner API → webhook/status reconciliation → student dashboard.

## AI safety
The copilot should retrieve from approved, versioned sources. It must cite the source and effective date, distinguish general guidance from provider-specific requirements, and escalate uncertain or high-impact questions to a human/provider. It must not invent FX rates, guarantee delivery, or provide legal/tax advice.

## Evaluation plan
- Cost calculation accuracy against deterministic test cases
- Fee disclosure completeness
- Checklist precision against approved partner requirements
- Deadline warning quality across weekends/holidays and different buffers
- Copilot groundedness, refusal accuracy and escalation rate
- Usability testing with students and parents

## Business value hypothesis
A transparent planning journey may reduce payment confusion, incomplete submissions and avoidable support contacts while increasing trust and conversion to an authorised cross-border payment journey. These are hypotheses to validate with user research and partner data, not measured results.
