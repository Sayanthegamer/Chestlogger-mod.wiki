# 🎮 Commands & Permissions Reference

> **The Definitive Cheat Sheet for Players, Builders, Moderators & Administrators (v2.6.4)**  
> *Base Command Aliases: `/chestlog` or `/cl`*

---

## 📑 Command Tree Overview

```
/chestlog (or /cl)
  ├── help ─────────────┴── (Display interactive, permission-filtered command directory)
  ├── i / inspect ──────┬── [none] (Toggle inspect click mode: Left-click chat, Right-click GUI)
  │                     ├── <x> <y> <z> [page]
  │                     └── <x> <y> <z> <player> [page]
  ├── wand ─────────────┴── (Display wand details & quick instructions)
  ├── trace ────────────┬── [none] / hand (Trace main-hand item provenance)
  │                     └── <x> <y> <z> [slot] (Trace item in container slot 0–53)
  ├── claim ────────────┬── [none] (Claim targeted container)
  │                     └── <radius> (Mass-claim: Players 1–16, Admins 1–32)
  ├── transfer ─────────┴── <player> (Transfer container claim ownership)
  ├── unclaim ──────────┴── (Remove claim on targeted container)
  ├── trust ────────────┬── <player> (Trust teammate to access your containers)
  ├── untrust ──────────┼── <player> (Revoke trust from player)
  └── trustlist ────────┴── (List your trusted players)
  ├── rollback ─────────┬── <x> <y> <z> <seconds> [player] (Stage 1: Preview)
  │                     └── <x> <y> <z> <sec> confirm <token> (Stage 2: Execute)
  ├── stats ────────────┴── (Display live queue, saturation & index telemetry)
  ├── purge ────────────┬── <days> (Generate purge confirmation token)
  │                     └── <days> <token> (Execute permanent segment purge)
  ├── config / settings ┬── [none] (Open in-game interactive GUI)
  │                     ├── reload (Hot-swap configs from disk)
  │                     ├── get <key> (Query specific config value)
  │                     └── set <key> <value> (Update setting immediately)
  └── web ──────────────┴── [start|stop] (Paper: Manage embedded web server)
```

---

## 🛡️ 1. Player Commands (No Permissions Required)

These commands can be run by **all players** on both Fabric and Paper servers:

| Command Syntax | Description | Example Command |
|---|---|---|
| `/chestlog help` | Interactive, permission-filtered command directory. | `/chestlog help` |
| `/chestlog i` *(or `/cl i`)* | Toggles inspection click mode (Left-click: Chat, Right-click: GUI). | `/chestlog i` |
| `/chestlog claim` | Claims ownership of the targeted container (up to 6 blocks away). | `/chestlog claim` |
| `/chestlog claim <radius>` | Mass-claims all containers within a `<radius>` block area (1–16 blocks). | `/chestlog claim 12` |
| `/chestlog transfer <player>` | Transfers ownership of your container to `<player>`. | `/chestlog transfer Alex` |
| `/chestlog unclaim` | Releases your claim from the targeted container. | `/chestlog unclaim` |
| `/chestlog trust <player>` | Trusts `<player>` so they can withdraw items without triggering alerts. | `/chestlog trust Alex` |
| `/chestlog untrust <player>` | Removes `<player>` from your container trust list. | `/chestlog untrust Alex` |
| `/chestlog trustlist` | Displays a list of all players you currently trust. | `/chestlog trustlist` |
| `/chestlog trace` *(or `trace hand`)* | Reconstructs the full custody journey of the item held in your main hand. | `/chestlog trace` |

---

## 🔎 2. Moderator & Investigation Commands

Used by staff to investigate theft, inspect griefing, and follow chains of custody:

| Command Syntax | Description | Example Command |
|---|---|---|
| `/chestlog inspect <x> <y> <z> [page]` | Displays paginated transaction history for the container at coordinates. | `/chestlog inspect 120 64 -300 1` |
| `/chestlog inspect <x> <y> <z> <player> [page]` | Filters container history at coordinates to actions by `<player>`. | `/chestlog inspect 120 64 -300 ThiefX 1` |
| `/chestlog wand` | Displays the configured wand item name and controls. | `/chestlog wand` |
| `/chestlog trace <x> <y> <z> [slot]` | Reconstructs provenance for the item inside slot `[slot]` (0–53). | `/chestlog trace 120 64 -300 0` |

