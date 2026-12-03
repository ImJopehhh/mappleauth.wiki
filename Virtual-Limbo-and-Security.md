# 🛡️ Virtual Limbo & Security

Before a player completes authentication (via Official auto-login, Bedrock auto-login, or `/login` & `/register` for Crack accounts), **MappleAuth** isolates them inside a secure **Virtual Limbo** environment.

---

## 🔒 Virtual Limbo Protections

While a player is in Virtual Limbo (`AuthLimboManager` & `AuthLimboListener`), the following restrictions are strictly enforced:

| Protection Layer | Behavior |
| :--- | :--- |
| **Damage Immunity** | Players cannot receive damage from mobs, players, or the environment—nor can they deal damage to any entity. |
| **Interaction Freeze** | Free movement, opening chests/containers, dropping items, and interacting with world blocks are completely blocked. |
| **Communication Isolation** | Public chat is disabled; only designated authentication commands (`/login`, `/register`) are permitted. |
| **Position Exploit Prevention** | The player's exact logout coordinates are preserved and restored only after authentication succeeds. |

---

## ⏱️ Authentication Timeout Protection

To conserve server slots and prevent bot idling:

* Every unauthenticated session has a **60-second timeout** window.
* If the player does not complete `/login`, `/register`, or the required ToS dialog before the timer expires, the server politely disconnects (**kicks**) them.

---

## 🧱 Additional Handshake & Account Security

Beyond Virtual Limbo, MappleAuth enforces multiple layers of protection during the connection lifecycle:

* **Pre-Login Lock & Rapid Reconnect Guard:** Prevents race conditions and connection-flooding exploits during the Java handshake phase.
* **Encrypted Password Storage:** All Crack account passwords are stored using one-way cryptographic hashing—never in plain text.
* **Non-Dismissible ToS Dialog:** When `enable-tos-dialog` is active for Crack players on unclaimed Official names, `canCloseWithEscape(false)` prevents bypassing the Paper Native Dialog without making an explicit choice.
* **Anti-Spoofing Name Lock:** Official-Locked usernames cannot be accessed by Crack launchers under any circumstances.

---

## ➡️ Next Steps

* Learn how MappleAuth tracks multi-accounts in [[Alt Detection & Exemptions|Alt-Detection-and-Exemptions]].
* Review staff security commands in [[Commands & Permissions|Commands-and-Permissions]].