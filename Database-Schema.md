# 🗄️ Database Schema

**MappleAuth** manages 6 relational tables via `DatabaseManager` using **HikariCP**, supporting both **MySQL (`8.x`)** and **SQLite**.

---

## SQL Table Definitions

```sql
-- 1. Core Accounts & Authentication Status
CREATE TABLE IF NOT EXISTS mappleauth_users (
    uuid VARCHAR(36) NOT NULL PRIMARY KEY,
    username VARCHAR(16) NOT NULL,
    account_type VARCHAR(10) NOT NULL, -- OFFICIAL | CRACK | BEDROCK
    password_hash VARCHAR(255) DEFAULT NULL,
    is_official_locked TINYINT DEFAULT 0,
    bedrock_xuid VARCHAR(32) DEFAULT NULL,
    session_expiry TIMESTAMP NULL DEFAULT NULL,
    first_login TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_ip VARCHAR(45),
    tos_accepted INT DEFAULT 0
);

-- 2. Mojang API Lookup Cache (L2 Cache)
CREATE TABLE IF NOT EXISTS mappleauth_cache (
    username VARCHAR(16) NOT NULL PRIMARY KEY,
    is_premium INT NOT NULL, -- 1 = Official, 0 = Non-Official (kept for backward compatibility)
    mojang_uuid VARCHAR(36),
    cached_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 3. SJB Identity Links (Bedrock XUID <-> Java UUID)
CREATE TABLE IF NOT EXISTS mappleauth_links (
    id INT AUTO_INCREMENT PRIMARY KEY,
    bedrock_xuid VARCHAR(32) NOT NULL UNIQUE,
    bedrock_name VARCHAR(64) NOT NULL,
    java_uuid VARCHAR(36) NOT NULL UNIQUE,
    java_name VARCHAR(16) NOT NULL,
    linked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 4. Temporary 6-Digit Linking Tokens
CREATE TABLE IF NOT EXISTS mappleauth_tokens (
    token VARCHAR(6) NOT NULL PRIMARY KEY,
    bedrock_xuid VARCHAR(32) NOT NULL,
    bedrock_name VARCHAR(64) NOT NULL,
    target_java_name VARCHAR(16) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP NOT NULL
);

-- 5. Lightweight IP History for Alt Detection (No Duplicate Rows)
CREATE TABLE IF NOT EXISTS mappleauth_ip_history (
    uuid VARCHAR(36) NOT NULL,
    ip VARCHAR(45) NOT NULL,
    first_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_seen TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (uuid, ip)
);

-- 6. Alt Detection Exemptions (IPv4 / IPv6 / Player / UUID)
CREATE TABLE IF NOT EXISTS mappleauth_alt_exemptions (
    id INT AUTO_INCREMENT PRIMARY KEY,
    target_type VARCHAR(10) NOT NULL,
    target_value VARCHAR(64) NOT NULL UNIQUE,
    reason VARCHAR(255) DEFAULT 'Whitelisted by admin',
    exempted_by VARCHAR(36) DEFAULT 'CONSOLE',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

> [!NOTE]
> The `is_premium` column name in `mappleauth_cache` is retained strictly for backward database compatibility (`1 = Official`, `0 = Non-Official`). All application-level terminology uses **Official** and **Crack**.