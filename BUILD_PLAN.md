# Byggplan

<!-- spevi:meta
doc_id: 232
doc_status: draft
doc_type: plan
lifecycle_class: living
areas: [implementation_delivery, slack_api_sync]
relations:
  - references_by: D234
  - depends_on: D231
  - depends_on: D235
  - references_by: D236
  - depends_on_by: D238
  - depends_on_by: D239
  - depends_on_by: D240
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->
Uppdaterad 2026-12-03. Läsdelen körs redan med ett konto i AnimalOOO. Planens kryssrutor gäller de fulla acceptanskriterierna, inklusive tvåanvändarpiloten. Införandet av den lokala läsvyn godkändes separat och ersätter inte den grinden.

Kompositören för meddelanden och trådsvar är byggd med stöd för minnesbaserade utkast, felstatus och explicit Skicka. Lokala tester bekräftar att sändningar begränsas till testkonversationen och att okänd leverans aldrig skickas om automatiskt. Nästa kontroll är Slack-medgivande och ett synligt test i den godkända konversationen. Bred funktion och distribution kräver fortsatt tvåanvändarverifiering.

## P0 – Förberedelser
- [ ] Kontrollera Node.js LTS och välj versionslås; skapa repo utanför Apache dokumentrot.
- [ ] Få administratörsgodkännande för intern Slack-testapp och testanvändare A/B. Använd helst testarbetsyta eller särskilt testkanal/DM. Registrera app med PKCE och exakt localhost-redirect; börja med lässcope. Inga nycklar i repo.
- [ ] Bygg minimal lokal OAuth-callback och diagnostik. Verifiera auth.test för båda användare, tokenrefresh/återinloggning, skyddad lagring och revocation. Använd inte råtoken i logg.

## P1 – API-POC (innan UI)
- [ ] Enumerera medlemskanaler, DM, grupp-DM; verifiera stängda DM, privata kanaler, Slack Connect om relevant.
- [ ] Mät antal konversationer och anrop för senaste meddelande; verifiera pagination, sortering, timestamp och egna meddelanden.
- [ ] Dokumentera faktisk förekomst av last_read/unread_count för varje typ i list/info och efter läsning i original. Kontrollera cursor med båda klienter; utöka scope för mark först efter godkännande.
- [ ] Utöka chat:write och skicka explicit testmeddelande som A; bekräfta i original och B. Svara som B. Läs/svara i tråd; kontrollera trådens påverkan på aktivitet. Testa redigering/radering från original och cacheuppdatering.
- [ ] Testa återanslutning efter avbrott, paginering och 429 (simulerad, inte avsiktlig överbelastning). Testa två samtidiga klienter och beräkna budget för 5/10 klienter. Mät p50/p95 latens, antal anrop per metod, faktisk synktid och eventuella luckor. Föreslagen acceptans: aktiv konversation uppdaterad inom 30 s, övriga inom 3 min under pilot; justeras utifrån verkliga behov. Ingen garanti före mätning.
- [ ] Kontrollera att andra användares privata konversationer inte exponeras. Testa utloggning, återkallelse och åtkomstförlust. Lagra endast redigerad diagnostik utan privata texter.
- [ ] Beslutsgrind: godkänd OAuth, tvåvägskommunikation och acceptabel synk; dokumentera read-statusbegränsningar. Om ej godkänt, revidera spec före UI.

## P2 – UI MVP
- [ ] Skapa lokal server, SQLite-migrationer, Slack-adapter, kö/budgetstyrning, SSE, säkra API-routes.
- [ ] Bygg gemensam aktivitetslista, stabil sortering, läsindikatorer, aktuell synktid, filter.
- [ ] Bygg konversationspanel, textkomposition, trådar, ny DM, Slack-länk.
- [ ] Bygg navigation, scrollankare, utkast och uppföljning. Testa med fiktiva fixtures innan live.
- [ ] Lägg till start.cmd för utveckling, enkel stop-funktion, felhantering och README.

## P3 – Distribution
- [ ] Paketera runtime och app för Windows, per-user-installation, Edge App Mode och genväg. Välj installationsverktyg efter verifiering av miljön.
- [ ] Testa ren Windows-installation utan utvecklingsverktyg. Testa två oberoende användare, uppgradering, rollback, avinstallation. Signera release enligt organisationspolicy.
- [ ] Pilot med få kollegor, mät API-belastning utan innehållsloggning. Dokumentera support, begränsningar och återkallelse.
- [ ] Beslut om bredare distribution och eventuella kompletterande funktioner.

## Leveranser och grindar
Den lokala läspiloten visar formaterad historik, trådar, filkort och bildförhandsvisningar. Listan och den öppna konversationen uppdateras automatiskt. Den körs i ett eget appfönster i Edge med egen ikon i aktivitetsfältet och håller meddelanden i minnet. Den startas från genvägar som `Install-SlackClient.cmd` skapar för den inloggade användaren. Det är en del av P3:s första punkt: appläge, genväg och installation per användare. Punkten står kvar öppen, eftersom paketering med inkluderad runtime och val av installationsverktyg återstår. Formateringsknappar i skrivrutan och emoji-reaktioner i meddelandemenyn är byggda och testade mot simulerade Slack-svar. Reaktionerna kräver godkänt scope `reactions:write` och liveverifiering. Inställningar för trådvisning, trådposition och personfärger sparas i en lokal inställningsfil och är testade på samma sätt. Intervallen 30 s och 3 min motsvarar den föreslagna acceptansen i P1 men är inte mätta mot Slack, och kryssrutan där står kvar. Återstående leveranser omfattar verifierad tvåvägsskrivning, POC-rapport, lokal cache och Windows-paket.
