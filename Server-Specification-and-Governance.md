# `slug.json` Specification & Server Governance

This page details the metadata file required to list a server in `herrcht-metaserver` as well as the institutional documents and links exposed by `herrcht-server`.

---

## 1. Detailed `slug.json` Reference

Every server entry lives in `servers/<id>.json` (using `example/slug.json` as a template):

```json
{
  "id": "my-realm",
  "name": "My Community Server",
  "baseUrl": "[https://play.my-realm.example](https://play.my-realm.example)",
  "region": "EU",
  "languages": ["en-US", "de-DE"],
  "official": false,
  "description": "Balanced community instance with daily backups and active moderation.",
  "tags": ["community", "standard-speed"]
}

```

### Field Breakdown

| Field | Type | Required | Rules & Description |
| --- | --- | --- | --- |
| `id` | `string` | Yes | URL-safe `kebab-case` identifier (`^[a-z0-9-]+$`). **Must exactly match the filename** (`servers/<id>.json`). |
| `name` | `string` | Yes | Public display name shown in the server directory (3–60 characters). |
| `baseUrl` | `string` | Yes | Public **HTTPS** root URL of your `herrcht-server` instance without a trailing slash (e.g., `https://play.my-realm.example`). |
| `region` | `string` | Yes | Hosting geographic/network region so players can estimate latency: `NA`, `SA`, `EU`, `AS`, `OC`, or `GLOBAL`. |
| `languages` | `string[]` | Yes | List of BCP 47 language tags tolerated/supported for player-to-player communication on this server (e.g., `["en-US"]`). |
| `official` | `boolean` | Yes | Must be `false` for community servers. Reserved exclusively for core project instances. |
| `description` | `string` | No | Brief summary of the server's focus, pace, or community (max 200 characters). |
| `tags` | `string[]` | No | Up to 5 lowercase tags for filtering and discovery (e.g., `["pvp", "casual"]`). |

> **Operational Recommendation:** Maintain **> 95% uptime SLA** and keep TLS certificates valid so `herrcht-client` can connect securely without Man-in-the-Middle warnings.

## 2. Server Documents & External Links (`/api/v1/status`)

While `slug.json` stores static directory metadata, `herrcht-server` serves live operational documents and external policy URLs directly via `GET /api/v1/status` (configured via environment variables or `application.yml` — see the [Server Wiki](https://github.com/herrcht/herrcht-server/wiki)).

### In-Client Markdown Documents (`docs-dir`)

These three Markdown files are rendered directly inside the server profile modal in `herrcht-client`:

* **`welcome.md` (`docs.welcome`):** The instance's onboarding guide. Explains what makes this server unique, its acceleration speed, seasonal schedule, and how new players should get started.
* **`motd.md` (`docs.motd` — Message of the Day):** Dynamic operational announcements displayed prominently in the server profile. Used for maintenance windows, version upgrades, seasonal resets, or live events.
* **`rules.md` (`docs.rules`):** The core gameplay and server regulations enforced by the instance administrators.

### External Policy & Institutional Links (`herrcht.server.links.*`)

Because each server is operated independently, administrators should configure three external HTTPS URLs so players can review legal and community commitments before registering:

* **`homepageUrl` (`HERRCHT_LINK_HOMEPAGE`):** The main website, portal, forum, or Discord/Matrix landing page for the server or hosting community.
* **`termsOfServiceUrl` (`HERRCHT_LINK_TOS`):** The formal legal agreement governing account usage, service availability, data handling, and liability on that instance.
* **`codeOfConductUrl` (`HERRCHT_LINK_COC`):** The behavioral and ethical standards expected from players and staff in social interactions.

## 3. Difference Between Rules, Terms of Service, and Code of Conduct

Although related, these three documents serve distinct purposes in an independent multiplayer instance:

| Aspect | Server Rules (`rules.md`) | Code of Conduct (`codeOfConductUrl`) | Terms of Service (`termsOfServiceUrl`) |
| --- | --- | --- | --- |
| **Primary Focus** | **In-game mechanics & fair play** | **Human behavior & community ethics** | **Legal rights, liability & service terms** |
| **What it Covers** | Multi-accounting, scripting/botting, bug exploitation, account sharing, alliance/war limits. | Harassment, hate speech, doxxing, spam, respectful communication in chats/forums. | Account ownership, right to terminate accounts, data privacy/LGPD/GDPR, uptime disclaimers, monetization/donations. |
| **Target Audience** | Players interacting with game systems. | Players, moderators, and administrators interacting socially. | Account holders and the entity/admin operating the server. |
| **Enforcement** | In-game penalties (warnings, resource rollbacks, temporary/permanent game bans). | Communication mutes, community bans, moderation actions. | Account suspension/deletion and legal limitation of liability. |