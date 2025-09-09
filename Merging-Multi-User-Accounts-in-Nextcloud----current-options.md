#  Merging Multi-User Accounts in Nextcloud // current options

## Option 1: User Migration App

1. Click on the **profile picture** (top right).
2. Click on **➕ Apps**.
3. Search for **User Migration**.
   - If it's already installed, you're good to go.
   - If it's disabled, enable it from the **Disabled Apps** section.
4. Go to **Settings → Data Migrations**.
5. Click **Export the data**.
6. Go to **Files** and download the exported `.zip` file.
7. Log in to the **new user account**.
8. Go to **Files** and **upload the exported file**.
9. Go to **Settings → Data Migrations**.
10. Click **Import** and select the uploaded file.

---

## Option 2: Transfer Data via Built-in Feature

Alternatively, you can use the built-in **Transfer data** option:

- Go to **Settings → Administration → Users**.
- Click the **3-dot menu** next to the user.
- Select **Transfer data**.
- This will transfer:
  - 📁 Files  
  - 📅 Calendars  
  - 👥 Contacts  

---

> ⚠️ Note: Some app-specific data may not transfer (like tasks, shares, or external storage links). Always test before using in production.
