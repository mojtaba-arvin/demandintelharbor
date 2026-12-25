# Product Discovery and Validation

## Discovery objective

Determine whether industrial commercial and planning teams have a recurring need to qualify demand signals from customer interactions before formal orders exist, and what evidence makes those signals useful and trustworthy.

## Candidate users and workflows

Candidate roles include sales and account teams, demand planners, procurement professionals, production planners, and operations managers. These roles, their responsibilities, and buying/approval authority remain hypotheses.

Representative workflows to investigate:

- Review early inquiries and negotiations for potential future demand.
- Understand which product configurations, quantities, and dates were actually stated.
- Distinguish tentative interest from a firm customer commitment.
- Track how customer requirements change across interactions.
- Explain why a demand signal was created and which source evidence supports it.
- Decide whether a reviewed signal should be considered by forecasting or downstream planning workflows.

## Product and domain questions

### Signal meaning and qualification

- What counts as an actionable early demand signal in each target industry?
- Which statements represent interest, an estimate, a request for quotation, a negotiation position, or a confirmed commitment?
- How should contradictory or revised statements be represented?
- Which customer, product, configuration, quantity, unit, and time references are essential?
- When should the system abstain or ask for human clarification?

### Workflow and users

- Who reviews a signal and who is accountable for accepting it into a planning process?
- How do sales, demand planning, procurement, and production teams exchange early demand information today?
- Which existing CRM, ERP, or planning workflows already capture the same evidence?
- What level of automation is acceptable before a person reviews a signal?

### Evidence and data

- Which interaction records may be used, and under what access and retention rules?
- How should source references, timestamps, authorship, and revisions be preserved?
- What evidence is needed to reproduce an extracted signal?
- How should missing, stale, duplicated, or ambiguous interaction data be handled?

### Downstream planning context

- Which decisions are influenced by early demand signals?
- What does a downstream forecasting capability need as input, and what should remain outside this product?
- How should signal confidence and uncertainty be communicated without implying calibrated forecast probability?
- How can a signal be withdrawn or corrected after downstream consumers have used it?

## Validation dimensions

1. **Signal extraction quality:** whether relevant requirements are identified correctly from representative interactions.
2. **Qualification quality:** whether tentative, estimated, negotiated, and confirmed statements are distinguished reliably.
3. **Evidence completeness:** whether each signal can be traced to its source and relevant context.
4. **Revision handling:** whether changed or conflicting customer statements remain understandable.
5. **Uncertainty handling:** whether ambiguity and missing information are visible and do not become false precision.
6. **Workflow usefulness:** whether intended users can review signals and make better-informed planning decisions.
7. **Downstream compatibility:** whether qualified signals can be understood by separate forecasting or planning capabilities.
8. **Privacy and authorization:** whether access, retention, deletion, and audit expectations for interaction data are satisfied.

No numeric acceptance threshold is set here. Thresholds require representative interaction data, agreed ground truth, and validation with intended users.

## Open questions

- Which industrial segment and workflow should be validated first?
- Which interaction sources contain the most useful pre-order evidence?
- How will ground truth for extracted demand signals be established?
- What is the acceptable false-positive and false-negative burden?
- Who owns final signal review and downstream planning acceptance?
- Which forecasting/planning capability should consume signals, if any?
- What evidence and data rights are required for a credible pilot?

This document records discovery questions and validation dimensions only. It does not create an implementation order, architecture decision, or release commitment.
