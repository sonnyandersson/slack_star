# SlackClient
Alternativ lokal Slack-klient för Windows, initialt för kollegor i samma arbetsyta. Status 2026-12-01: förstudie och specifikation, ingen implementation eller installation.

## Mål
En gemensam kronologisk lista över DM, grupp-DM och medlemskanaler. Lässtatus är en egenskap, inte ett villkor för synlighet. Läs och svara utan att växla till Slack; originalklienten fortsätter hantera notifieringar och avancerade funktioner.

## Läsordning
- [API-förstudie](docs/API_RESEARCH.md)
- [Systemspecifikation](docs/SYSTEMSPEC.md)
- [Byggplan och verifiering](docs/BUILD_PLAN.md)

## Nästa steg
Registrera en intern testapp efter godkännande av arbetsytans administratör. Kör POC med två användare innan UI-utveckling. Ingen token i repo eller delad installationsfil. Föreslagen lokal utvecklingsplats: `C:\Projects\SlackClient` (utanför Apache dokumentrot). Node.js används fristående från XAMPP.
