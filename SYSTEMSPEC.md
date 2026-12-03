# Systemspecifikation – SlackClient

<!-- spevi:meta
doc_id: 235
doc_status: draft
doc_type: spec
lifecycle_class: living
areas: [client_requirements, slack_api_sync]
relations:
  - references_by: D234
  - depends_on: D231
  - depends_on_by: D232
  - references_by: D236
  - depends_on_by: D238
  - depends_on_by: D239
  - depends_on_by: D243
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->
Version 0.2 | 2026-12-03 | Produktkrav och nuläge

Läspiloten körs lokalt på Windows med ett verifierat Slack-konto. Gemensam aktivitetslista, paginerad historik, expanderbara trådar, namn, meddelandeformat och bilagor med bildförhandsvisning finns. Listan och den öppna konversationen uppdateras automatiskt. Skrivrutan har formateringsknappar, och menyn vid varje meddelande har emoji-reaktioner. Reaktionerna väntar på scope och liveverifiering. Inställningar för trådvisning, trådposition och personfärger sparas lokalt. Skrivning och full acceptans med två användare kräver separat liveverifiering.

## 1. Produktmål och avgränsning
Personlig arbetsvy för kommunikation med Slack som master. Distribuerbar till kollegor i samma organisation. Original-Slack fortsätter parallellt. Ingen integration med Notifier, egna systemnotifieringar, Huddles, administration, molnserver eller central meddelandedatabas i MVP. Initialt Windows, en användare och en arbetsyta per installation; inga hårdkodade användare.

## 2. UI och funktionella krav
- F01 Primärvy: en lista med DM, MPIM och medlemskanaler, sorterad fallande på senaste meddelande eller trådsvar (inkommande eller utgående). Namn, typikon, avsändare, preview, tid och olästindikator. Inga separata primärlistor. Läsning förändrar inte positionen; nytt meddelande gör det. Lika tid sorteras stabilt på ID. Metadataändringar flyttar inte raden. Piloten söker trådaktivitet i den hämtade historiken; äldre föräldrameddelanden ingår när äldre sidor läses in.
- F02 Filter: alla (default), olästa, uppföljning, favoriter. Filter får inte ändra underliggande sortering. Okänd lässtatus skiljs från läst.
- F03 Läsning: visa konversationen med äldsta meddelandet överst och det senaste längst ned. Öppna vyn vid det senaste meddelandet och läs in äldre historik ovanför de redan visade meddelandena. Visa avsändare, tid och enkla Slack-format. Markera gräns för oläst när den är känd. Länkar öppnas säkert. Visa övrigt innehåll med länk till Slack.
- F04 Skrivning: skicka text som autentiserad användare; Enter/Ctrl+Enter fastställs i UI-test, alltid tydlig Skicka-knapp. Bevara utkast vid fel/navigering. Skicka inte om automatiskt vid okänt resultat; kontrollera serverhistorik först. Visa väntar/skickat/fel. Piloten har knappar och kortkommandon för fetstil, kursiv, genomstruken text, länk, numrerad lista, punktlista, citat, kod och kodblock. De skriver Slack-mrkdwn i texten och kan ångras med Ctrl+Z. Understrykning saknas, eftersom mrkdwn-text inte har någon markering för det.
- F05 Trådar: läs och svara via `thread_ts`. Piloten öppnar tråden under föräldrameddelandet och visar senaste svarstid. Ett nytt trådsvar påverkar konversationens plats i sidolistan. Som standard ligger föräldrameddelandet kvar på sin kronologiska plats i chatten. En öppen tråd hämtar nya svar när den automatiska uppdateringen ser att antalet svar eller senaste svarstid har ändrats. Trådar utan svar öppnas från meddelandemenyn. Inställningen Threads styr hur trådar med svar visas:
  - Hopfällda (standard): användaren öppnar tråden själv.
  - Utfällda: alla svar visas.
  - Utfällda med de två senaste svaren: en knapp visar de tidigare svaren. Läget hämtar upp till tio sidor svar för att hitta de senaste.

  I de utfällda lägena hämtas svaren först när tråden närmar sig synfältet, och svarsrutan ligger bakom knappen Reply om inget utkast finns. En tråd som användaren själv stänger öppnas inte igen av den automatiska uppdateringen. Ett ändrat läge gäller direkt i den öppna konversationen.

  Inställningen Thread position styr var en tråd med svar ligger i chatten:
  - Vid första meddelandet (standard): föräldrameddelandet ligger på sin egen tid.
  - Vid senaste svaret: tråden placeras efter tiden för sitt senaste svar, så att det nyaste meddelandet hamnar sist. Tråden visas utfälld med alla svar, oavsett inställningen Threads, och hämtar upp till tio sidor svar.

  När en tråd flyttas behålls läspositionen: står användaren längst ned följer vyn med, annars står de synliga meddelandena still. Ett svar som användaren skickar i en tråd hålls kvar i synfältet när tråden flyttas sist. I en kort konversation kan vyn ändå förskjutas något, eftersom det saknas innehåll att rulla.
