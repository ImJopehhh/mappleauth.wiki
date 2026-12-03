# 🪪 Hybrid Account Architecture

**MappleAuth** separates all incoming players into three distinct, independent identity categories. This allows **Official**, **Crack**, and **Bedrock** players to coexist on the same server without identity spoofing or data conflicts.

> [!NOTE]
> **Terminology Standard:** MappleAuth **never uses the term "Premium"**. All internal logic, documentation, and in-game UI strictly use **Official**, **Crack**, and **Bedrock** for legal and technical clarity.

---

## 🧩 Account Classifications

| Account Type | Platform / Auth Source | Login Experience | Status Badge |
| :--- | :--- | :--- | :--- |
| **Official** | Java Edition (Mojang / Microsoft Verified) | **Seamless Auto-Login** via Fast-Path Mojang encryption & session verification (no password required). | `OFFICIAL (Mojang Verified)` |
| **Crack** | Java Edition (Offline / Third-Party Launcher) | Placed in **Virtual Limbo**; requires encrypted password authentication (`/register` & `/login`). | `CRACK (Offline Mode)` |
| **Bedrock** | Bedrock Edition (Xbox Live via Floodgate) | Built-in **Auto-Login** using verified Xbox Live **XUID** (or seamlessly merges via SJB). | `BEDROCK (Xbox Live Verified)` |

---

## 🛡️ Official Name Lock (Anti-Spoofing Protection)

Official Microsoft accounts hold absolute ownership protection over their usernames:

1. **Mojang Verification & Caching:** When an unrecognized Java username connects, MappleAuth queries the Mojang API using an **L2 Database Cache** (`mappleauth_cache`) with a **PlayerDB fallback** to prevent rate-limiting.
2. **Automatic & Manual Locking:** Once an Official account is verified and locked (or manually locked by staff via `/mauthadmin lock <player>`), the username is marked as `is_official_locked` in the database.
3. **Spoofing Block:** Any Crack/Offline launcher attempting to join with an **Official-Locked** username is immediately **kicked** during the handshake phase.

---

## 📜 Unclaimed Official Names & Paper Native ToS Dialog

When a Crack player attempts to join using a valid Mojang username that has **not** yet been claimed or locked on your server, behavior depends on `config.yml`:

* **Strict Anti-Spoof (`allow-cracked-on-official-name: false`)**
  * The Crack player is immediately kicked and asked to use a different username.
* **Conditional Tolerance (`allow-cracked-on-official-name: true`)**
  * The player is placed in **Virtual Limbo**.
  * If `enable-tos-dialog: true` (requires **Paper `1.21.6+`**), MappleAuth opens a **Paper Native Dialog API** Terms of Service prompt (`AuthDialogRenderer`).

### How the Native ToS Dialog Works
* **Non-Dismissible (`canCloseWithEscape: false`):** Players cannot press `ESC` to bypass the agreement.
* **Risk Disclosure:** Clearly informs the player of their **CRACKED** status and warns of potential data migration or loss if the rightful Official owner claims the username in the future.
* **Mandatory Checkbox (`tos_agreement`):** Unchecked by default (`initial: false`).
* **Action Buttons:**
  * **`✔ I Understand & Proceed`:** Validates that the checkbox is ticked, records `tos_accepted = 1` in `mappleauth_users`, and unlocks `/register` or `/login`. If unticked, the dialog reappears with a warning sound.
  * **`✕ Disconnect from Server`:** Safely disconnects the player with a recommendation to change their launcher username.

---

## 🛠️ Staff Management

Administrators can manually manage Official lock statuses at any time:

```text
/mauthadmin lock <player>      # Manually lock a username as Official-only
/mauthadmin unlock <player>    # Release Official lock protection on a username
/mauthadmin profile <user|uuid> # Inspect account type, lock status, and Bedrock XUID
```

---

## ➡️ Next Steps

* Learn how Bedrock players merge into Java profiles in [[Synchronization Java-Bedrock (SJB)|Synchronization-Java-Bedrock]].
* See the full technical handshake flow in [[System Flows & Handshake|System-Flows]].