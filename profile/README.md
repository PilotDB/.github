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
| **PostgreSQL 18** | `db.pilotdb.dev:6543` (transaction) / `:5452` (session) | TLS required (`sslmode=require`), isolated DB & role |
| **MongoDB 8** | `db.pilotdb.dev:27017` | Single-node `rs0` replica set over TLS |
| **Valkey 8** | `db.pilotdb.dev:6380` (`rediss://`) | Redis-compatible, persistent volume, `noeviction` |

## Plans

All plans stay awake 24/7 — no cold starts or auto-pausing. Add Valkey on any tier for **50% off** (`1.5x` total). Optional automated backups are `+10%`.

| Tier | Price | Postgres | MongoDB | Valkey |
| --- | --- | --- | --- | --- |
| **Base** | `$12/yr` (`$1/mo`) | 200 MB · 2 pool / 2 clients | 100 MB | 64 MB |
| **Up 1** | `$3/mo` (`$30/yr`) | 2 GB · 4 pool / 10 clients | 2 GB | 512 MB |
| **Up 2** | `$8/mo` (`$79.99/yr`) | 10 GB · 8 pool / 24 clients | 10 GB | 2 GB |

Your first Base database includes a **14-day free trial** with no credit card required.

## AI Agent Integration (MCP)

Provision and inspect databases directly from coding agents over Streamable HTTP MCP:

- **MCP endpoint:** `https://pilotdb.dev/api/mcp`
- **Agent spec:** [pilotdb.dev/agents.txt](https://pilotdb.dev/agents.txt) · [pilotdb.dev/llms.txt](https://pilotdb.dev/llms.txt)

## Links

[Website](https://pilotdb.dev) · [Guides](https://pilotdb.dev/guides) · [Compare](https://pilotdb.dev/compare) · [X](https://x.com/pilotdb_dev) · [Bluesky](https://bsky.app/profile/pilotdb.dev) · [LinkedIn](https://www.linkedin.com/company/pilotdb) · [Peerlist](https://peerlist.io/pilotdb) · [hello@pilotdb.dev](mailto:hello@pilotdb.dev)
