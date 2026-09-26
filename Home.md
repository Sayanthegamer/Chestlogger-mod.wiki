# 📦 Welcome to the ChestLogger Wiki

**ChestLogger** is an ultra-fast, zero-main-thread-lag container transaction audit, anti-griefing, item provenance, and smart theft detection engine designed natively for **Fabric 26.2** and **Paper 26.2** (built on pure Java 25).

---

## ⚡ Quick Start

### Installation

* **Fabric Mod (Server & Client)**:
  1. Download `chestlogger-fabric-2.6.4.jar` from [Releases](https://github.com/Sayanthegamer/Chestlogger-mod/releases) or Modrinth.
  2. Drop it into your `mods/` directory.
  3. Requires **Fabric Loader 0.19.3+**, **Fabric API**, and **Java 25**.
  4. *(Optional)* Install **Mod Menu** to access configuration directly from the in-game mods menu.

* **Paper / Purpur Plugin**:
  1. Download `chestlogger-paper-2.6.4.jar` from [Releases](https://github.com/Sayanthegamer/Chestlogger-mod/releases) or Modrinth.
  2. Drop it into your `plugins/` directory.
  3. Restart your server. *(Requires Paper 26.2 / 1.21.x running on Java 25; zero external dependencies)*.

---

## 🛡️ Core Systems at a Glance

### 1. Zero-Lag Container Auditing
* **Tick Impact:** **0 ms** — A lock-free MPSC ring buffer offloads all event serialization and I/O to background worker threads.
* **Containers Tracked:** Chests, Trapped Chests, Barrels, Shulker Boxes, Dispensers, Droppers, Crafters, and 54-slot Double Chests (including hopper automation across both halves).

### 2. Click-to-Inspect & Graphical History
* `/chestlog i` — Toggle click inspection mode (Left-click for chat log, Right-click for the 54-slot interactive GUI).
* `/chestlog inspect <X> <Y> <Z> [page]` — View paginated container history at specific coordinates.
* `/chestlog wand` — Displays inspect wand details and quick tips.

### 3. Container Claiming & Anti-Sniping
* Containers are automatically claimed under your name the moment you place them.
* `/chestlog claim [radius]` — Secure an unowned container or mass-claim all containers within an area (up to 16 blocks).
* `/chestlog transfer <player>` — Transfer container ownership to a teammate.
* **Anti-Sniping Defense:** Prevents claiming containers with recent audit history belonging to other players.

### 4. Smart Theft & Raid Detection Engine
* Differentiates legitimate teamwork from griefing in sub-20ms latency.
* Detects **🔴 Offline Theft**, **🟡 Absent Owner Looting**, and rapid multi-chest **Critical Raids**.
* **Consensual Proximity:** Automatically suppresses alerts when trading near the container owner (≤ 24 blocks).
* `/chestlog trust <player>` — Grant trusted teammate access without triggering security alarms.

### 5. Item Provenance & Chain of Custody
* `/chestlog trace` *(or `/chestlog trace hand`)* — Reconstruct the complete ownership and movement journey of the item held in your main hand.
* `/chestlog trace <X> <Y> <Z> [slot]` — Reconstruct provenance for an item inside a container slot (0–53).

### 6. Safe Non-Destructive Rollbacks
* `/chestlog rollback <X> <Y> <Z> <seconds> [player]` — Two-stage staged rollback preview and execution that compensates stolen slots without overwriting newer items.

### 7. In-Game Configuration & Mod Menu
* `/chestlog config` — Open the interactive configuration GUI on Paper or Fabric client with live hot-reloading (zero server restarts needed).
* Full **Mod Menu** integration on Fabric client via Game Menu ➔ Mods ➔ ChestLogger.

### 8. Built-in Web Observability Dashboard
* Built-in zero-dependency HTTP server with real-time incident feeds, spatial index statistics, and JSON/CSV data export:
  `http://localhost:8080/`

---

## 📚 Wiki Sections

* **[Commands & Permissions](Commands-and-Permissions)** — Complete command syntax, player vs admin segregation, and permission nodes.
* **[Rollback & Safety](Rollback-and-Safety)** — Two-stage rollback previews, confirmation tokens, and 54-slot double chest recovery.
* **[Storage & Performance](Storage-Architecture-and-Performance)** — Binary `.clog` segmentation, LZ4 compression, and crash-resilient tail recovery.
* **[REST API Reference](REST-API-Reference)** — Documentation for the built-in HTTP server and JSON telemetry endpoints.
* **[Frequently Asked Questions](Frequently-Asked-Questions)** — Common player questions, claim protection, and server troubleshooting.