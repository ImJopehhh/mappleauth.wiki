# 🎮 Login & Register Guide

Welcome to the server! **MappleAuth** automatically detects your Minecraft account type and guides you through the right login process.

---

## 🪪 How Login Works for Your Account

| Account Type | What Happens When You Join |
| :--- | :--- |
| **Official (Java — Microsoft)** | **Seamless Auto-Login.** You are logged in automatically with no password required. |
| **Bedrock (Xbox Live)** | **Automatic Login.** You are logged in automatically via your Xbox Live account. |
| **Crack (Java — Offline)** | You will spawn in a safe **Virtual Limbo** until you register or log in with a password. |

---

## 🔐 Instructions for Crack (Offline) Players

While in **Virtual Limbo**, you are completely safe (immune to damage), and movement, chat, and item interactions are temporarily paused until you authenticate.

> [!IMPORTANT]
> You have **60 seconds** to complete your login or registration before being automatically disconnected.

### First Time Joining (Register)
Type the following command in chat, replacing `<password>` with a strong password you will remember:

```text
/register <password> <password>
```

### Returning Players (Login)
Type the following command in chat using the password you registered with:

```text
/login <password>
```

---

## 📜 Notice for Unclaimed Official Usernames

If you join on a **Crack** launcher using a username that belongs to an unclaimed **Official** Mojang account, a **Terms of Service (ToS) Dialog** may appear on your screen:

1. Read the notice regarding potential data migration if the rightful Official owner claims the username in the future.
2. Tick the agreement checkbox.
3. Click **`✔ I Understand & Proceed`** to continue to `/register` or `/login`, or click **`✕ Disconnect from Server`** to change your launcher username.

---

## ℹ️ Checking Your Profile

Once logged in, you can view your account status anytime by running:

```text
/mauth profile
```

---

## ➡️ Next Steps

* Play on both Java and Bedrock? Learn how to merge your accounts in [[Account Linking Guide (/sync)|Player-Sync-Guide]].