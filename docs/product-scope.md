# Product Scope

## Product domain

DemandIntelHarbor focuses on early industrial demand sensing: interpreting pre-order customer inquiries, calls, negotiations, and technical requirements to produce contextual signals for procurement, production, and raw-material planning.

## Capability areas in scope

The following areas describe the intended product boundary, not a claim of implemented functionality:

- **Interaction context:** organize relevant customer and commercial context from early interactions.
- **Requirement understanding:** identify product, configuration, quantity, timing, and technical requirements when explicitly available.
- **Signal qualification:** distinguish confirmed statements, tentative interest, estimates, options, questions, and unresolved details.
- **Evidence traceability:** make the source interaction and supporting passage or record inspectable.
- **Revision awareness:** represent changes in quantity, timing, configuration, and customer intent without erasing prior context.
- **Demand signal review:** present qualified signals and uncertainty for human assessment.
- **Planning context:** make reviewed signals available as context for procurement, production, and raw-material planning workflows.

## Boundaries and exclusions

The current concept does not establish ownership of:

- A general-purpose demand-forecasting model, training lifecycle, forecast runtime, or forecast evaluation engine.
- Inventory optimization, production scheduling, capacity optimization, procurement execution, or purchase-order creation.
- Autonomous commercial commitments, customer promises, contract interpretation, or negotiation decisions.
- A universal CRM, ERP, MES, or supply-chain integration platform.
- A particular conversation channel, language, extraction model, provider, event transport, data store, or deployment model.

A downstream planning or forecasting system remains responsible for its own algorithms, constraints, policies, and operational decisions.

## Human decision boundary

A signal extracted from an inquiry or negotiation is decision support, not an order or an authorization to procure, manufacture, or reserve capacity. Qualified commercial and planning personnel retain responsibility for validating the signal and deciding whether it should influence downstream plans.

## Evidence and validation boundary

A useful demand signal needs enough context to identify its source, customer and product references, stated quantity and timing, uncertainty, and revision history. The product must not turn missing or ambiguous information into false precision. The appropriate evidence threshold and review process remain discovery questions.

This document records product scope only. It does not select architecture, implementation, models, providers, integrations, storage, deployment, or release decisions.