- F06 Navigation: bakåt/framåt, separat senast öppnade, scrollposition och utkast per konversation. Markera uppföljning utan att påverka oläststatus. Lokala favoriter.
- F07 Lässtatus: synka Slack-cursor när verifierat. Markera bara meddelanden faktiskt visade i aktiv vy; debounce cirka 5 s; skriv aldrig äldre cursor av misstag. Vid okänd status visa okänd, inte noll. Lokal uppföljning är inte samma sak som markera oläst.
- F08 Ny DM: välj användare, öppna/starta via Slack.
- F09 Öppna aktuell konversation eller meddelande i Slack original via verifierad URL/permalink.
- F10 Anslutning: anslut, visa identitet/arbetsyta, senaste lyckade synk och fel; manuell uppdatering; koppla från och rensa lokal cache. Vid offline får användaren läsa cache med tydlig märkning; inga automatiska offlineutskick. Piloten uppdaterar automatiskt enligt avsnitt 3 och visar tiden för senaste lyckade listuppdatering.
- F11 Bilagor: piloten visar uppladdade bildförhandsvisningar samt filkort med länk till originalet. Uppladdning, redigering och sökning hör till senare leveranser.
- F12 Reaktioner: visa reaktioner med antal och markera användarens egna. Användaren lägger till eller tar bort en egen reaktion via meddelandemenyn eller genom att klicka på en befintlig reaktion. Menyn har snabbval och emojisökning. Ändringen visas direkt och återställs med felmeddelande om Slack nekar. Reaktioner kräver user scope `reactions:write` med administratörsgodkännande och följer samma konversationsgodkännande som skrivning. Utan scope visar menyn Enable reactions.
- F13 Personfärger: varje person har en färg som används på initialer, avsändarnamn och DM-rad i hela appen. Inställningen Person colors väljer källan:
  - Slack (standard): Slacks medlemsfärg när personen har en, annars appens palett.
  - App: appens palett för alla.

  Appens palett har tolv färger. Färgen räknas fram från användar-ID och är därför densamma vid varje start. Användaren väljer en egen färg genom att klicka på personens initialer. En egen färg går före källan och kan återställas per person eller för alla. Färgen blandas så att text och initialer går att läsa. Slack-färgen kommer från samma `users.info`-anrop som namnen och kräver inget nytt scope.

## 3. Arkitektur
Piloten använder Node.js 26.14.0, inbyggd HTTP-server bunden till loopback, vanilla HTML/CSS/JS och Slack Web API SDK. Historik och lokala tillstånd läses in på begäran och hålls i minnet. Undantaget är användarens inställningar: trådläge, färgkälla och egna personfärger. De sparas i `%LOCALAPPDATA%\SlackClient\pilot\settings.json`, eftersom webbläsarens lagring inte följer med när porten byts vid varje start. Filen skrivs hel via en temporär fil. Om filen saknas eller är skadad används standardvärden. Ändringar går via ett lokalt API som kräver session och samma ursprung och som bara tar emot kända värden. Appen finns i `C:\Projects\SlackClient` utanför Apache-dokumentroten.

Appen öppnas i ett eget appfönster i Edge, eller Chrome om Edge saknas, utan flikar och adressfält. Fönstret använder en egen webbläsarprofil i `%LOCALAPPDATA%\SlackClient\app\Window` och är skilt från användarens vanliga webbläsare. Utan Edge och Chrome öppnas standardwebbläsaren. `Install-SlackClient.cmd` installerar för den inloggade Windows-användaren. Det bygger `SlackClient.exe` i `%LOCALAPPDATA%\SlackClient\launcher` med .NET Framework-kompilatorn som följer med Windows och skapar genvägar i Start-menyn och på skrivbordet. Startprogrammet kör Node utan konsolfönster och visar en felruta om starten misslyckas. Genvägarna får samma AppUserModelID som webbläsaren ger appfönstret (`MSEdge.127.0.0.1_/open.Window.Default` för Edge). Därför visar aktivitetsfältet det öppna fönstret som SlackClient med appens ikon, och det kan fästas där. ID:t bygger på Chromiums interna regel och verifierades med Edge 158. Om regeln ändras visas fönstret i stället som Microsoft Edge, men appen fungerar som förut. Ikonen ritas i koden utifrån sidans logotyp, så repot innehåller inga genererade binärfiler.

Varje Windows-användare kör en instans. En andra start tar fram det öppna fönstret. Finns servern kvar utan fönster ersätts den. Webbläsaren kan starta om sin egen process, så det är sidan som meddelar att fönstret stängs. Servern stängs 15 s efter meddelandet, så att en omladdning hinner återansluta. Länkar i meddelanden och Open in Slack öppnas i användarens standardwebbläsare där Slack är inloggat. Det sker via ett lokalt API som kräver session och samma ursprung och bara tar emot http- och https-adresser utan inloggningsuppgifter. Ikonfilerna saknar data och kan hämtas utan session. `Start-SlackClient.cmd` finns kvar för utveckling och visar konsolen.

