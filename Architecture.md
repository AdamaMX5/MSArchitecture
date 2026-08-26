# Microservice Architecture

## Apps

| RepoName | URL | Port | Description |
|----------|-----|------|-------------|
| **FreeSchool** | `https://freischule.info` (+ `dev.freischule.info`) | 3011 | Learning platform — Lehrvideos in Lernbüros aufgeteilt |
| **VirtualOffice** | `https://office.freischule.info` (+ `office2.freischule.info`) | 3003 (+ 3002) | Virtual collaboration space |
| **AdminClient** | `https://admin.freischule.info` | 3000 | Graphical UI for admin endpoints |
| **MessangerClient** | `https://chat.freischule.info` | statisch | Reduced Messenger for VirtualOffice |
| **WavyMania** | `https://wavy.freischule.info` | statisch | Social platform to connect people in real life |

---

## Microservices

| RepoName | URL | Port | Description |
|----------|-----|------|-------------|
| **AuthService** | `https://auth.freischule.info` | 8001 | JWT-Auth, Login, Rollen, Permissions |
| **ProfilService** | `https://profile.freischule.info` | 4000 | Nutzerprofile (GraphQL + REST), mehrere Profile pro User |
| **EmailService** | `https://email.freischule.info` | 3005 | E-Mail-Versand (Queue), IMAP-Empfang, Admin-Verwaltung |
| **ExceptionService** | `https://exception.freischule.info` | 3010 | Exception-Sammlung, Deduplication, Admin-Benachrichtigung |
| **ObjectService** | `https://object.freischule.info` | 3009 | Generischer JSON-Objektspeicher (REST + GraphQL) |
| **MessageService** | `https://message.freischule.info` | 3006 | Direkte Nachrichten (DMs) und Channel-Nachrichten zwischen Nutzern |
| **MediaService** | `https://media.freischule.info` | 3014 | Upload und Auslieferung von Bildern/Videos |
| **GitService** | `https://git.freischule.info` | 3007 | Abstraktion für GitHub/Gitea (Issues, Comments, CLI, Webhooks) |
| **ForumService** | `https://forum.freischule.info` | 3017 | Diskussionsforum: Pro/Contra/Differenzierung-Argumentbaum + klassische Kommentare |
| **RecordingService** | `https://recording.freischule.info` | 3015 | Serverseitige LiveKit-Aufzeichnungen |
| **WaveService** | `https://wave.freischule.info` | 5001 | Kampagnen-Lifecycle ("Waves") für WavyMania |
| **GeoService** | `https://geo.freischule.info` | 5002 | Live-Heatmap aus anonymen Standort-Pings (H3-Hexagone) für WavyMania |
| **TokenService** | `https://token.freischule.info` | 5003 | Rahmen-Spec für den künftigen $WAVY-Token (Solana) — ⛔ noch nicht implementiert |
| **ActivationService** | `https://activation.freischule.info` | 5004 | Verifiziert physische Anwesenheit (TOTP-Check-ins) für WavyMania |
| **PaymentService** | `https://payment.freischule.info` | 5005 | Gemeinsame Zahlungsschicht (Stripe Connect) für TicketService/MarketService |
| **MarketService** | `https://market.freischule.info` | 5006 | D2C-Marktplatz für WavyMania: Produktkatalog, Wave-gekoppelte Drops |
| **TicketService** | `https://ticket.freischule.info` | 5007 | WavyTickets: Events, Ticketverkauf, QR-Check-in, Zweitmarkt |

> **PresenceService entfernt:** Kein eigenständiger Service mehr. VirtualOffice bringt seinen eigenen Presence-WebSocket direkt mit (`/ws`, siehe [VirtualOfficeServer.md](../VirtualOffice/VirtualOfficeServer.md)); GeoService deckt das Map-Broadcasting eigenständig über Redis Pub/Sub ab (siehe [GeoService.md](../GeoService/GeoService.md)).

---

## Externe Services

| RepoName | URL | Port | Description |
|----------|-----|------|-------------|
| **MongoDB** | — | 27017 | Primärer Datastore der meisten Services |
| **Redis** | — | 6379 | Shared Cache/Pub-Sub — genutzt von VirtualOffice (Presence), LiveKit, GeoService |
| **Gitea** | `https://gitea.freischule.info` | 3008 | Self-hosted Git-Provider (Backend für GitService) |
| **LiveKit** | `https://live.freischule.info` | 7880 | Open-Source Echtzeit-Kommunikation (Audio/Video/Screen) |
| **Factorio** | `https://factorio.freischule.info` | 34197/udp, 27015 | Gameserver |
| **Matrix** | `https://matrix.freischule.info` | — | inaktiv |

A-Record: `87.106.40.103`

---

## Globale Konventionen

- **JWT-Payload** enthält: `sub` (userId), `email`, `roles[]`, `permissions{}`
- **JWT-Verifikation**: Jeder Service holt den Public Key einmalig beim Start von `https://auth.freischule.info/jwt/public-key` (RS256) — kein Round-Trip pro Request
- **API-Key-Auth**: Interne Microservice-Kommunikation über `X-API-Key` Header
- **CORS**: Wird zentral auf NGINX-Ebene gehandhabt, nicht in den einzelnen Services
- **Exception-Reporting**: Alle Services melden Fehler an den ExceptionService

---

## Service-Dokumentation

Jeder Service/App hat seine eigene Datei im jeweiligen Repo:

- [AuthService](../AuthService/AuthService.md)
- [ProfilService](../ProfilService/ProfileService.md)
- [EmailService](../EmailService/EmailService.md)
- [ExceptionService](../ExceptionService/ExceptionService.md)
- [ObjectService](../ObjectService/ObjectService.md)
- [MessageService](../MessageService/MessageService.md)
- [MediaService](../MediaService/MediaService.md)
- [GitService](../GitService/GitService.md)
- [ForumService](../ForumService/ForumService.md)
- [RecordingService](../RecordingService/RecordingService.md)
- [WaveService](../WaveService/WaveService.md)
- [GeoService](../GeoService/GeoService.md)
- [TokenService](../TokenService/TokenService.md)
- [ActivationService](../ActivationService/ActivationService.md)
- [PaymentService](../PaymentService/PaymentService.md)
- [MarketService](../MarketService/MarketService.md)
- [TicketService](../TicketService/TicketService.md)
- [AdminClient](../AdminService/AdminClient.md)
- [VirtualOfficeServer](../VirtualOffice/VirtualOfficeServer.md)
