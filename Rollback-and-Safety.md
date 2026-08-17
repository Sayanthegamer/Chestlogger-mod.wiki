# ⏪ Rollback System & Safety Architecture

ChestLogger features a non-destructive, transaction-based compensation rollback engine designed to undo thefts and griefing without corrupting or deleting legitimate items.

---

## 🛡️ Core Safety Principles

### 1. Two-Step Ephemeral Confirmation Tokens
Rollbacks never modify container contents immediately upon executing the command. 

1. When an admin runs `/chestlog rollback <X> <Y> <Z> <seconds>`, the engine simulates the rollback in virtual memory.
2. It calculates the exact item inverse deltas and counts any potential conflicts (e.g. if the chest is full).
3. The engine outputs a summary and a temporary 6-character confirmation token (e.g., `#E4F1B0`) that expires after 60 seconds.
4. The admin must explicitly run `/chestlog rollback ... confirm <token>` to apply changes to the live world.

---

### 2. Zero-Overwrite Item Protection
Unlike naive rollback systems that force item counts and wipe out newer legitimate items:

* **Stack Merging**: If an item needs to be returned and the chest already has a matching partial stack, the engine merges the items up to the maximum stack limit (64).
* **Empty Slot Relocation**: If the original target slot is occupied by an unrelated item, the engine automatically finds the next available empty slot in the container.
* **Conflict Flagging**: If the container is 100% full with zero empty space, the engine **refuses to delete or overwrite** existing items. It logs a conflict and reports it to the administrator.

---

## 👥 Double Chest (54-Slot) Support

ChestLogger natively indexes linked double chests across both block coordinates (Left Half and Right Half).

### Dual-Block Spatial Indexing
* When players interact with a 54-slot double chest, the transaction is indexed under **both physical block coordinates**.
* Inspecting or rolling back *either* block position will retrieve and process the complete 54-slot history.

### Adaptive Broken-Half Recovery
If a griefer steals items from slots 27–53 and breaks that half of the double chest before an admin investigates:
* The rollback engine detects that only a single chest (27 slots) remains.
* It adaptively redirects and restores items from the missing half into free slots within the surviving container half.

---

## 📝 Audit Logging for Rollbacks
Every applied rollback generates its own immutable `ROLLBACK_COMPENSATION` transaction record in the `.clog` storage file, recording:
* The Admin's UUID and Name
* Exact timestamp of the rollback execution
* List of all restored slot deltas and metadata hashes