# ⚙️ System Flows & Handshake Protocol

This page documents the internal authentication, **SJB** synchronization, and alt-detection pipelines implemented in **MappleAuth v1.0.0** (PaperMC `1.21.6 – 1.21.11`).

---

## 1. Incoming Handshake, Anti-Spoofing & Hybrid Auth

```text
Player connects (ProtocolLib START Packet + Floodgate Handshake)
  │
  ├──► [Bedrock via Floodgate?]
  │      ├── Linked in SJB Cache? ──► Enter Flow 2B (SJB Login & Session Handoff)
  │      └── Unlinked             ──► Bedrock Auto-Login via Xbox Live XUID
  │
  └──► [Java Client]
         ├── Check Pre-Login Lock / Rapid Reconnect Guard
         ├── Is username currently awaited by a Bedrock SJB handshake?
         │      └── Yes ──► Temporary Kick (prevent collision)
         │
         ├── Is username Official-Locked in DB?
         │      ├── Yes & Official Launcher ──► Fast-Path Mojang Encryption & Session Verify
         │      └── Yes & Crack Launcher    ──► KICK (Anti-Spoofing Protection)
         │
         └── Not Locked -> Query Mojang API (+ L2 Cache + PlayerDB Fallback)
                ├── Not registered on Mojang ──► Virtual Limbo (/register or /login)
                └── Registered on Mojang:
                       ├── Official Launcher  ──► Encryption + Verify -> Official Auto-Login + Skin Spoof
                       └── Crack Launcher:
                              ├── allow-cracked-on-official-name: false ──► KICK (Strict Anti-Spoof)
                              └── allow-cracked-on-official-name: true  ──► Virtual Limbo + Paper ToS Dialog
```

---

## 2A. Two-Way SJB Linking (`/sync`)

```text
Player runs /sync <TargetName> (from Bedrock or Java)
  │
  ├── Check settings.bedrock.sjb-mode:
  │     ├── OFFICIAL ──► Must verify target Java account is Official / Official-Locked
  │     └── BOTH     ──► Skip DB Official-status query (saves I/O reads)
  │
  ├── Issue 6-Digit Token (10-minute expiry) in mappleauth_tokens
  │
  └── Player joins from paired platform -> runs /sync <6-Digit-Token>
        ├── Save pair (bedrock_xuid <-> java_uuid) to mappleauth_links + In-Memory Cache
        └── Disconnect unlinked Bedrock session (if online) to reconnect with unified Java profile
```

---

## 2B. SJB Login, Collision Guard & Session Handoff

```text
Bedrock connects with XUID registered in mappleauth_links
  │
  ├── BedrockHandshakeHandler (Floodgate):
  │     ├── If target Java account is online ──► Kick Java session (Logged in from Bedrock)
  │     ├── Transform UUID & username (strip '.' prefix) to Java identity
  │     └── Register PendingSjbSession (30-second escort window)
  │
  ├── ProtocolLib START Packet:
  │     └── Inject target Java username + log [Debug] [SJB]
  │
  ├── AsyncPlayerPreLoginEvent & PlayerJoinEvent (SJB Guard):
  │     ├── Reject Java login if Bedrock is still inside PendingSjbSession
  │     ├── Validate Floodgate engine + UUID match + username match
  │     └── Enter server as Java identity + SJB Welcome UI
  │
  └── Java Takeover (After Bedrock has fully joined):
        └── If player logs in from Java, safely disconnect Bedrock session (Session Takeover)
```

---

## 3. Lightweight Alt Detection & Zero-Downtime Reload

```text
PlayerJoinEvent -> AltDetectionService.trackJoin(player, ip)
  │
  ├── 1. Update onlineIpMap (ConcurrentHashMap<IP, Set<UUID>>)
  ├── 2. Async upsert into mappleauth_ip_history (PK: uuid, ip)
  ├── 3. Check Exemption:
  │       ├── exemptionsLoaded == true  ──► Synchronous lookup in exemptCache (0 ms, 0 DB reads)
  │       └── exemptionsLoaded == false ──► Startup fallback via altRepository.isExempt(...)
  │
  └── 4. If not exempt:
          ├── strict-mode: true         ──► Enforce max-concurrent-per-ip & max-accounts-per-ip
          └── alert-staff-on-join: true ──► Count non-SJB alts; if >= alert-threshold, broadcast to mappleauth.admin.notify
```

* **Zero-Downtime Reload (`/mauthadmin reload`):** Reloads `config.yml`, clears `reportCache`, and refreshes `exemptCache` and `BedrockSyncService` link caches using `retainAll` + `putAll`/`addAll` so caches are never momentarily empty during a reload.