Webbsidan styr den automatiska uppdateringen genom att fråga den lokala servern:
- Listan med konversationer hämtas om tre minuter efter att föregående aktivitetskontroll blev klar. Varje kontroll gör ett historikanrop per konversation, med minst 1,5 s mellan anropen. Nya konversationer kontrolleras först och därefter de senast aktiva.
- Den öppna konversationen hämtas var 30:e sekund. Nya och ändrade meddelanden förs in och raderade tas bort. Läspositionen behålls, och vyn följer med om användaren står längst ned. Om fler än en sida nya meddelanden har tillkommit läses konversationen in på nytt.
- Uppdateringen pausar när fönstret är dolt och körs direkt när det visas igen.
- Vid tillfälliga fel, som nätverksfel, 429 eller ett upptaget inloggningslås, behålls senaste lyckade lista och sidan försöker igen efter en minut. Slack kontrollerar fortfarande åtkomsten vid varje läsning. Vid andra fel, till exempel utgången session eller återkallad behörighet, töms listan och medlemskapet som tidigare.
- Bildförhandsvisningar behåller samma lokala adress mellan uppdateringar.

SQLite-cache, eventuell lokal push från servern till UI och ett Windows-paket med inkluderad runtime är planerade. Val av ytterligare serverramverk görs om kommande behov motiverar det.

## 4. Datamodell
Nyckla på workspace_id + user_id och Slack-ID. Conversation: id, type, title, is_member, last_activity_ts, preview, last_read_ts nullable, unread_count nullable, last_synced_at, sync_state. Message: conversation_id, ts (sträng, bevara precision), thread_ts, author_id, text, edited_ts, cached_at. LocalState: conversation_id, follow_up, favorite, last_opened_at, draft, scroll_anchor. UserCache: id, display_name, avatar, color. Settings: thread_mode, color_source, person_colors per user_id. SyncState: cursor, last_success, next_due, backoff. Token lagras aldrig i SQLite.
SQLite är cache, inte arkiv. Första förslag: högst 100 senaste meddelanden per konversation och 7 dagars retention för meddelandecache, äldre historik on demand; verifiera organisatoriska krav. Bevara inte raderade meddelanden avsiktligt; periodisk kontroll av medlemskap och cache, rensa vid åtkomstförlust. Förlust kan upptäckas först nästa synk, vilket ska dokumenteras. Separera lokala utkast från cache.

## 5. Säkerhet och distribution
PKCE S256 med kryptografiskt slumpmässig verifier och state, engångsanvändning, kortlivad lokal callback, exakt registrerad redirect. Tokens endast backend; Windows DPAPI/Credential Manager, atomisk rotation. Ingen client_secret/app-level token i klienten. Logga aldrig token, privata meddelanden eller OAuth-koder. Backend bind loopback, validera Host/Origin, CSRF-skydda mutationer, lokal sessionshemlighet; inga öppna CORS-regler. Rendera meddelanden som data, sanitera markup, använd CSP och säkra URL-scheman. Begränsa SQLite med användarens filrättigheter; behandla den som känsliga företagsdata. Följ organisationens policy, retention och återkallelse. Distribuera endast efter godkännande.
Installation per användare med inkluderad runtime; data i %LOCALAPPDATA%\SlackClient, inte installationskatalogen. Gemensam registrerad Slack App, individuellt OAuth-medgivande. Versionerad installerare och signerad release/manifest innan bred distribution. Inga automatiska osignerade uppdateringar. Avinstallation erbjuder rensning av lokala data. Ingen central telemetri.

## 6. Acceptans
A: läst DM ligger kvar på samma position; ny kanalaktivitet hamnar i samma lista. B: växling till annan konversation och tillbaka bevarar scroll/utkast. C: meddelande skickat från A visas med A:s identitet i Slack och B:s klient, svar åt andra hållet. D: lässtatus jämförs åt båda håll; okända fält får aldrig visas som läst. E: två användare får inga data/tokens från varandra; rättigheter återkallas enligt test. F: synktid och 429 visas begripligt; inga dubbla utskick. G: kollega kan installera utan Node.js och ansluta utan manuella nycklar. H: Slack original fungerar parallellt och hanterar notifieringar.

## 7. Öppna beslut
Medlemslista, direktmeddelanden, historik, uppladdade bilder och trådsvar har verifierats med ett konto. Vid en mätning tog listan och namnuppslagningen 3,4 sekunder och de första sex aktivitetskontrollerna ytterligare 11,3 sekunder. Det var en stickprovsmätning under starten, utan tvåanvändarlast.

Den automatiska uppdateringen är testad mot simulerade Slack-svar men inte mätt mot Slack. Eftersom varje listuppdatering gör ett historikanrop per konversation måste anropsbudgeten räknas om för flera klienter innan kollegor börjar använda appen.

Trådlägen, trådposition och personfärger är testade med enhetstester och i webbläsaren mot simulerade Slack-svar. Det är inte kontrollerat hur många medlemmar som har en färg i `users.info` eller hur många anrop de utfällda lägena gör i kanaler med många trådar.

Öppna frågor gäller tvåvägsskrivning, reaktioner mot Slack, läscursor per typ, fullständig upptäckt av aktivitet i äldre trådar, åtkomstförlust, kapacitet för flera klienter, retention och paketering/signering.
