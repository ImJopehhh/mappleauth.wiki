# ⚙️ Configuration Guide

All core settings for **MappleAuth** are managed in `/plugins/MappleAuth/config.yml`. After making changes, apply them seamlessly without restarting the server using `/mauthadmin reload`.

---

## 🔐 Hybrid Auth & Official Name Policy

Control how MappleAuth handles Crack (Offline) players attempting to join with an unclaimed Official Mojang username:

| Setting | Type | Description |
| :--- | :--- | :--- |
| `allow-cracked-on-official-name` | `boolean` | If `false` (**Strict Anti-Spoof**), Crack players are immediately kicked when using any Official Mojang username. If `true`, they are allowed only if the Official account has not been locked/claimed yet. |
| `enable-tos-dialog` | `boolean` | When `allow-cracked-on-official-name` is `true`, displays the **Paper Native Dialog API** Terms of Service prompt warning Crack players of potential data migration/loss if the Official owner claims the name later. |

> [!NOTE]
> Once an Official Microsoft account joins or is manually locked via `/mauthadmin lock <player>`, Crack launchers are **always blocked** from using that username regardless of `allow-cracked-on-official-name`.

---

## 🔄 Synchronization Java-Bedrock (SJB)

Configure cross-platform linking behavior under `settings.bedrock`:

| Setting | Values | Description |
| :--- | :--- | :--- |
| `settings.bedrock.sjb-mode` | `OFFICIAL` / `BOTH` | Controls which Java account types can be linked to Bedrock via `/sync`. |

* **`OFFICIAL`** *(Recommended)*: Only **Official Microsoft** Java accounts can link with Bedrock accounts. Protects player assets and prevents unauthorized linking to Crack accounts.
* **`BOTH`**: Allows both **Official** and **Crack** Java accounts to link with Bedrock. Skips the extra database Official-status check during `/sync` to save I/O reads.

---

## 🛡️ Virtual Limbo & Security

Unauthenticated players are held in a **Virtual Limbo** (damage immune, movement/interaction/chat blocked, exact logout position preserved) until they authenticate.

* **Authentication Timeout:** Default is **60 seconds**. Players who fail to authenticate within this window are kicked to free up server slots and prevent bot idling.

---

## 🕵️ Alt Detection & Exemptions

Configure lightweight multi-account tracking and enforcement:

| Setting | Type | Description |
| :--- | :--- | :--- |
| `strict-mode` | `boolean` | When `true`, enforces `max-concurrent-per-ip` and `max-accounts-per-ip` limits on join. |
| `max-accounts-per-ip` | `integer` | Maximum number of registered accounts allowed per IP address. |
| `max-concurrent-per-ip` | `integer` | Maximum number of simultaneous active sessions allowed from the same network. |
| `alert-staff-on-join` | `boolean` | Sends an instant summary to online staff with `mappleauth.admin.notify` when a player exceeds the alert threshold. |
| `alert-threshold` | `integer` | Minimum number of non-SJB alt accounts required to trigger a staff notification. |

> [!TIP]
> **SJB-Aware Filtering:** Accounts linked via SJB are automatically tagged `[SJB LINKED]` and are **not** counted as alt-account violations. For shared networks (dorms, internet cafes, families), use `/mauthadmin exemptalt add` — exemptions are cached in memory (`0 ms` lookup).

---

## 🎨 UI, Titles & Dialogs (`messages`)

MappleAuth uses **MiniMessage** for all chat, title, and dialog formatting.

### Login Titles (`messages.title`)
Customize the title and subtitle shown upon successful login for each account category:
* **Official:** `<gold><bold>OFFICIAL</bold></gold> <dark_gray>(Mojang Verified)</dark_gray>`
* **Bedrock:** `<green><bold>BEDROCK</bold></green> <dark_gray>(Xbox Live Verified)</dark_gray>`
* **Crack:** `<yellow><bold>CRACK</bold></yellow> <dark_gray>(Offline Mode)</dark_gray>`

### Paper Native Dialog (`messages.dialog`)
Adjust the layout dimensions of the ToS Dialog (`Paper 1.21.6+`):
* `width`: Default `340` (px) — width of the dialog body text.
* `button-width`: Default `290` (px) — width of the **Proceed** and **Disconnect** action buttons.

---

## 🔄 Applying Changes (Zero-Downtime Reload)

Run the following command in-game or from the console after editing `config.yml`:

```text
/mauthadmin reload
```

This reloads `config.yml`, clears `reportCache`, and safely refreshes both the **Alt Exemption cache** and **SJB link cache** without dropping active sessions or emptying caches mid-reload.

---

## ➡️ Next Steps

* Set up SQLite or MySQL in [[Database Setup|Database-Setup]].
* Learn more about account policies in [[Hybrid Account Architecture|Hybrid-Account-Architecture]].