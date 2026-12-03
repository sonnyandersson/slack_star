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

Läsvyn samlar kanaler, DM och grupp-DM i en lista sorterad efter senaste aktivitet. Den visar avsändarnamn, meddelandeformat, citat, emoji, reaktioner, bilagor, bildförhandsvisningar och utvecklingsbara trådar. Senaste trådsvaret påverkar ordningen när det upptäcks vid uppdatering eller inläsning av historik. Okänd lässtatus visas som okänd.

Vyn uppdateras automatiskt. Listan med kanaler och DM hämtas om var tredje minut, så nya kanaler visas utan manuell uppdatering. Den öppna konversationen hämtas var 30:e sekund med nya, ändrade och raderade meddelanden samt nya svar i öppna trådar. Uppdateringen pausar när fönstret är dolt och kommer ikapp när det visas igen. Knappen Refresh finns kvar för omedelbar uppdatering.

## Mål
En gemensam kronologisk lista över DM, grupp-DM och medlemskanaler. Lässtatus är en egenskap, inte ett villkor för synlighet. Läs och svara utan att växla till Slack; originalklienten fortsätter hantera notifieringar och avancerade funktioner.

## Läsordning
- [API-förstudie](API_RESEARCH.md)
- [Systemspecifikation](SYSTEMSPEC.md)
- [Byggplan och verifiering](BUILD_PLAN.md)

## Nästa steg
Det första utskicket i den egna DM-konversationen har fungerat. Den konfigurerade installationen kan nu skriva meddelanden och svara i trådar där Slack ger kontot skrivrätt. Skrivrutan har knappar och kortkommandon för grundläggande formatering. Menyn vid varje meddelande har emoji-reaktioner och trådsvar. Reaktioner kräver user scope `reactions:write` i Slack-appen och administratörsgodkännande. Därefter ger användaren medgivande via Enable reactions i menyn. Reaktionerna är ännu inte verifierade mot Slack. Andra installationer börjar i läsläge. Tvåanvändartest och paketering för kollegor återstår.

Appkoden finns i `C:\Projects\SlackClient` utanför Apache-dokumentroten. Anslutning görs individuellt via Slack. Windows skyddar inloggningen lokalt med DPAPI. Håll `slackclient.local.json` och lokala data utanför Git och delade installationer.
