# 🍁 MappleAuth Wiki

Welcome to the official documentation for **MappleAuth** — a modern **Hybrid Authentication** and **Synchronization Java-Bedrock (SJB)** plugin for PaperMC Minecraft servers.

MappleAuth is designed to unite **Official (Microsoft)**, **Crack (Offline)**, and **Bedrock (Xbox Live)** players within a single, secure, lightweight, and conflict-free ecosystem.

> [!NOTE]
> **Terminology Standard:** MappleAuth **does not use the term "Premium"**. All documentation and in-game messages strictly use **Official**, **Crack**, and **Bedrock** to maintain legal and technical clarity.

---

## ✨ Key Features

* **Hybrid Account Architecture**
  * **Official (Mojang Verified):** Fast-path encryption with *Seamless Auto-Login* (no manual password required) and *Official Name Lock* (Anti-Spoofing Protection).
  * **Crack (Offline Mode):** Encrypted password protection featuring the **Paper Native Dialog API** for Terms of Service (ToS) agreement on unclaimed Official usernames.
  * **Bedrock (Xbox Live Verified):** Built-in auto-login via Floodgate using Xbox Live XUID.
* **Synchronization Java-Bedrock (SJB)**
  * One shared profile (inventory, ranks, economy, and progression) across both platforms.
  * Two-way account linking via `/sync` using a **6-Digit Secure Token** (valid for 10 minutes), supporting `OFFICIAL` and `BOTH` modes with *Anti-Collision & Session Handoff*.
* **Virtual Limbo & Security**
  * Safe isolation zone prior to authentication (damage immunity, blocked interactions/chat, precise position restoration, and a 60-second authentication timeout).
* **Lightweight Alt Detection & Exemptions**
  * **SJB-Aware** multi-account detection (linked SJB pairs are labeled `[SJB LINKED]` and excluded from violations), instant staff notifications, and an *in-memory cached* exemption system (`0 ms` lookup) for shared networks.
* **Modern UI & Flexible Storage**
  * Clean **MiniMessage** formatting, **SQLite** & **MySQL 8.x** (HikariCP) support, and *zero-downtime reload* via `/mauthadmin reload`.

---

## 📋 Compatibility & Requirements

| Component | Minimum / Supported Requirement |
| :--- | :--- |
| **Server Engine** | **PaperMC `1.21.6 – 1.21.11`** (or Paper-based forks) |
| **Java** | **Java 21+** |
| **Required Dependency** | **ProtocolLib `5.4.0+`** |
| **Optional Dependency** | **Floodgate** (required for Bedrock & SJB features) |
| **Database** | **SQLite** (built-in) or **MySQL 8.x** |

> [!WARNING]
> **Unsupported Platforms:**
> * **Paper `< 1.21.6`:** Not supported due to the **Paper Native Dialog API** requirement.
> * **Spigot / CraftBukkit:** Not supported (requires Paper API).
> * **Folia:** Not yet supported (currently uses `BukkitScheduler`).

---

## 🧭 Quick Navigation

* **Just getting started?** Read [[Installation & Requirements|Installation-and-Requirements]] and proceed to [[Configuration Guide|Configuration-Guide]].
* **Want to learn how SJB works?** Check out [[Synchronization Java-Bedrock (SJB)|Synchronization-Java-Bedrock]].
* **Looking for staff commands?** See [[Commands & Permissions|Commands-and-Permissions]].
* **Developer or contributor?** Explore [[System Flows & Handshake|System-Flows]] and [[Database Schema|Database-Schema]].

---

## 📄 License

MappleAuth is licensed under the **GNU General Public License v2.0 (GPL-2.0)**.