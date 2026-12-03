# Main CRM v0.16.16 STAGING

Baseline: uploaded Hostinger Coolify Main CRM v0.16.12. Target: existing shared backend v0.16.16.

- Align runtime version, HTML asset cache keys and version indicator.
- Display actual backend messaging mode and mode-aware communication guidance. Backend remains authoritative for recipient, consent and service-window checks.
- Display mobile source from existing MOBILE_APP audit field and format message history timestamps in IST in Communications and Client Profile.
- Retain server-provided chronological thread ordering and ID cursor pagination (v0.16.16 backend handles timestamp ordering).
- Preserve all existing modules, role checks, Dockerfile, nginx configuration and runtime origins. No new backend endpoint or database migration.
- Automatic read detection on mobile remains unsupported; source label indicates mobile-sent messages only.

Deployment: existing Main CRM repository, main branch, Dockerfile, port 80. Preserve previous commit for rollback. No other service redeployment required.

Live regression testing required: named admin and employee login, client master, jobs, cycles, documents, billing, attendance, notification inbox, cross-CRM link, chronological communication history, older-message pagination, mobile source and mode display.
