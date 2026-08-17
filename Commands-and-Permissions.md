# 🎮 Commands & Permissions

This page covers all available in-game and console commands along with their corresponding permission nodes.

---

## 📋 Command Reference

### 1. Inspection Commands
Inspect all logged transactions for a specific container block.

* `/chestlog inspect <X> <Y> <Z> [page]`
  * **Description**: Displays paginated transaction history for the container at the given coordinates.
  * **Example**: `/chestlog inspect 120 64 -350 1`

* `/chestlog inspect <X> <Y> <Z> <player> [page]`
  * **Description**: Filters the container's history to show only actions performed by a specific player.
  * **Example**: `/chestlog inspect 120 64 -350 Steve 1`

---

### 2. Rollback Commands
Safely undo unauthorized item withdrawals or placements using a 2-step confirmation token system.

* `/chestlog rollback <X> <Y> <Z> <seconds> [player]`
  * **Description**: Calculates a dry-run compensation plan for the specified time window (in seconds) and generates an ephemeral confirmation token.
  * **Example**: `/chestlog rollback 120 64 -350 3600 GriefGuy`
  * **Output**: Returns planned step count, detected conflicts, and a token (e.g., `#A9B2C1`).

* `/chestlog rollback <X> <Y> <Z> <seconds> confirm <token>`
  * **Description**: Confirms and immediately applies the planned item compensations.
  * **Example**: `/chestlog rollback 120 64 -350 3600 confirm A9B2C1`

---

### 3. Telemetry & Metrics
View live server-side memory queue depth and storage metrics.

* `/chestlog stats`
  * **Description**: Displays real-time statistics including queue throughput, RAM buffer utilization, active log segment index sizes, and total indexed transactions.

---

## 🔒 Permissions

### Fabric Mod
On Fabric servers, all `/chestlog` commands require **Operator Level 2** (standard server admin level).

---

### Paper / Purpur / Spigot Plugin
On Bukkit-based servers, commands are managed via granular permission nodes (compatible with LuckPerms):

* `chestlogger.admin` — Master wildcard granting access to all ChestLogger commands.
* `chestlogger.inspect` — Allows running `/chestlog inspect`.
* `chestlogger.rollback` — Allows calculating and confirming `/chestlog rollback`.
* `chestlogger.stats` — Allows viewing live queue telemetry via `/chestlog stats`.