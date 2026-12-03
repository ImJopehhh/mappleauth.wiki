# 🎨 UI Design Standards & Contributing

All in-game chat and console output in **MappleAuth** is centralized through `ChatUI.java` to ensure visual consistency across Java and Bedrock clients. Contributors submitting Pull Requests should follow these standards.

---

## 1. Typography & Proportional Font Rules

* **No Manual Space Padding Before Colons (`:`):**
  * Colons must attach directly to the label (`  <color:#ffa502>»</color> <gray>Label:</gray> value`) so alignment stays clean on both Java and Bedrock proportional fonts.
* **Standard Chevron (`»`):**
  * Use `»` colored with `#ffa502` for list items (`sendItem`), and semantic status colors for feedback methods (`sendSuccess`, `sendError`, `sendWarning`, `sendInfo`).
* **Standard Panel Divider:**
  * Use `<dark_gray><st>----------------------------------------</st></dark_gray>` as the header and footer boundary for information panels (`/mauth profile`, `/mauthadmin`, `/sync`).

---

## 2. Official Color Palette (MiniMessage)

| Role | Color / Tag |
| :--- | :--- |
| **Brand Accent** | `<gradient:#f5af19:#e17055><b>MAPPLEAUTH</b></gradient>` |
| **Success / Online / Bedrock** | `#2ed573` / `<green>` |
| **Warning / Chevron / Official** | `#ffa502` / `<gold>` |
| **Error / Danger / Violation** | `#ff4757` / `<red>` |
| **Info / SJB Accent** | `#00c6ff` / `<aqua>` |

---

## 3. Paper Native Dialog API (`AuthDialogRenderer`)

For Crack players joining on unclaimed Official usernames (`Paper 1.21.6+`):

* **API Packages:** `io.papermc.paper.dialog.Dialog` & `io.papermc.paper.registry.data.dialog.*`
* **Default Dimensions (`messages.dialog`):**
  * Body text width (`width`): **`340px`**
  * Action button width (`button-width`): **`290px`**
* **Required Components:**
  1. `DialogBody.plainMessage(...)`: Explains **CRACKED** status and potential data-loss risks.
  2. `DialogInput.bool("tos_agreement", ...)`: Agreement checkbox (`initial(false)`).
  3. **2 `ActionButton` entries** (`DialogType.multiAction`):
     * **Proceed (`✔ I Understand & Proceed`):** Validates checkbox; records `tos_accepted = 1` in DB if checked, or re-opens the dialog with a warning sound if unchecked.
     * **Disconnect (`✕ Disconnect from Server`):** Disconnects the player with a recommendation to change their launcher username.
  4. `canCloseWithEscape(false)`: Prevents bypassing the dialog with `ESC`.

---

## 4. License

All contributions to **MappleAuth** are subject to the **GNU General Public License v2.0 (GPL-2.0)**.