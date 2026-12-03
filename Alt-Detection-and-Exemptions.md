# 🕵️ Alt Detection & Exemptions

**MappleAuth** includes a lightweight, **SJB-Aware** multi-account detection and forensic audit system designed to prevent bot swarms, reward farming, and ban evasion without impacting server TPS.

---

## ⚙️ Multi-Account Enforcement Policies

Configure how MappleAuth limits and monitors accounts sharing the same network in `config.yml`:

| Policy | Setting | Description |
| :--- | :--- | :--- |
| **Strict Enforcement** | `strict-mode` | When enabled (`true`), actively blocks logins that exceed configured IP thresholds (Official accounts can be exempted if configured). |
| **Registered Account Limit** | `max-accounts-per-ip` | Maximum number of distinct accounts allowed to be associated with a single IP address. |
| **Concurrent Session Limit** | `max-concurrent-per-ip` | Maximum number of simultaneous online sessions allowed from the same network (`onlineIpMap`). |
| **Staff Alerts** | `alert-staff-on-join` & `alert-threshold` | Automatically broadcasts an alert summary to online staff with `mappleauth.admin.notify` when a joining player's non-SJB alt count meets or exceeds the threshold. |

---

## 🔗 SJB-Aware Filtering

MappleAuth intelligently distinguishes between suspicious alt accounts and legitimate cross-platform players:

* Accounts linked via **Synchronization Java-Bedrock (SJB)** are automatically tagged as **`[SJB LINKED]`**.
* Linked SJB pairs are **excluded** from multi-account violation counts and staff alert thresholds.

---

## ⚡ Lightweight Tracking & In-Memory Exemptions

### Deduplicated IP History
Every login asynchronously upserts `(uuid, ip)` into `mappleauth_ip_history` using a composite primary key (`PRIMARY KEY (uuid, ip)`). This prevents row duplication and keeps database read/write overhead minimal.

### Zero-Latency Exemption Cache (`0 ms` Lookup)
For shared networks such as **families, dormitories, or internet cafes**, administrators can whitelist specific targets (**UUID**, **Username**, **IPv4**, or **IPv6**):

* **In-Memory Cache (`exemptCache`):** Once loaded at startup (`exemptionsLoaded == true`), exemption checks run synchronously in memory (`0 ms` lookup, `0` database reads per login).
* **Safe Startup Fallback:** If a player joins before the cache finishes initializing, MappleAuth falls back safely to `altRepository.isExempt(...)`.
* **Zero-Downtime Refresh:** Running `/mauthadmin reload` refreshes `exemptCache` cleanly without emptying it mid-reload.

---

## 🛠️ Staff Audit & Exemption Commands

| Command | Description |
| :--- | :--- |
| `/mauthadmin alts <player>` | Run a deep scan of all accounts associated with a player's network. |
| `/mauthadmin checkip <ip>` | Perform a forensic audit of every account ever recorded from a specific IP address. |
| `/mauthadmin exemptalt <add\|rem\|list>` | Add, remove, or list official alt-detection exemptions (UUID, username, IPv4, or IPv6). |
| `/mauthadmin reload` | Reload `config.yml`, clear `reportCache`, and refresh the Alt Exemption cache with zero downtime. |

---

## ➡️ Next Steps

* View the full list of player and staff commands in [[Commands & Permissions|Commands-and-Permissions]].
* Inspect the technical tracking flow in [[System Flows & Handshake|System-Flows]].