# API-förstudie

<!-- spevi:meta
doc_id: 231
doc_status: completed
doc_type: report
lifecycle_class: one-time
areas: [slack_api_sync]
relations:
  - references_by: D234
  - depends_on_by: D235
  - depends_on_by: D232
  - references_by: D236
  - depends_on_by: D238
  - depends_on_by: D239
  - references_by: D240
content_updated: 2026-12-01
meta_updated: 2026-12-01
-->
Förstudien gjordes 2026-12-01 och kompletterades 2026-12-02 med observationer från ett konto i AnimalOOO. Samtliga externa referenser nedan är officiella Slack-källor.

## Beslut och bevisläge
- PKCE är allmänt tillgängligt sedan 2026-03-30. Desktopredirect till localhost kan användas med PKCE och user scopes, inte bot scopes. Ingen client_secret i klienten. Enabling PKCE är i praktiken irreversibelt utan support. Refresh tokens för PKCE har 30 dagars giltighet; verifiera faktiskt tokenformat och livslängd för localhost. Vid rotation är access token normalt giltig 12 timmar. Implementera atomisk refresh, en refresh åt gången och återinloggning. [1–3]
- User tokens gör skrivoperationer i användarens identitet. [4]
- Socket Mode är appgemensamt; högst tio anslutningar och en händelse kan levereras till vilken som helst. Ingen broadcast-garanti. Avstå i MVP; distribuera aldrig app-level token till desktopklienter. [5]
- conversations.history och replies har fortsatt Tier 3 för interna kundbyggda appar. Kommersiell distribution utanför Marketplace har avsevärt striktare villkor. Rate limits gäller per metod/app/arbetsyta; budgetera konservativt. [6–8]
- conversations.mark sätter användarens läscursor; medlemskap krävs. Dokumentationen rekommenderar debounce. Conversation object kan innehålla last_read och unread_count, men fälten är inte garanterade i alla metoder/konversationstyper. [9–11]
- search.messages har user scope search:read, Tier 2, tidsordning och paginering. Metoden är legacy; sökfilter och gruppering av närliggande träffar kan påverka resultatet. Använd inte som komplett synkroniseringskälla. Utred endast som accelerator om det är nödvändigt. [12]

## API-kandidater och scope att verifiera
| Funktion | Metod | User scopes (kandidater) |
|---|---|---|
| Identitet | auth.test | giltig user token |
| Medlemskonversationer | users.conversations / conversations.list | channels:read groups:read im:read mpim:read |
| Historik | conversations.history | channels:history groups:history im:history mpim:history |
| Trådar | conversations.replies | motsvarande history scopes |
| Lässtatus | conversations.info | motsvarande read scopes |
| Markera läst | conversations.mark | channels:write groups:write im:write mpim:write |
| Skicka/svara | chat.postMessage | chat:write |
| Starta DM | conversations.open | im:write/mpim:write |
| Namn | users.info / users.list | users:read |
| Länk | chat.getPermalink | verifiera metodkrav |
| Sök (senare) | search.messages | search:read |

Den installerade läspiloten har de åtta läs- och historikscopen samt `users:read` och `files:read`. Ett riktigt JPEG från meddelandehistoriken har hämtats via SlackClients sessionsskyddade förhandsvisning. `conversations.replies` har hämtat riktiga trådsvar med de befintliga historikscopen. Piloten visade okänd lässtatus där Slack saknade fält. Tvåanvändarevidens, läscursor och skrivning återstår att verifiera live.

Den planerade skrivpiloten behöver bara `chat:write` utöver de befintliga läsbehörigheterna. Slack ger rätt att skriva som kontot. SlackClient begränsar destinationen lokalt till en godkänd testkonversation. Scope för läscursor kräver ett eget beslut och test. [Slack chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/) · [Slack filobjekt](https://docs.slack.dev/reference/objects/file-object/)

## Synkstrategi att testa
1. Enumerera medlemskonversationer, inklusive DM/MPIM, med cursorpagination. Uteslut arkiverade och icke-medlemskanaler. Kontrollera stängda DM och Slack Connect.
2. Läspiloten hämtar en sida om upp till 20 föräldrameddelanden per konversation för aktivitetslistan. Den räknar `latest_reply` när Slack returnerar fältet. Trådar bakom den första sidan ger aktivitet när äldre historik läses in. Kontrollera om ytterligare API-stöd behövs för att upptäcka alla äldre trådar. Visa partiell laddning medan kontrollerna pågår.
3. Pollingprioritet: öppnad konversation högst; senaste aktiva därefter; övriga round-robin. Fördröj och sprid klienternas anrop med jitter. Hämta inkrementellt via oldest; paginera tills fullständigt. Periodisk omhämtning av begränsat fönster för ändringar/raderingar. Trådar hämtas vid öppning; verifiera om nya trådsvar kan upptäckas i föräldrameddelandets metadata. Utan tillförlitligt stöd visas begränsningen.
4. Budgetexempel: 5 klienter × 20 konversationer / 50 anrop per minut = minst 2 minuter för en full genomgång, utan övrig last. Individuell konfiguration räcker inte för att garantera global gräns. Börja med 2–5 historikanrop/minut/klient, reservera kapacitet för användarstyrda anrop; anpassa efter uppmätt antal klienter och kanaler. Respektera 429 och Retry-After. Ingen utlovad sekundrealtid.
5. Visa senaste synktid och okänd/stale status. Sökning kan testas för snabb upptäckt men får inte ge falsk kompletthet. Vid oacceptabel fördröjning: utred central händelseförmedlare med säker användarfiltrering som separat beslut, inte automatisk scopeökning.

## Källor
1. https://docs.slack.dev/changelog/2026/03/30/pkce/
2. https://docs.slack.dev/authentication/using-pkce/
3. https://docs.slack.dev/authentication/using-token-rotation/
4. https://docs.slack.dev/authentication/tokens/
5. https://docs.slack.dev/apis/events-api/using-socket-mode/
6. https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps/
7. https://docs.slack.dev/apis/web-api/rate-limits/
8. https://docs.slack.dev/reference/methods/conversations.history/
9. https://docs.slack.dev/reference/methods/conversations.mark/
10. https://docs.slack.dev/reference/methods/conversations.info/
11. https://docs.slack.dev/reference/objects/conversation-object/
12. https://docs.slack.dev/reference/methods/search.messages/
