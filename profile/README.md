<p align="center">
  <a href="https://pilotdb.dev">
    <img src="./cover.png" alt="PilotDB — Always-on databases from $12/yr" width="100%" />
  </a>
</p>

# PilotDB

Managed, always-on **PostgreSQL 18**, **MongoDB 8**, and Redis-compatible **Valkey 8** databases starting at **$1/mo ($12/yr)**. Databases only — deploy your app anywhere and connect over TLS or MCP.

## Engines

| Engine | Endpoint | Notes |
| --- | --- | --- |
| **PostgreSQL 18** | `db.pilotdb.dev:6543` (transaction) / `:5452` (session) | Connection-pooled via **PilotPool**, TLS required (`sslmode=require`), isolated DB & role, optional `pgvector` & `PostGIS` |
| **MongoDB 8** | `db.pilotdb.dev:27017` | Single-node `rs0` replica set over TLS |
| **Valkey 8** | `db.pilotdb.dev:6380` (`rediss://`) | Redis-compatible, persistent volume, `noeviction` |

## Plans

All plans stay awake 24/7 — no cold starts or auto-pausing. **Daily backups are included on every plan** at no extra charge (latest 7 successful backups per database, plus weekly automated server restore verification). Add Valkey at database creation on any tier for **50% off** (`1.5x` total).

| Tier | Price | Postgres | MongoDB | Valkey | DB + Valkey Bundle |
| --- | --- | --- | --- | --- | --- |
| **Launch** | `$12/yr` (`$1/mo`, billed annually) | 64 MB · 2 pool / 10 clients | 64 MB | 64 MB RAM | `$18/yr` |
| **Growth** | `$9/qtr` (billed quarterly) or `$30/yr` | 1 GB · 4 pool / 24 clients | 1 GB | 256 MB RAM | `$13.50/qtr` or `$45/yr` |
| **Scale** | `$8/mo` or `$79.99/yr` | 10 GB · 12 pool / 60 clients | 10 GB | 1 GB RAM | `$12/mo` or `$119.99/yr` |

- **Extensions + 2x Storage Pack (Launch Postgres, opt-in):** `$18/yr` (`+$6/yr`, or `$24/yr` bundled with 64 MB Valkey) doubles Launch Postgres storage to **128 MB** and unlocks `pgvector` and `PostGIS`. Included at no extra cost on **Growth** and **Scale**.
- **Free trial:** Sign-up is open to everyone at [pilotdb.dev](https://pilotdb.dev). Your first standalone Launch database includes a **7-day free trial** with no credit card required (3-day backup retention if an unsubscribed trial ends). Bundles have no free trial. Paid plans carry a 14-day refund policy.

## AI Agent Integration (MCP)

Provision, import, and inspect databases directly from coding agents over Streamable HTTP MCP (browser OAuth 2.1 or `pdb_...` API keys):

- **MCP endpoint:** `https://pilotdb.dev/api/mcp`
- **Agent spec:** [pilotdb.dev/agents.txt](https://pilotdb.dev/agents.txt) · [pilotdb.dev/llms.txt](https://pilotdb.dev/llms.txt)

## Links

[Website](https://pilotdb.dev) · [Guides](https://pilotdb.dev/guides) · [Compare](https://pilotdb.dev/compare) · [X](https://x.com/pilotdb_dev) · [Bluesky](https://bsky.app/profile/pilotdb.dev) · [LinkedIn](https://www.linkedin.com/company/pilotdb) · [Peerlist](https://peerlist.io/pilotdb) · [hello@pilotdb.dev](mailto:hello@pilotdb.dev)
