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

## 🛡️ 1. Player Commands (No Admin / OP Required)

These commands can be run by **all players** on both Fabric and Paper servers to protect containers, share items with friends, and inspect personal history:

| Command Syntax | Description | Example Command |
|---|---|---|
| `/chestlog help` | Interactive, permission-filtered command directory. | `/chestlog help` |
| `/chestlog i` *(or `/cl i`)* | Toggles inspection click mode (Left-click: Chat, Right-click: GUI). | `/chestlog i` |
| `/chestlog claim` | Claims ownership of the targeted container (up to 6 blocks away). | `/chestlog claim` |
| `/chestlog claim <radius>` | Mass-claims all containers within a `<radius>` block area (1–16 blocks). | `/chestlog claim 12` |
| `/chestlog transfer <player>` | Transfers ownership of your container to `<player>`. | `/chestlog transfer Alex` |
| `/chestlog unclaim` | Releases your claim from the targeted container. | `/chestlog unclaim` |
| `/chestlog trust <player>` | Trusts `<player>` so they can withdraw items without triggering security alarms. | `/chestlog trust Alex` |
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

> ⚠️ **Safety Invariant:** Rollbacks always run in 2 stages so you can preview changes and verify conflicts before touching world inventory.

* **Step 1 (Preview Plan & Token):**
  `/chestlog rollback <x> <y> <z> <seconds> [player]`  
  *Example:* `/chestlog rollback 120 64 -300 3600 ThiefX`  
  *Calculates compensation and generates a temporary safety token (e.g. `a3f9b2`).*

* **Step 2 (Confirm & Apply):**
  `/chestlog rollback <x> <y> <z> <seconds> confirm <token>`  
  *Example:* `/chestlog rollback 120 64 -300 3600 confirm a3f9b2`  
  *Executes slot compensation directly into live world containers and writes to chunk storage.*

### Telemetry, Maintenance & Web

| Command Syntax | Description | Example Command |
|---|---|---|
| `/chestlog claim <radius>` | Admin mass-claiming up to 32 blocks radius. | `/chestlog claim 32` |
| `/chestlog stats` | Real-time queue saturation, throughput, and spatial index size. | `/chestlog stats` |
| `/chestlog purge <days> [token]` | Two-step safe purge of log segments older than `<days>`. | `/chestlog purge 90 c81e4b` |