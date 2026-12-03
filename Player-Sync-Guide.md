# 🔗 Account Linking Guide (`/sync`)

With **Synchronization Java-Bedrock (SJB)**, you can link your **Bedrock Edition** account to your **Java Edition** account—sharing one inventory, rank, economy balance, and progression across both platforms.

---

## 🔄 How to Link Your Accounts

You can start the linking process from **either** Bedrock or Java Edition. Your verification token is a **6-digit code** that remains valid for **10 minutes**.

### Method 1: Starting from Bedrock Edition
1. Join the server on **Bedrock Edition** and run:
   ```text
   /sync <JavaUsername>
   ```
2. Write down the **6-digit token** shown in chat.
3. Join the server on **Java Edition** and confirm the link:
   ```text
   /sync <6-digit-token>
   ```

### Method 2: Starting from Java Edition
1. Join the server on **Java Edition** and run:
   ```text
   /sync <BedrockGamertag>
   ```
2. Write down the **6-digit token** shown in chat.
3. Join the server on **Bedrock Edition** and confirm the link:
   ```text
   /sync <6-digit-token>
   ```

> [!NOTE]
> Depending on the server's `sjb-mode` policy, linking may only be allowed for **Official (Microsoft)** Java accounts. If your link is rejected on a Crack account, contact a server administrator.

---

## 🔄 Switching Platforms (Session Handoff)

Once your accounts are linked:
* Whenever you join from **Bedrock Edition**, you will automatically appear and play as your **Java identity**.
* If you are already online on Java and log in from Bedrock (or vice versa), the server will safely disconnect your old session (**Session Handoff**) so your inventory and data never collide.
* Your linked Bedrock and Java accounts are automatically recognized as **`[SJB LINKED]`** and will not trigger multi-account penalties.

---

## ❓ Need Help?

* Need to unlink your account or having trouble with your token? Contact a staff member on the server.