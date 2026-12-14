# Referly — B2B Referral & Affiliate SaaS

**Project area:** Business systems, referral workflows and SaaS product development  
**Technology in the codebase:** Next.js 14, TypeScript, Supabase / PostgreSQL, Drizzle ORM, Supabase Auth; Puck CMS is used in the related referral-page CMS work.  
**Source repository:** [ref-affiliate-b2b-saas](https://github.com/mzawavi-tech/ref-affiliate-b2b-saas) — private repository; external reviewers cannot inspect its source without access.

## Business problem

A business operating a referral programme needs a consistent way to identify who referred a customer, connect referral activity to a booking or conversion, apply the relevant reward rules and provide administrators with visibility of the process.

The longer-term product direction is a B2B platform where different businesses can operate their own affiliate programmes with separation between tenant data.

## Core business workflow

```text
Business / Tenant
   -> Affiliate Programme
      -> Agent / Affiliate
         -> Referral Link or Code
            -> Customer / Lead
               -> Booking or Conversion
                  -> Reward / Commission
                     -> Admin Review
```

## Scope represented in the current codebase

- Referral-page and affiliate workflow foundations.
- Referral-code handling and attribution.
- Booking-to-reward workflow wiring.
- Administrative workflow and dashboard development.
- A documented target architecture for tenant-aware B2B operation, role separation and database-level isolation.

## Current implementation status — important distinction

The repository README records the project as a **ported, single-tenant codebase and pre-multi-tenant** at the time of that documentation. It reports **222/222 tests passing** and a clean typecheck for that recorded state. The last-mile booking-to-reward chain and dashboard are part of the stated Phase 1 work.

The multi-tenant architecture is a target design, **not yet implemented in the codebase** according to the architecture document. The current code should not be represented as a completed multi-tenant SaaS or as having tenant isolation already delivered.

## Technology and architecture

- Next.js 14 App Router and TypeScript
- Supabase / PostgreSQL
- Drizzle ORM
- Supabase Auth
- Planned tenant-aware data model and Row-Level Security (RLS) architecture
- Puck CMS in the related referral landing-page CMS project

## My contribution

- Mapped the referral business model and user journey.
- Translated registration, referral attribution, booking and reward needs into workflow requirements.
- Defined business rules and hand-offs for booking-to-reward processing.
- Directed AI-assisted implementation and reviewed system behaviour against the intended process.
- Followed the project roadmap and distinguished implemented single-tenant functionality from the future multi-tenant target.

## Interview walkthrough

A useful walkthrough can show:
1. The referral journey from agent code to customer booking.
2. How referral attribution is expected to persist through the workflow.
3. The booking-to-reward business rules.
4. The administrator's review responsibilities.
5. The difference between the current single-tenant implementation and the future multi-tenant architecture.

**Confidentiality and access:** The source repository is private. This public case study provides a high-level explanation only; it does not expose credentials, customer records or private source code.
