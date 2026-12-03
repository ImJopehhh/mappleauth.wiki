# 🛡️ Commands & Permissions

This page lists all player and staff commands available in **MappleAuth**, along with key permissions.

---

## 🎮 Player Commands

| Command | Description |
| :--- | :--- |
| `/register <password> <confirm>` | Registers a new **Crack (Offline)** account while in Virtual Limbo. |
| `/login <password>` | Authenticates an existing **Crack (Offline)** account to exit Virtual Limbo. |
| `/sync <TargetName>` | Initiates a two-way **SJB** link from either Java or Bedrock, generating a 6-digit token (valid for 10 minutes). |
| `/sync <6-digit-token>` | Confirms an active SJB link request from the paired platform. |
| `/mauth profile` | Displays your current MappleAuth account profile and status. |

> [!NOTE]
> While inside **Virtual Limbo**, public chat and general commands are blocked. Only authentication commands are permitted until login succeeds.

---

## 👑 Staff & Admin Commands (`/mauthadmin`)

| Command | Function & Operational Target |
| :--- | :--- |
| `/mauthadmin profile <user\|uuid>` | Inspects a player's profile details, account type, Official Lock status, and linked Bedrock XUID. |
| `/mauthadmin alts <player>` | Runs a deep scan of all accounts associated with a player's network. |
| `/mauthadmin checkip <ip>` | Performs a forensic audit of all accounts ever recorded from a specific IP address. |
| `/mauthadmin exemptalt <add\|rem\|list>` | Manages official alt-detection exemptions (UUID, username, IPv4, or IPv6) for shared networks/families. |
| `/mauthadmin lock <player>` | Manually locks a username as **Official-Only** (blocks Crack launchers). |
| `/mauthadmin unlock <player>` | Releases Official Lock protection on a username. |
| `/mauthadmin forcelink <user> <xuid>` | Administratively links a Bedrock XUID to a Java account without requiring a 6-digit token. |
| `/mauthadmin unlink <player>` | Removes an existing SJB synchronization link from an account. |
| `/mauthadmin setpassword <user> <pass>` | Performs an emergency password reset for a Crack player's account. |
| `/mauthadmin unregister <player>` | Deletes a player's authentication record from the server database. |
| `/mauthadmin reload` | Reloads `config.yml`, clears `reportCache`, and refreshes SJB & Alt Exemption caches with **zero downtime**. |

---

## 🔑 Permissions

| Permission Node | Description |
| :--- | :--- |
| `mappleauth.admin.notify` | Receives instant in-game staff alerts when a joining player's non-SJB alt count meets or exceeds `alert-threshold`. |

*(Admin commands under `/mauthadmin` are restricted to server operators / staff with administrative permissions.)*

---

## ➡️ Next Steps

* Customize chat colors, titles, and dialogs in [[UI & Messages Customization|UI-and-Messages-Customization]].
* Need help fixing an issue? Check [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]].