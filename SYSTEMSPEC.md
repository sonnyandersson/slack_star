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
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->
Version 0.1 | 2026-12-01 | Beslutsunderlag före implementation

## 1. Produktmål och avgränsning
Personlig arbetsvy för kommunikation med Slack som master. Distribuerbar till kollegor i samma organisation. Original-Slack fortsätter parallellt. Ingen integration med Notifier, egna systemnotifieringar, Huddles, administration, molnserver eller central meddelandedatabas i MVP. Initialt Windows, en användare och en arbetsyta per installation; inga hårdkodade användare.

## 2. UI och funktionella krav
- F01 Primärvy: en lista med DM, MPIM och medlemskanaler, sorterad fallande på senaste meddelande (inkommande eller utgående). Namn, typikon, avsändare, preview, tid och olästindikator. Inga separata primärlistor. Läsning förändrar inte positionen; nytt meddelande gör det. Lika tid sorteras stabilt på ID. Metadataändringar flyttar inte raden. Trådaktivitet räknas när den kan identifieras säkert.
- F02 Filter: alla (default), olästa, uppföljning, favoriter. Filter får inte ändra underliggande sortering. Okänd lässtatus skiljs från läst.
- F03 Läsning: visa historik i högerpanel, äldre historik på begäran; visa avsändare, tid och enkla Slack-format. Markera gräns för oläst när den är känd. Länkar öppnas säkert. Visa unsupported innehåll med länk till Slack.
- F04 Skrivning: skicka text som autentiserad användare; Enter/Ctrl+Enter fastställs i UI-test, alltid tydlig Skicka-knapp. Bevara utkast vid fel/navigering. Skicka inte om automatiskt vid okänt resultat; kontrollera serverhistorik först. Visa väntar/skickat/fel.
- F05 Trådar: läs och svara via thread_ts. Öppna i sidopanel eller separat vy; håll huvudlistans kontext.
- F06 Navigation: bakåt/framåt, separat senast öppnade, scrollposition och utkast per konversation. Markera uppföljning utan att påverka oläststatus. Lokala favoriter.
- F07 Lässtatus: synka Slack-cursor när verifierat. Markera bara meddelanden faktiskt visade i aktiv vy; debounce cirka 5 s; skriv aldrig äldre cursor av misstag. Vid okänd status visa okänd, inte noll. Lokal uppföljning är inte samma sak som markera oläst.
- F08 Ny DM: välj användare, öppna/starta via Slack.
- F09 Öppna aktuell konversation eller meddelande i Slack original via verifierad URL/permalink.
- F10 Anslutning: anslut, visa identitet/arbetsyta, senaste lyckade synk och fel; manuell uppdatering; koppla från och rensa lokal cache. Vid offline får användaren läsa cache med tydlig märkning; inga automatiska offlineutskick.
- F11 Senare: reaktioner, redigering, bilagor, sökning. Ingen full Slack-paritet.

## 3. Arkitektur
Node.js LTS (version låses vid byggstart), Express, vanilla HTML/CSS/JS, officiell Slack Web API SDK, SQLite. Loopback-only lokal HTTP-server och Edge App Mode initialt. SSE för backendens lokala UI-uppdateringar (inte Slack realtid). Polling enligt API_RESEARCH. Separat adapter för framtida synkmetod. Ingen Docker, Electron eller XAMPP-runtime i MVP. Föreslagen projektplats C:\Projects\SlackClient. Distribution med runtime inkluderad; installerar-/paketeringsverktyg väljs efter POC. Undvik att lägga kod, tokens eller data under Apache dokumentrot.

## 4. Datamodell
Nyckla på workspace_id + user_id och Slack-ID. Conversation: id, type, title, is_member, last_activity_ts, preview, last_read_ts nullable, unread_count nullable, last_synced_at, sync_state. Message: conversation_id, ts (sträng, bevara precision), thread_ts, author_id, text, edited_ts, cached_at. LocalState: conversation_id, follow_up, favorite, last_opened_at, draft, scroll_anchor. UserCache: id, display_name, avatar. SyncState: cursor, last_success, next_due, backoff. Token lagras aldrig i SQLite.
SQLite är cache, inte arkiv. Första förslag: högst 100 senaste meddelanden per konversation och 7 dagars retention för meddelandecache, äldre historik on demand; verifiera organisatoriska krav. Bevara inte raderade meddelanden avsiktligt; periodisk kontroll av medlemskap och cache, rensa vid åtkomstförlust. Förlust kan upptäckas först nästa synk, vilket ska dokumenteras. Separera lokala utkast från cache.

## 5. Säkerhet och distribution
PKCE S256 med kryptografiskt slumpmässig verifier och state, engångsanvändning, kortlivad lokal callback, exakt registrerad redirect. Tokens endast backend; Windows DPAPI/Credential Manager, atomisk rotation. Ingen client_secret/app-level token i klienten. Logga aldrig token, privata meddelanden eller OAuth-koder. Backend bind loopback, validera Host/Origin, CSRF-skydda mutationer, lokal sessionshemlighet; inga öppna CORS-regler. Rendera meddelanden som data, sanitera markup, använd CSP och säkra URL-scheman. Begränsa SQLite med användarens filrättigheter; behandla den som känsliga företagsdata. Följ organisationens policy, retention och återkallelse. Distribuera endast efter godkännande.
Installation per användare med inkluderad runtime; data i %LOCALAPPDATA%\SlackClient, inte installationskatalogen. Gemensam registrerad Slack App, individuellt OAuth-medgivande. Versionerad installerare och signerad release/manifest innan bred distribution. Inga automatiska osignerade uppdateringar. Avinstallation erbjuder rensning av lokala data. Ingen central telemetri.

## 6. Acceptans
A: läst DM ligger kvar på samma position; ny kanalaktivitet hamnar i samma lista. B: växling till annan konversation och tillbaka bevarar scroll/utkast. C: meddelande skickat från A visas med A:s identitet i Slack och B:s klient, svar åt andra hållet. D: lässtatus jämförs åt båda håll; okända fält får aldrig visas som läst. E: två användare får inga data/tokens från varandra; rättigheter återkallas enligt test. F: synktid och 429 visas begripligt; inga dubbla utskick. G: kollega kan installera utan Node.js och ansluta utan manuella nycklar. H: Slack original fungerar parallellt och hanterar notifieringar.

## 7. Öppna beslut
Praktiskt API-stöd för read cursor per typ, trådaktivitet, medlemslistning och stängda DM; pollinglatens vid verklig arbetsyta; godkännande av scopes; paketering/signering; retention. Inget live-test utfört. Om lässtatus inte stöds fullt ut ska UI uttrycka detta och inte låtsas vara exakt. Om polling inte räcker ska arkitektur omprövas innan större UI-investering.
