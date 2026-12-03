# ❓ Troubleshooting & FAQ

Find quick answers to common setup issues, SJB questions, and account management scenarios in **MappleAuth**.

---

## 🔧 Troubleshooting

### 1. MappleAuth fails to enable or throws Dialog API errors
* **Cause:** Your server is running an unsupported version or platform.
* **Fix:** Ensure you are running **PaperMC `1.21.6 – 1.21.11`** (or a Paper-based fork), **Java 21+**, and **ProtocolLib `5.4.0+`**. Paper `< 1.21.6`, Spigot/CraftBukkit, and Folia are not supported.

### 2. A Crack player is kicked when trying to join with an Official username
* **Cause:** Either `allow-cracked-on-official-name` is set to `false` (**Strict Anti-Spoof**), or the username is already **Official-Locked** in the database.
* **Fix:**
  * Run `/mauthadmin profile <username>` to check the lock status.
  * If it should not be locked, run `/mauthadmin unlock <username>`.
  * If you want to allow Crack players on unclaimed Official names (with the ToS Dialog), set `allow-cracked-on-official-name: true` and `enable-tos-dialog: true` in `config.yml`, then run `/mauthadmin reload`.

### 3. Bedrock players cannot `/sync` to a Crack Java account
* **Cause:** `settings.bedrock.sjb-mode` is set to `OFFICIAL` (the recommended default), which only permits linking to Official Microsoft Java accounts.
* **Fix:** If you want to allow linking with Crack Java accounts as well, change `settings.bedrock.sjb-mode` to `BOTH` in `config.yml` and run `/mauthadmin reload`.

### 4. A player gets disconnected with "Logged in from Bedrock" or Session Takeover
* **Cause:** This is **expected behavior** (**Anti-Collision & Session Handoff**).
* **Explanation:** When a player linked via SJB logs in from their other platform while already online, MappleAuth cleanly disconnects the old session to prevent entity duplication and inventory conflicts. If a Bedrock SJB handshake is actively in progress (`PendingSjbSession`, 30-second window), simultaneous Java logins are temporarily blocked.

### 5. Families, dorms, or internet cafes are blocked by Alt Detection
* **Cause:** Multiple players sharing the same IP are hitting `max-accounts-per-ip` or `max-concurrent-per-ip` under `strict-mode: true`.
* **Fix:** Whitelist their IP (IPv4/IPv6), username, or UUID using:
  ```text
  /mauthadmin exemptalt add <target>
  ```
  Exemptions are stored in an in-memory cache (`0 ms` lookup) with zero database overhead per login.

---

## 💬 Frequently Asked Questions (FAQ)

### Why doesn't MappleAuth use the word "Premium"?
MappleAuth strictly uses **Official**, **Crack**, and **Bedrock** across all code, UI, and documentation to maintain clear legal and technical distinctions between Mojang/Microsoft-verified accounts, offline-mode launchers, and Xbox Live accounts.

### Do linked Bedrock and Java accounts count as alt accounts?
No. MappleAuth's alt detection is **SJB-Aware**. Linked Java–Bedrock pairs are tagged `[SJB LINKED]` and are excluded from multi-account violations and staff alert thresholds.

### How do I reset a Crack player's forgotten password?
Run `/mauthadmin setpassword <user> <new_password>` in-game or from the console. To completely remove their authentication record instead, use `/mauthadmin unregister <player>`.

### Do I need to restart the server after editing `config.yml`?
No for general settings—run `/mauthadmin reload` for a **zero-downtime reload** of `config.yml`, `reportCache`, SJB links, and Alt Exemptions. However, **switching database engines (SQLite ↔ MySQL) or changing database credentials requires a full server restart**.