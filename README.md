# Knova Infra

Infrastructure and database foundations for Knova Core.

## Scope
This repo contains:
- PostgreSQL schema + migrations
- Environment configuration
- Deployment setup (GCP)
- Operational notes for running Knova Core

Application logic lives in the `knova-core` repo.

## Database
- PostgreSQL
- Primary database: `knova_core`
- Primary schema (Phase 1): `knova`
- Core table (Phase 1): `knova.umc`

Indexes are added for:
- `created_at`
- `updated_at`
- JSONB payload search where appropriate (GIN)

## Status
Foundation setup. Expect additions during development, but keep changes deliberate and documented.
