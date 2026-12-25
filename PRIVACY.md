# Privacy Policy — Lekha-Setu

**Last Updated:** December 25, 2026  
**Developer:** Classic Innovation Labs  
**App Name:** Lekha-Setu (`com.classicdigitallabs.workmanager.app`)

Lekha-Setu is a business management, invoicing, appointment, electrical drawing, and financial analytics app built by Classic Innovation Labs. Your privacy and business data security are our top priority.

---

## 1. Data Stored on Your Device
All business records you enter — including customer details, works/projects, invoices, payments, expenses, appointments, PDF attachments, electrical diagrams, business logo, signature, and UPI QR code — are stored **locally on your Android device**.

We protect your local data using:
- Android application sandboxing (`allowBackup="false"`, device-transfer exclusions)
- Encrypted preferences (`EncryptedSharedPreferences`)
- Optional 4-digit PIN (hashed with **PBKDF2WithHmacSHA256**) and Biometric App Lock
- Screen-capture protection (`FLAG_SECURE`) in release builds
- Strict HTTPS-only network communication

---

## 2. Google Sign-In & Google Drive Backup
If you choose to connect a Google account for cloud backup and restore, Lekha-Setu requests only these minimal Google Drive scopes:
- **`https://www.googleapis.com/auth/drive.appdata`** — Stores a private encrypted backup archive in your Google Drive's hidden app data folder.
- **`https://www.googleapis.com/auth/drive.file`** — Stores a backup archive and readable CSV report in a visible `LekhaSetu Backups` folder inside **your own** Google Drive.

**Important:**
- Your business data is backed up **strictly to your own Google Drive account**. Classic Innovation Labs cannot access, view, sell, or store your Drive backups on any external server.
- Lekha-Setu's use and transfer of information received from Google APIs adheres to the **[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)**, including the **Limited Use requirements**.

---

## 3. Permissions We Use
- **Internet & Network State:** Used only for Google Sign-In, Google Drive backup/restore, and checking for app updates.
- **Camera:** Used only when you choose to capture work photos or receipts.
- **Biometric:** Used only when you enable Biometric App Lock.
- **Notifications:** Used to deliver scheduled appointment and payment reminders on your device.
- **Install Packages (optional):** Used only when you explicitly approve installing an in-app update downloaded from our official GitHub releases over HTTPS.

---

## 4. Diagnostics & App Updates
Lekha-Setu uses Google Firebase services solely to keep the app fast and reliable:
- **Firebase Crashlytics & Performance Monitoring:** Collect anonymous crash logs and performance metrics (never your customer ledger, invoice amounts, or personal business files).
- **Firebase Analytics:** Collect basic aggregate app usage events.
- **Firebase Remote Config:** Delivers update version metadata and app configuration flags.

---

## 5. User-Initiated Sharing
When you tap **WhatsApp**, **Email**, **Call**, **Google Calendar**, or **Export PDF/CSV**, data is shared **only with the app and recipient you explicitly select**.

---

## 6. Data Retention & Deletion
You remain in full control of your data at all times:
- **Delete local data:** Open **Settings & Profile → Master Reset** (2-step confirmation) to permanently wipe all local app data.
- **Delete cloud backups:** Delete the `LekhaSetu Backups` folder directly in your Google Drive and revoke Lekha-Setu access anytime at [Google Account Permissions](https://myaccount.google.com/permissions).
- **Support / Privacy Requests:** Email us at **`connect4fluorotube@gmail.com`**.

---

## 7. Changes to This Policy
We may update this Privacy Policy as Lekha-Setu evolves. Any changes will be posted on this page with an updated effective date.

---

## 8. Contact Us
**Classic Innovation Labs**  
Email: `connect4fluorotube@gmail.com`
