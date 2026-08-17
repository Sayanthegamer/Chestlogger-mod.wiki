# ⚡ Storage Architecture & Performance

This page details the underlying storage engine, binary file formats, and low-overhead design principles behind ChestLogger.

---

## 🏗️ Technical Architecture

ChestLogger is built from the ground up to replace traditional SQL-heavy anti-griefing plugins that cause server tick lag during heavy container activity.

```
Player / Automation Event
          │
          ▼
┌───────────────────────────┐
│ Lock-Free MPSC Ring Buffer│  ◄── Zero Main-Thread Blocking (0 ms tick impact)
└─────────────┬─────────────┘
              │ (Async Background Flush)
              ▼
┌───────────────────────────┐
│  LZ4 Binary Block Writer  │  ◄── Append-Only `.clog` files (<30 bytes / tx)
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ Memory-Mapped Spatial IDX │  ◄── Instant O(log N) coordinate queries
└───────────────────────────┘
```

---

## 💾 Custom `.clog` Binary Storage Format

Instead of massive relational databases with write-locks, ChestLogger uses an **append-only binary format** compressed with pure **LZ4 block compression**:

* **Ultra-Compact Footprint**: A typical transaction (player, timestamp, coordinate, slot, item ID, and count delta) consumes **less than 30 bytes** on disk.
* **String Table Dictionary**: Item IDs (e.g. `minecraft:netherite_chestplate`) and player names are interned into string tables to eliminate redundant text storage.
* **Sequential I/O (Budget Host & HDD Friendly)**: Disk writes are purely sequential and flushed in batches. This eliminates random disk seek storms on hosts like Aternos, free tiers, or budget HDD servers.

---

## 🛡️ Crash Durability & Tail Checkpoints

* **CRC32 Tail Checkpoints**: Every segment write contains a 32-bit cyclical redundancy checksum.
* **Self-Healing on Crash**: If the host machine abruptly loses power or receives a `SIGKILL`, the recovery engine detects incomplete tail frames upon server startup, safely truncates the corrupted byte tail, and preserves 100% of previous valid transactions.

---

## 🔍 Memory-Mapped Spatial Indexing

* **Coordinate Partitioning**: Spatial index pointers are packed into fixed-width 64-bit coordinate keys (`BlockPosUtil.pack`).
* **Fast Query Retrieval**: Lookups by coordinate (`/chestlog inspect <X> <Y> <Z>`) execute in sub-millisecond time without scanning entire disk logs.
* **Bounded RAM Footprint**: The index uses compact memory-mapped files and off-heap ring buffers to guarantee the mod never causes Out-Of-Memory (OOM) errors even under millions of transactions.