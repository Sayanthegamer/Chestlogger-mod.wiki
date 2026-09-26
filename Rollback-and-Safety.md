# ⏪ Rollback System & Safety Architecture

ChestLogger features a non-destructive, transaction-based compensation rollback engine designed to undo thefts and griefing without corrupting container states or erasing newer legitimate items.

---

## 🛡️ Core Safety Principles

### 1. Two-Stage Ephemeral Confirmation Tokens

Rollbacks never modify world container contents immediately upon executing the command.

```
[ ADMIN EXECUTES PREVIEW ]
          │
          ▼
Calculate inverse slot deltas in virtual memory
          │
          ▼
Count space conflicts & detect custom item components
          │
          ▼
Output preview summary & generate temporary 6-character token (e.g. #a3f9b2)
          │
          ▼
[ ADMIN REVIEWS & CONFIRMS ] ──> Apply compensation directly into world containers
```

1. **Step 1 (Preview):** Run `/chestlog rollback <X> <Y> <Z> <seconds> [player]`.
   * Simulates the inverse transaction deltas in memory.
   * Outputs the count of items to restore/remove, conflict counts, and a 6-character confirmation token (expires after 60 seconds).
2. **Step 2 (Execution):** Run `/chestlog rollback <X> <Y> <Z> <seconds> confirm <token>`.
   * Applies the compensation plan live on the server thread.

---

### 2. Zero-Overwrite Item Protection

Unlike traditional rollback tools that force hard snapshot overwrites:

* **Stack Merging:** If an item needs to be restored and the container already contains a matching partial stack, the engine merges into the existing stack up to its maximum stack size (64).
* **Slot Relocation:** If the original slot is now occupied by an unrelated item, the engine automatically finds the next available empty slot in the container.
* **Conflict Guard:** If the container is 100% full with zero remaining space, the engine **refuses to delete or overwrite** existing items. It flags the conflict, skips the slot, and warns the administrator.

---

### 3. Chunk Persistence & Crash Resilience (v2.6.0+)

Older rollback engines often modify in-memory inventories without marking chunk storage dirty, causing items to vanish if the server restarts unexpectedly.

* **Paper:** Executes `container.update(true, true)` on the server main thread immediately after slot compensation, forcing an atomic flush to chunk storage.
* **Fabric:** Invokes `blockEntity.setChanged()` and marks the chunk dirty on the `ServerLevel`, guaranteeing immediate persistence to disk on world save.

---

### 4. Custom Item Components & Hash Tracking

* Every item logged has a 64-bit component fingerprint hash (`metadataHash`) representing custom enchantments, names, lore, and component data.
* If a rolled-back item possessed custom component data that cannot be reconstructed from material ID alone, the engine outputs an explicit warning log so administrators know the item had unique metadata:
  ```
  [WARN] Rollback: Item minecraft:diamond_sword in slot 0 had custom components (hash: 729104) that cannot be reconstructed from hash alone
  ```

---

## 👥 Double Chest (54-Slot) Linked Container Parity

ChestLogger indexes linked double chests across both physical block coordinates (Primary and Secondary halves).

### Dual-Coordinate Tracking
* When players interact with a double chest, transactions are logged across the full 54 slots (0–53).
* Inspecting or rolling back **either half** retrieves and processes the complete 54-slot linked history.
* In v2.6.4, hopper automation interacting with double chests emits dual-coordinate transaction records for both linked positions.

### Adaptive Broken-Half Recovery
If a griefer loots slots 27–53 and destroys that half of the double chest before staff can investigate:
* The rollback engine detects that only a single chest (27 slots) remains.
* It adaptively redirects items belonging to the destroyed half into remaining empty slots of the surviving chest half.

---

## 📝 Rollback Compensation Audit Trail

Every applied rollback generates its own immutable `ROLLBACK_COMPENSATION` transaction record in the `.clog` binary log:
* **Actor Type:** `ADMIN_COMMAND`
* **Admin Name & UUID:** Recorded permanently for staff accountability.
* **Timestamp & Coordinates:** Exact millisecond and world block position.
* **Compensation Deltas:** Every item quantity added or removed during the rollback is written to the audit log.