---

## ⏪ 3. Administrator & Rollback Commands

### Two-Stage Staged Rollback System

* **Step 1 (Preview Plan & Token):**
  `/chestlog rollback <x> <y> <z> <seconds> [player]`  
  *Calculates compensation and generates a temporary safety token (e.g. `a3f9b2`).*

* **Step 2 (Confirm & Apply):**
  `/chestlog rollback <x> <y> <z> <seconds> confirm <token>`  
  *Executes slot compensation directly into live world containers and writes to chunk storage.*

### Telemetry, Maintenance & Settings

| Command Syntax | Description | Example Command |
|---|---|---|
| `/chestlog claim <radius>` | Admin mass-claiming up to 32 blocks radius. | `/chestlog claim 32` |
| `/chestlog stats` | Real-time queue saturation, throughput, and spatial index size. | `/chestlog stats` |
| `/chestlog purge <days> [token]` | Two-step safe purge of log segments older than `<days>`. | `/chestlog purge 90 c81e4b` |
| `/chestlog config` | Open in-game interactive GUI (also via Mod Menu on Fabric). | `/chestlog config` |
| `/chestlog config reload` | Hot-reload all configurations from disk. | `/chestlog config reload` |
| `/chestlog config get <key>` | Query specific configuration value. | `/chestlog config get webhook` |
| `/chestlog config set <key> <val>` | Update setting and hot-swap in memory immediately. | `/chestlog config set owner_distance 32` |
| `/chestlog web [start\|stop]` | *(Paper)* Manage the built-in HTTP Web Dashboard server. | `/chestlog web start` |

---

## 🔒 4. Permissions Matrix

### Fabric Mod
* **General Players:** Access to `/chestlog help`, `/chestlog claim`, `/chestlog transfer`, `/chestlog unclaim`, `/chestlog trust`, `/chestlog untrust`, `/chestlog trustlist`, `/chestlog trace`, and `/chestlog i`.
* **Staff & Admins:** Require **Operator Level 2+** for `/chestlog inspect`, `/chestlog wand`, `/chestlog rollback`, `/chestlog stats`, `/chestlog purge`, and `/chestlog config`.

### Paper Plugin (Bukkit / LuckPerms)

| Permission Node | Default | Description |
|---|---|---|
| `chestlogger.admin` | `op` | Master administrative wildcard granting full access. |
| `chestlogger.claim` | `true` | Access to `/chestlog claim`, `transfer`, and `unclaim`. |
| `chestlogger.trust` | `true` | Access to `/chestlog trust`, `untrust`, and `trustlist`. |
| `chestlogger.trace` | `true` | Access to `/chestlog trace` for held item in main hand. |
| `chestlogger.inspect` | `op` | Access to container inspection, slot tracing, and wand. |
| `chestlogger.rollback` | `op` | Access to calculate and confirm rollbacks. |
| `chestlogger.stats` | `op` | Access to view live memory queue and index telemetry. |
| `chestlogger.purge` | `op` | Access to purge historical log segments. |
| `chestlogger.web` | `op` | Access to web dashboard authentication and controls. |

---

## ⏱️ 5. Duration Reference for Rollbacks

| Duration | Seconds Value | Example Rollback Command |
|---|---|---|
| **5 Minutes** | `300` | `/chestlog rollback 120 64 -300 300` |
| **15 Minutes** | `900` | `/chestlog rollback 120 64 -300 900` |
| **30 Minutes** | `1800` | `/chestlog rollback 120 64 -300 1800` |
| **1 Hour** | `3600` | `/chestlog rollback 120 64 -300 3600` |
| **6 Hours** | `21600` | `/chestlog rollback 120 64 -300 21600` |
| **12 Hours** | `43200` | `/chestlog rollback 120 64 -300 43200` |
| **24 Hours (1 Day)** | `86400` | `/chestlog rollback 120 64 -300 86400` |
| **3 Days** | `259200` | `/chestlog rollback 120 64 -300 259200` |
| **7 Days (1 Week)** | `604800` | `/chestlog rollback 120 64 -300 604800` |