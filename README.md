# DeskFlow

A planned service desk for tracking employee access, laptop assignments and support requests from a new starter's first day through equipment return.

**Status** · Planning. No application code yet.

## First milestone

Use a fictional employee and two test laptops to demonstrate onboarding and offboarding.

1. Open an onboarding ticket with a manager, department and start date.
2. Assign an available laptop and record the asset tag and handover.
3. Track account setup and access approval separately from device delivery.
4. On departure, record access removal and keep the return ticket open until the laptop comes back.

The first demo should prevent double-booking a laptop and show who approved each change.

## Proposed stack

Next.js, TypeScript and PostgreSQL with Playwright tests. Start with synthetic records. Later, connect a separate Microsoft test tenant through Microsoft Graph to explore Entra ID and Intune.

## Demo boundaries

Public demos will use fictional staff, devices and tickets. Keep tenant credentials, access tokens and real employee records outside the repository.
