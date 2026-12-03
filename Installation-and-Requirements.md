# 🚀 Installation & Requirements

This guide covers the system requirements and step-by-step instructions to install **MappleAuth** on your PaperMC server.

---

## 📋 System Requirements

Before installing MappleAuth, ensure your server environment meets the following requirements:

| Component | Requirement | Notes |
| :--- | :--- | :--- |
| **Server Engine** | **PaperMC `1.21.6 – 1.21.11`** | Paper or Paper-based forks (e.g., Purpur). |
| **Java Runtime** | **Java 21+** | Required by modern PaperMC and MappleAuth. |
| **ProtocolLib** | **v5.4.0+** *(Required)* | Handles low-level login packets and Official encryption. |
| **Floodgate** | **Latest** *(Optional)* | Required only if you want Bedrock auto-login and SJB linking. |
| **Database** | **SQLite** or **MySQL 8.x** | Powered by HikariCP. SQLite works out of the box. |

> [!WARNING]
> **Unsupported Platforms:**
> * **Paper `< 1.21.6`:** Not supported. MappleAuth relies on the **Paper Native Dialog API** introduced in `1.21.6`.
> * **Spigot / CraftBukkit:** Not supported (requires Paper API).
> * **Folia:** Not yet supported (task scheduling currently uses `BukkitScheduler`).

---

## 📦 Step-by-Step Installation

### 1. Download Required Files
1. Download the latest **MappleAuth** `.jar` from the [Releases](../../releases) page.
2. Download **ProtocolLib `5.4.0+`** from its official repository or distribution page.
3. *(Optional)* If your server supports Bedrock Edition, ensure **GeyserMC** and **Floodgate** are also downloaded.

### 2. Install Plugins
Place `MappleAuth.jar`, `ProtocolLib.jar` (and `Floodgate` if applicable) into your server's `/plugins/` directory.

### 3. Configure `server.properties`
Because MappleAuth manages **Hybrid Authentication** (allowing both Official Microsoft and Crack/Offline players to join simultaneously), your server must allow offline handshakes while MappleAuth handles Official Mojang encryption via ProtocolLib:

```properties
online-mode=false

```

> [!IMPORTANT]
> Do **not** leave your server unprotected in `online-mode=false` without MappleAuth active. Always verify in the console that MappleAuth loaded without errors before opening the server to players.

### 4. Start & Generate Configuration

1. Start (or restart) your server.
2. MappleAuth will automatically generate the `/plugins/MappleAuth/` folder containing `config.yml` and initialize the default **SQLite** database.
3. Check your server console to confirm MappleAuth and ProtocolLib hooked successfully.

### 5. Apply Configuration Changes

After editing `config.yml`, you do not need to restart the entire server. Simply run:

```text
/mauthadmin reload

```

This performs a **zero-downtime reload**, refreshing `config.yml`, the SJB link cache, and the Alt Exemption cache seamlessly.

---

## 📱 Bedrock & SJB Setup (Optional)

If you plan to use **Synchronization Java-Bedrock (SJB)**:

1. Ensure **Floodgate** is installed and working properly on your server.
2. In `config.yml`, choose your preferred `settings.bedrock.sjb-mode`:
* **`OFFICIAL`** *(Recommended)*: Only Official Java accounts can be linked with Bedrock accounts.
* **`BOTH`**: Both Official and Crack Java accounts can be linked with Bedrock accounts.


3. Run `/mauthadmin reload` to apply changes.

---

## ➡️ Next Steps

* Configure security, Limbo, and SJB policies in [[Configuration Guide|Configuration-Guide]].
* Switching to MySQL? Follow the [[Database Setup|Database-Setup]] guide.