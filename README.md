# Sellmate AI

Independent B2B buyer–supplier discovery and matching platform.

## Scope
- Discover and qualify active procurement demand.
- Identify suppliers and retain source evidence.
- Match buyer requirements to supplier capability, country, price and delivery constraints.
- Track duplicate, expired and uncertain demand separately.
- Route legal/identity evidence to human review; public records are not identity verification.
- Maintain broker, assignment and deal records with an auditable history.

## Market focus
Initial market focus: China, India and selected Arab markets. United States sourcing is excluded from the initial pilot.

## Architecture
- Cloudflare Workers + D1 currently host the legacy API and staging data.
- Railway project Sellmate AI is provisioned for the next application deployment.
- TinyFish is available as a research/automation provider, but no verified TinyFish integration is deployed in the Cloudflare Worker yet.

## Security / recovery
This repository is currently public and must contain only non-sensitive documentation until its visibility is changed to Private. Do not commit credentials, customer data, database exports, production secrets, or proprietary source code while public.

The legacy source and D1 data recovery are in progress. This README is a project scope record, not a claim that source recovery or deployment is complete.
