# 🗄️ Database Setup

**MappleAuth** supports both **SQLite** and **MySQL (`8.x`)**, powered by **HikariCP** for high-performance, asynchronous connection pooling. All required tables are created automatically on startup by `DatabaseManager`.

---

## ⚖️ SQLite vs. MySQL

| Feature | SQLite *(Default)* | MySQL `8.x` *(Recommended for Networks)* |
| :--- | :--- | :--- |
| **Setup Complexity** | Zero-config (works out of the box) | Requires an external MySQL `8.x` server |
| **Best For** | Standalone / single Paper servers | Multi-server networks, web dashboards, or high-traffic servers |
| **Performance** | Lightweight, local file-based I/O | Scalable, concurrent reads/writes via HikariCP |
| **Cross-Server Sync** | Not supported | Supported (shared database for auth, SJB links, and alt exemptions) |

---

## 📁 Option 1: SQLite (Default)

No additional setup is required. When you start your server for the first time, MappleAuth automatically initializes a local SQLite database inside `/plugins/MappleAuth/` and creates all 6 tables.

---

## 🌐 Option 2: MySQL (`8.x`)

If you are running a larger server or want to share authentication, SJB links, and alt history with external services:

### 1. Create a Database & User
Log in to your MySQL `8.x` server and create a dedicated database and user:

```sql
CREATE DATABASE mappleauth CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'mappleauth_user'@'%' IDENTIFIED BY 'your_strong_password';
GRANT ALL PRIVILEGES ON mappleauth.* TO 'mappleauth_user'@'%';
FLUSH PRIVILEGES;
```

### 2. Update `config.yml`
Open `/plugins/MappleAuth/config.yml`, switch the database type to `MYSQL`, and enter your MySQL host, port (default `3306`), database name, username, and password.

### 3. Restart the Server
Save `config.yml` and **restart your server** so `DatabaseManager` can initialize the HikariCP pool and generate the tables on your MySQL instance.

> [!NOTE]
> While `/mauthadmin reload` supports zero-downtime reloading for configuration values and in-memory caches (`exemptCache`, SJB links, and `reportCache`), **switching database engines or credentials requires a full server restart** to re-initialize the HikariCP connection pool.

---

## 🧩 Automatically Generated Tables

Upon first connection, MappleAuth automatically creates the following 6 tables:

1. `mappleauth_users` — Core player accounts, account types (`OFFICIAL`, `CRACK`, `BEDROCK`), password hashes, Official Lock status, and ToS acceptance.
2. `mappleauth_cache` — L2 Mojang API lookup cache to minimize external API calls.
3. `mappleauth_links` — SJB identity links (`bedrock_xuid` $\leftrightarrow$ `java_uuid`).
4. `mappleauth_tokens` — Temporary 6-digit `/sync` verification tokens (10-minute expiry).
5. `mappleauth_ip_history` — Lightweight, deduplicated IP history (`PRIMARY KEY (uuid, ip)`) for alt detection.
6. `mappleauth_alt_exemptions` — Whitelisted IPv4/IPv6/Player/UUID entries for shared networks.

---

## ➡️ Next Steps

* View the full SQL table definitions in [[Database Schema|Database-Schema]].
* Continue to [[Hybrid Account Architecture|Hybrid-Account-Architecture]] to learn how MappleAuth classifies and protects accounts.