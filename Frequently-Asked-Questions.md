# ❓ Frequently Asked Questions (FAQ)

Find answers to common questions about installation, client/server compatibility, theft prevention, and troubleshooting for ChestLogger v2.6.4.

---

### 1. Does ChestLogger cause server lag (tick drops)?
**No.** ChestLogger uses a lock-free, asynchronous MPSC ring buffer. When a player opens a chest or moves an item, the event is enqueued in memory in under **0.01 milliseconds**. All disk writes and LZ4 compression happen on a separate background thread, resulting in **0 ms main-thread tick impact**.

---

### 2. Do players need to install the mod to join my server?
**No.** ChestLogger is **100% server-authoritative**:
* **Vanilla & Bedrock (Geyser)** players can join without installing anything.
* **Paper Servers:** Players and staff have access to full 54-slot in-game visual GUIs (`PaperChestHistoryView`, `PaperChestConfigView`, and `PaperProvenanceGuiView`) using standard inventory menus.
* **Fabric Clients (Optional):** If staff or players install `chestlogger-fabric` on their client, they get native client-rendered GUI screens with smooth animations and direct **Mod Menu** configuration hooks.

---

### 3. Is Fabric API required for the Fabric mod?
**Yes.** `chestlogger-fabric` strictly requires **Fabric API** (`fabric-api: *`) and **Fabric Loader 0.19.3+**. If Fabric API is missing from your `mods/` directory, Fabric Loader will refuse to launch the game and show an error dialog.

---

### 4. Can I use the Paper plugin on older Minecraft versions?
**No.** ChestLogger is compiled to Java 25 bytecode and targets modern API structures (`api-version: '1.21'`, `Registry.MATERIAL`, and 1.14+ materials like `BARREL`, `BELL`, and `GRAY_DYE`). Running it on servers with Java 8, 16, 17, or 21 will cause an `UnsupportedClassVersionError`. It is designed specifically for **Paper 26.2 / modern 1.21.x running on Java 25**.

---

### 5. Why can't I connect to the Web Dashboard from my browser?
If your server is hosted on a VPS, Pterodactyl panel, or cloud host:
1. **Host Binding:** By default, ChestLogger binds to `127.0.0.1` (localhost only). In `config/chestlogger_web.json`, change `"host"` to `"0.0.0.0"`.
2. **Dedicated Port:** Allocate an additional open port from your server hosting provider (e.g. `25580`) and set `"port"` to match that allocated port.
3. **Secret Token:** Copy the auto-generated 32-character `secretToken` from `config/chestlogger_web.json` and enter it into the browser login prompt.

---

### 6. How do I stop security alerts when friends share chests?
Use the **Directional Trust System**:
* Run **`/chestlog trust <FriendUsername>`** to add your teammate to your trusted list.
* Trusted teammates can withdraw items freely without triggering administrative alarms or Discord notifications.
* **Consensual Proximity:** Even if you haven't trusted someone, if you trade while standing within ≤ 24 blocks of your chest, ChestLogger automatically treats the interaction as a friendly trade and suppresses the alert!

---

### 7. How does Anti-Sniping protect containers?
If an unowned chest contains valuables, griefers cannot simply run `/chestlog claim` to steal it. ChestLogger's **Anti-Sniping Engine** checks the spatial transaction history of the block. If another player placed the container or recently interacted with it, the claim request is blocked.

---

### 8. Can hoppers secretly steal items from my double chests?
**No.** ChestLogger tracks all hopper insertions and extractions (`HOPPER_EXTRACT`, `HOPPER_INSERT`). In v2.6.4, double chests use **dual-coordinate tracking**, ensuring transactions are recorded across both physical block positions and all 54 slots (0–53).

---

### 9. What happens if a griefer breaks one half of my double chest?
ChestLogger's **Adaptive Recovery Engine** automatically detects that only 27 slots remain. During a rollback, it redirects items from the missing half into remaining empty slots in the surviving single chest instead of losing them.

---

### 10. Can I configure ChestLogger in-game without editing JSON files?
**Yes!**
* **In-Game Command:** Run `/chestlog config` to open the interactive configuration screen.
* **Fabric Mod Menu:** Open **Game Menu ➔ Mods ➔ ChestLogger ➔ Configure**.
* Changes to alert cooldowns, owner proximity distances, and web settings apply instantly via **live hot-reloading** without server restarts.

---

### 11. Where are the `.clog` logs stored on disk?
All binary transaction logs and spatial index files are stored in your server's root or world directory under:
* `chestlogger/data/*.clog` (Compressed append-only transaction logs)
* `chestlogger/indexes/*.cidx` (64-bit spatial index files)
* `config/chestlogger_*.json` (Configuration files)