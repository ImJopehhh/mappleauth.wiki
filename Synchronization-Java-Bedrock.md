# 🔄 Synchronization Java-Bedrock (SJB)

**Synchronization Java-Bedrock (SJB)** is MappleAuth's cross-platform identity subsystem that merges a player's **Bedrock Edition** account directly into their **Java Edition** profile.

---

## ✨ Core Concept

* **One Data, Two Platforms:** Inventory, ranks, economy, class progression, and gameplay statistics are shared seamlessly between Java and Bedrock.
* **Unified Identity:** When a linked Bedrock player connects via Floodgate, MappleAuth automatically transforms their UUID and username (removing the Bedrock prefix) so they appear and play as their exact Java identity.
* **SJB-Aware Alt Detection:** Linked Java–Bedrock pairs are automatically labeled `[SJB LINKED]` and are **not** counted as alt-account violations.

> [!NOTE]
> **Requirement:** SJB requires **Floodgate** to be installed and configured on your server.

---

## 🔗 Two-Way Linking Workflow (`/sync`)

Players can initiate account linking from **either** Java or Bedrock Edition using a **6-Digit Secure Token** (valid for **10 minutes**):

### Option A: Initiating from Bedrock Edition
1. Join the server on **Bedrock Edition** and run:
   ```text
   /sync <JavaUsername>
   ```
2. MappleAuth generates a **6-digit token** (stored in `mappleauth_tokens`).
3. Join the server on **Java Edition** and confirm the link:
   ```text
   /sync <6-digit-token>
   ```

### Option B: Initiating from Java Edition
1. Join the server on **Java Edition** and run:
   ```text
   /sync <BedrockGamertag>
   ```
2. MappleAuth generates a **6-digit token**.
3. Join the server on **Bedrock Edition** and confirm the link:
   ```text
   /sync <6-digit-token>
   ```

Once confirmed, the `(bedrock_xuid ↔ java_uuid)` pair is saved to `mappleauth_links` and loaded into the **in-memory cache**. If an unlinked Bedrock session is currently online, it is safely disconnected so the player can reconnect with their unified Java profile.

---

## ⚙️ SJB Policy Modes (`sjb-mode`)

Configure which Java accounts are permitted to link with Bedrock in `config.yml` under `settings.bedrock.sjb-mode`:

| Mode | Allowed Java Accounts | Best For |
| :--- | :--- | :--- |
| **`OFFICIAL`** *(Recommended)* | **Official Microsoft** accounts only | Maximum security; guarantees asset integrity and prevents unauthorized Bedrock accounts from hijacking Crack accounts. |
| **`BOTH`** | Both **Official** and **Crack** accounts | Full flexibility; skips the extra database Official-status query during `/sync` to save server I/O reads. |

---

## 🛡️ Anti-Collision & Session Handoff

MappleAuth actively prevents duplicate entities, inventory corruption, and race conditions when switching platforms:

* **Seamless Session Handoff:**
  * If a player is online on **Java** and logs in from **Bedrock**, the Java session is cleanly kicked (`Logged in from Bedrock`).
  * If a player is online on **Bedrock** and logs in from **Java**, the Bedrock session is safely disconnected (**Session Takeover**).
* **Pending SJB Escort (`PendingSjbSession`):** During a Bedrock SJB handshake, MappleAuth registers a **30-second escort window** that blocks simultaneous Java logins and strictly validates the Floodgate engine, UUID, and username before allowing full entry.

---

## 🛠️ Staff Commands

Administrators can manually link or unlink accounts without waiting for player tokens:

```text
/mauthadmin forcelink <user> <xuid>   # Administratively link a Bedrock XUID to a Java user
/mauthadmin unlink <player>           # Remove an existing SJB link from an account
```

---

## ➡️ Next Steps

* Learn how unauthenticated players are protected in [[Virtual Limbo & Security|Virtual-Limbo-and-Security]].
* Inspect the low-level SJB handshake diagram in [[System Flows & Handshake|System-Flows]].