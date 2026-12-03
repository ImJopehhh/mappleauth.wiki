# 🎨 UI & Messages Customization

**MappleAuth** uses **MiniMessage** for all chat output, login titles, and **Paper Native Dialog API** prompts. All visual settings can be customized in `/plugins/MappleAuth/config.yml` and applied live via `/mauthadmin reload`.

---

## 🌈 Default MiniMessage Palette

MappleAuth adopts a warm, clean color palette managed centrally by `ChatUI`:

| Element | MiniMessage / Hex |
| :--- | :--- |
| **Brand Accent** | `<gradient:#f5af19:#e17055><b>MAPPLEAUTH</b></gradient>` |
| **Success / Online / Bedrock** | `#2ed573` / `<green>` |
| **Warning / Chevron / Official** | `#ffa502` / `<gold>` |
| **Error / Danger / Violation** | `#ff4757` / `<red>` |
| **Info / SJB Accent** | `#00c6ff` / `<aqua>` |
| **Standard Divider** | `<dark_gray><st>----------------------------------------</st></dark_gray>` |

---

## 🏷️ Login Titles & Status Badges (`messages.title`)

When a player successfully authenticates, MappleAuth automatically displays a title and subtitle indicating their account status:

* **Official:**
  ```text
  <gold><bold>OFFICIAL</bold></gold> <dark_gray>(Mojang Verified)</dark_gray>
  ```
* **Bedrock:**
  ```text
  <green><bold>BEDROCK</bold></green> <dark_gray>(Xbox Live Verified)</dark_gray>
  ```
* **Crack:**
  ```text
  <yellow><bold>CRACK</bold></yellow> <dark_gray>(Offline Mode)</dark_gray>
  ```

---

## 🪟 Paper Native ToS Dialog (`messages.dialog`)

For Crack players joining with an unclaimed Official username (when `allow-cracked-on-official-name: true` and `enable-tos-dialog: true` on **Paper `1.21.6+`**), you can adjust the dialog dimensions in `config.yml`:

| Setting | Default | Description |
| :--- | :--- | :--- |
| `width` | `340` *(px)* | Width of the dialog body text area (`DialogBody.plainMessage`). |
| `button-width` | `290` *(px)* | Width of the **Proceed** (`✔ I Understand & Proceed`) and **Disconnect** (`✕ Disconnect from Server`) action buttons. |

> [!TIP]
> Keep `width` and `button-width` balanced so text wraps cleanly across different GUI scales. The dialog is non-dismissible (`canCloseWithEscape: false`) and requires players to tick the `tos_agreement` checkbox before proceeding.

---

## 🔄 Applying Visual Changes

After editing any messages or dimensions in `config.yml`, run:

```text
/mauthadmin reload
```

---

## ➡️ Next Steps

* Check out [[Troubleshooting & FAQ|Troubleshooting-and-FAQ]] for common solutions.
* Developers can read the full `ChatUI` formatting rules in [[UI Design Standards|UI-Design-Standards]].