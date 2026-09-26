# 🌐 REST API & Web Observability Reference

ChestLogger includes an embedded, zero-dependency HTTP server running by default on port **`8080`**. It provides a single-page web dashboard and authenticated JSON/CSV endpoints for external network tools, web panels, and forensic auditing.

---

## ⚙️ Server Hosting & Network Configuration (Important!)

By default, ChestLogger uses strict security defaults in `config/chestlogger_web.json`:
1. **Disabled by default:** `"enabled": false`
2. **Localhost binding only:** `"host": "127.0.0.1"`
3. **Random 32-character secret token:** Auto-generated on first run.

### ⚠️ How to Enable on a Remote Server / Host (Pterodactyl, VPS, Cloud)

If your Minecraft server is hosted remotely (on a VPS, Pterodactyl panel, BisectHosting, PebbleHost, etc.), **`127.0.0.1` will block external browser access**. You must bind to `0.0.0.0` and use an allocated port:

1. **Allocate a Dedicated Port:** In your server hosting panel (e.g., Pterodactyl Network tab) or VPS firewall (UFW/Security Groups), allocate an additional open port (e.g., `25580` or `8080`).
2. **Edit `config/chestlogger_web.json`:**
   ```json
   {
     "enabled": true,
     "host": "0.0.0.0",
     "port": 25580,
     "secretToken": "your-secure-32-char-token-here",
     "allowedOrigins": "*",
     "maxConnections": 20
   }
   ```
   * **`host: "0.0.0.0"`** tells the web server to listen on all network interfaces so external browsers can connect.
   * **`port`** must match the dedicated secondary port allocated by your host.
3. **Access the Dashboard:** Open your browser and navigate to:  
   `http://<your-server-ip>:<your-allocated-port>/`  
   Enter your `secretToken` when prompted to authenticate.

---

## 🔒 Authentication & Rate Limiting

All `/api/v1/*` requests require an authentication token passed via either:
* **Header:** `X-ChestLogger-Auth: <token>`
* **Bearer Authorization:** `Authorization: Bearer <token>`
* **Query Parameter:** `?token=<token>`

* **Rate Limiting:** Protects the server thread from request flooding. Clients exceeding rate limits receive `HTTP 429 Too Many Requests`.

---

## 🔌 API Endpoints Reference

### 1. Service Health Check
* **Path:** `GET /api/v1/health`
* **Description:** Simple liveness probe for monitoring containers or load balancers.
* **Response (JSON):**
  ```json
  {
    "status": "UP",
    "service": "ChestLogger"
  }
  ```

---

### 2. Live Telemetry & Metrics
* **Path:** `GET /api/v1/stats`
* **Description:** Real-time queue saturation, throughput, index sizing, and uptime.
* **Response (JSON):**
  ```json
  {
    "queueDepth": 0,
    "queueCapacity": 65536,
    "enqueuedCount": 18420,
    "drainedCount": 18420,
    "activeSegments": 4,
    "indexedTransactions": 18420,
    "uptimeSeconds": 8420
  }
  ```

---

### 3. Query Transaction Logs
* **Path:** `GET /api/v1/query`
* **Description:** Retrieves filtered container transaction records.
* **Query Parameters:**
  * `x`, `y`, `z` — Block coordinates (integers).
  * `dimension` — Dimension key (e.g. `minecraft:overworld`).
  * `player` — Filter by player name or UUID.
  * `action` — Filter by `ActionType` (e.g. `SHIFT_CLICK_EXTRACT`, `CONTAINER_BREAK`).
  * `since` — Milliseconds timestamp lookback filter.
  * `limit` — Maximum results to return (default: `50`, max: `500`).
* **Example Request:**
  ```bash
  curl -H "X-ChestLogger-Auth: my-secret-token" \
       "http://your-server-ip:25580/api/v1/query?x=120&y=64&z=-350&limit=10"
  ```
* **Response (JSON):**
  ```json
  [
    {
      "sequenceId": 4012,
      "timestamp": 1723901234567,
      "action": "SHIFT_CLICK_EXTRACT",
      "actorType": "PLAYER",
      "actorName": "Steve",
      "actorUuid": "85638e6b-69c5-49c0-988b-1d6db7072c47",
      "dimension": "minecraft:overworld",
      "x": 120,
      "y": 64,
      "z": -350,
      "slot": 4,
      "itemId": "minecraft:diamond",
      "delta": -16,
      "previousCount": 64,
      "newCount": 48,
      "metadataHash": 0
    }
  ]
  ```

---

### 4. Item Provenance Graph
* **Path:** `GET /api/v1/provenance`
* **Description:** Reconstructs the complete lifecycle DAG (Directed Acyclic Graph) for a specific item across player inventories, containers, and hoppers.
* **Query Parameters:**
  * `itemId` — Namespaced item identifier (e.g. `minecraft:netherite_sword`).
  * `x`, `y`, `z` — Optional container coordinates where the item was observed.
  * `metadataHash` — Optional 64-bit component hash to isolate exact non-fungible gear.

---

### 5. Security Incidents Feed
* **Path:** `GET /api/v1/incidents`
* **Description:** Streams real-time theft, raid velocity bursts, and offline extraction alerts stored in the server's telemetry ring buffer.
* **Response (JSON):**
  ```json
  [
    {
      "timestamp": 1723904567890,
      "severity": "CRITICAL_RAID",
      "actorName": "GrieferGuy",
      "victimName": "BuilderBob",
      "location": "minecraft:overworld [120, 64, -350]",
      "distinctContainers": 4,
      "timeWindowSeconds": 45
    }
  ]
  ```

---

### 6. Player Trust Graph Management
* **Path:** `GET /api/v1/trust?player=<username>`
* **Description:** Queries the list of trusted teammates for a player.
* **Path:** `POST /api/v1/trust`
* **Description:** Add or remove trust entries via external web panels.

---

### 7. Export Audit Logs (CSV / JSON)
* **Paths:**
  * `GET /api/v1/export/csv` — Stream RFC 4180 CSV spreadsheet.
  * `GET /api/v1/export/json` — Stream raw JSON dump.
* **Example Download:**
  ```bash
  curl -H "X-ChestLogger-Auth: my-secret-token" \
       -o audit_dump.csv \
       "http://your-server-ip:25580/api/v1/export/csv?x=120&y=64&z=-350"
  ```

---

## 🖥️ Built-In Web Dashboard

When visiting `http://your-server-ip:25580/` in any modern web browser:
* **Live Incident Feed:** Real-time visual cards displaying ongoing thefts and raid bursts.
* **Transaction Explorer:** Filterable search interface with coordinate selectors and player filters.
* **Interactive DAG Journey Visualizer:** Visual SVG node graph rendering the lifecycle and transfers of items.
* **Zero External CDN Dependencies:** All CSS, JavaScript, and SVG icons are bundled directly within mod resources.