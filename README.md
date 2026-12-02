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
SlackClient är en lokal Slack-klient för Windows. Den körs i webbläsaren och har verifierats med ett konto i AnimalOOO. Starta den på den konfigurerade datorn genom att dubbelklicka på `C:\Projects\SlackClient\Start-SlackClient.cmd` eller köra samma fil från kommandoraden.

Läsvyn samlar kanaler, DM och grupp-DM i en lista sorterad efter senaste aktivitet. Den visar avsändarnamn, meddelandeformat, emoji, bilagor, bildförhandsvisningar och utvecklingsbara trådar. Senaste trådsvaret påverkar ordningen när det upptäcks vid uppdatering eller inläsning av historik. Okänd lässtatus visas som okänd.

## Mål
En gemensam kronologisk lista över DM, grupp-DM och medlemskanaler. Lässtatus är en egenskap, inte ett villkor för synlighet. Läs och svara utan att växla till Slack; originalklienten fortsätter hantera notifieringar och avancerade funktioner.

## Läsordning
- [API-förstudie](API_RESEARCH.md)
- [Systemspecifikation](SYSTEMSPEC.md)
- [Byggplan och verifiering](BUILD_PLAN.md)

## Nästa steg
Kompositören för meddelanden och trådsvar är byggd och testad med fiktiva svar. Nästa del är att verifiera ett riktigt utskick i en uttryckligen godkänd testkonversation. Det kräver Slack-behörigheten `chat:write` och nytt medgivande. Tvåanvändartest och paketering för kollegor återstår.

Appkoden finns i `C:\Projects\SlackClient` utanför Apache-dokumentroten. Anslutning görs individuellt via Slack. Windows skyddar inloggningen lokalt med DPAPI. Håll `slackclient.local.json` och lokala data utanför Git och delade installationer.
