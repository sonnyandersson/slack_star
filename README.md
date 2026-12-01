# SlackClient

<!-- spevi:meta
doc_id: 234
doc_status: active
doc_type: guide
lifecycle_class: living
areas: [client_requirements]
relations:
  - references: D231
  - references: D235
  - references: D232
  - references_by: D236
  - references_by: D238
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->
Alternativ lokal Slack-klient för Windows, initialt för kollegor i samma arbetsyta. Status 2026-12-01: förstudie och specifikation, ingen implementation eller installation.

## Mål
En gemensam kronologisk lista över DM, grupp-DM och medlemskanaler. Lässtatus är en egenskap, inte ett villkor för synlighet. Läs och svara utan att växla till Slack; originalklienten fortsätter hantera notifieringar och avancerade funktioner.

## Läsordning
- [API-förstudie](API_RESEARCH.md)
- [Systemspecifikation](SYSTEMSPEC.md)
- [Byggplan och verifiering](BUILD_PLAN.md)

## Nästa steg
Registrera en intern testapp efter godkännande av arbetsytans administratör. Kör POC med två användare innan UI-utveckling. Ingen token i repo eller delad installationsfil. Föreslagen lokal utvecklingsplats: `C:\Projects\SlackClient` (utanför Apache dokumentrot). Node.js används fristående från XAMPP.
