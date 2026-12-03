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
  - references_by: D243
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->
SlackClient är en lokal Slack-klient för Windows och har verifierats med ett konto i AnimalOOO. Den öppnas i ett eget appfönster utan webbläsarens flikar och adressfält, med egen ikon i aktivitetsfältet. Installera den en gång på den konfigurerade datorn med `C:\Projects\SlackClient\Install-SlackClient.cmd`. Starta den sedan från SlackClient i Start-menyn eller på skrivbordet. Fäst den genom att högerklicka på SlackClient i aktivitetsfältet och välja Fäst i aktivitetsfältet. Appen stängs när fönstret stängs. Kör installationen igen efter byte av Node-version eller webbläsare. `Install-SlackClient.cmd --uninstall` tar bort genvägar och startprogram men behåller inställningar och inloggning. `Start-SlackClient.cmd` startar samma app med synlig konsol för felsökning.

Läsvyn samlar kanaler, DM och grupp-DM i en lista sorterad efter senaste aktivitet. Den visar avsändarnamn, meddelandeformat, citat, emoji, reaktioner, bilagor, bildförhandsvisningar och utvecklingsbara trådar. Senaste trådsvaret påverkar ordningen när det upptäcks vid uppdatering eller inläsning av historik. Okänd lässtatus visas som okänd.

Vyn uppdateras automatiskt. Listan med kanaler och DM hämtas om var tredje minut, så nya kanaler visas utan manuell uppdatering. Den öppna konversationen hämtas var 30:e sekund med nya, ändrade och raderade meddelanden samt nya svar i öppna trådar. Uppdateringen pausar när fönstret är dolt och kommer ikapp när det visas igen. Knappen Refresh finns kvar för omedelbar uppdatering.

Under Settings väljer användaren hur trådar visas: hopfällda, utfällda eller utfällda med de två senaste svaren. Där väljs också om en tråd ska ligga vid sitt första meddelande eller flyttas till sitt senaste svar. I det senare fallet visas hela tråden och det nyaste meddelandet hamnar sist. Dessutom väljs källan för personfärger. Varje person har samma färg på initialer, avsändarnamn och DM-rad i hela appen. Färgen kommer från Slack när personen har en, annars från appens palett. Användaren kan välja en egen färg genom att klicka på personens initialer. Inställningarna sparas lokalt i `%LOCALAPPDATA%\SlackClient\pilot\settings.json`.

## Mål
En gemensam kronologisk lista över DM, grupp-DM och medlemskanaler. Lässtatus är en egenskap, inte ett villkor för synlighet. Läs och svara utan att växla till Slack; originalklienten fortsätter hantera notifieringar och avancerade funktioner.

## Läsordning
- [API-förstudie](API_RESEARCH.md)
- [Systemspecifikation](SYSTEMSPEC.md)
- [Byggplan och verifiering](BUILD_PLAN.md)

## Nästa steg
Det första utskicket i den egna DM-konversationen har fungerat. Den konfigurerade installationen kan nu skriva meddelanden och svara i trådar där Slack ger kontot skrivrätt. Skrivrutan har knappar och kortkommandon för grundläggande formatering. Menyn vid varje meddelande har emoji-reaktioner och trådsvar. Reaktioner kräver user scope `reactions:write` i Slack-appen och administratörsgodkännande. Därefter ger användaren medgivande via Enable reactions i menyn. Reaktionerna är ännu inte verifierade mot Slack. Andra installationer börjar i läsläge. Tvåanvändartest och paketering för kollegor återstår.

Appkoden finns i `C:\Projects\SlackClient` utanför Apache-dokumentroten. Anslutning görs individuellt via Slack. Windows skyddar inloggningen lokalt med DPAPI. Håll `slackclient.local.json` och lokala data utanför Git och delade installationer.
