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