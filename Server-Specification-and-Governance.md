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