# Privacy Policy for Until

**Effective Date:** December 8, 2026  
**App Name:** Until (`com.aistudio.until.kxmpzq`)  
**Website:** https://sanjay110995.github.io/Until/  
**Contact:** sanjusanjusanjay10@gmail.com  

Until ("we," "our," or "us") is built on a privacy-first, local-first philosophy. This Privacy Policy explains what information Until accesses, how it is stored and processed, when optional cloud services are used, and how you can control or delete your data.

---

## 1. Summary of Our Privacy Practices

- **Local-First by Default:** You can use Until's core features (moments, countdowns, reminders, entities, circles, widgets, and local JSON backups) without creating an account. All data stays on your device unless you choose to enable Cloud Sync.
- **No Ads & No Data Selling:** Until does not show third-party advertisements, does not include advertising SDKs, and never sells or rents your personal data.
- **User-Controlled Cloud Sync & Photo Vault:** Optional cross-device sync uses Google Firebase (Authentication & Cloud Firestore) and your own private, hidden Google Drive `appDataFolder`.

---

## 2. Information We Process

### A. Data You Create Locally on Your Device
When you use Until, the following information is stored locally in an on-device SQLite database and app preferences:
- **Moments & Countdowns:** Event titles, target dates and times, occasion categories (such as birthdays, anniversaries, trips, renewals, medications, or custom events), recurrence rules, reminder schedules, notes, and notification history.
- **Entities & Circles:** People, places, things, group/circle names, and relationships you organize.
- **Photos & Cover Images:** Images you select via the Android Photo Picker or share into Until are saved in Until's private app storage.
- **Medication & Wellness Reminders (Optional):** If you choose to track medication schedules or mark doses as taken, those entries are stored locally on your device (and synced only to your private cloud account if you enable Cloud Sync). We never share or use health or medication entries for advertising, profiling, or third-party analytics.

### B. Google Account & Cloud Sync (Optional — Until Pro)
If you choose to sign in with Google and enable Cloud Sync:
- **Account Information:** We receive your Google Account **user ID (Firebase UID)**, **email address**, **display name**, and **profile photo URL** via Android Credential Manager and Firebase Authentication to authenticate your session.
- **Cloud Firestore Data:** Your moments, entities, circles, deletion tombstones, notification history, and app preferences are synced to Google Cloud Firestore under a user-isolated path (`/users/{your-uid}/...`). Strict server-side security rules ensure that only your authenticated account can read or write your records.

### C. Google Drive Photo Backup (Optional — Until Pro)
If you grant Google Drive permission in Until:
- **Scope Used:** Until requests only the non-sensitive, app-private **`https://www.googleapis.com/auth/drive.appdata`** scope.
- **What It Accesses:** Until uploads, downloads, and deletes only your Until moment and entity photos inside your hidden, app-specific Google Drive `appDataFolder`. **Until cannot view, access, modify, or delete any other files or folders in your Google Drive.**
- **Google API Services User Data Policy (Limited Use):** Until's use and transfer to any other app of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

### D. Subscriptions & In-App Purchases
Until Pro subscriptions (Monthly and Annual plans) are processed exclusively through **Google Play Billing**.
- We do **not** collect or store your payment card details or billing address.
- We receive only purchase tokens, subscription product/plan IDs, and entitlement status (active, grace period, auto-renewing, or expiration timestamp) from Google Play to unlock and verify your Until Pro features.

### E. Crash Diagnostics
Release versions of Until use **Firebase Crashlytics** to collect crash logs, stack traces, device model, Android OS version, and app version. This diagnostic data is used strictly to identify and fix stability issues and is not linked to your personal moment content or notes.

---

## 3. Device Permissions and Why We Request Them

All sensitive permissions are optional and requested only when you use the related feature:

- **Contacts (`READ_CONTACTS`):** Used locally on your device only when you choose to import birthdays or anniversaries from your contacts. Your raw address book is never uploaded to our servers; only the specific events you select to import are saved as moments (and synced only if you enable Cloud Sync).
- **Camera (`CAMERA`):** Used strictly on-device to scan Until QR codes (`until://moment`) so you can import shared countdown cards. No photos or videos from the QR scanner are recorded, saved, or uploaded.
- **Photos & Media (Android Photo Picker):** Until uses the system Android Photo Picker and does not request broad storage permissions. Until only receives access to the specific images you explicitly choose.
- **Notifications, Exact Alarms & Boot Completed (`POST_NOTIFICATIONS`, `SCHEDULE_EXACT_ALARM`, `RECEIVE_BOOT_COMPLETED`, `VIBRATE`):** Used to deliver timely countdown, birthday, renewal, and medication alerts and restore scheduled reminders after a device restart or timezone change.
- **Display Over Other Apps (`SYSTEM_ALERT_WINDOW`):** Optional permission used solely to display high-priority Medication Reminder popups over other apps when enabled by you.
- **Biometric / Device Lock (`USE_BIOMETRIC`):** Optional App Lock handled completely by Android's built-in BiometricPrompt and device security framework. Until never receives, reads, or stores your fingerprint, face data, or PIN.
- **Internet (`INTERNET`):** Used for optional Google Sign-In, Firestore Cloud Sync, Google Drive AppData photo backup, Google Play Billing, and Crashlytics crash reports.

---

## 4. Sharing & Third-Party Service Providers

We do not sell, trade, or rent your personal information. Data is processed only by the following infrastructure providers strictly to deliver app functionality:

- **Google Firebase (Authentication, Cloud Firestore, Crashlytics):** Authentication, encrypted cross-device sync, and crash diagnostics. ([Google Privacy Policy](https://policies.google.com/privacy))
- **Google Drive API (`drive.appdata`):** Private photo backup stored in your own Google Drive account.
- **Google Play Billing:** Subscription processing and renewal management.

When you use **Share Studio** to export an image, GIF, video, or QR card, or when you export a local JSON backup, the exported file is shared only with the apps or destinations you explicitly choose via Android's system share sheet.

---

## 5. Data Security

- All network communication with Firebase, Google Drive, and Google Play uses **HTTPS / TLS encryption in transit**.
- Cloud Firestore enforces **per-user authentication and strict schema validation rules** so no other user can read or modify your data.
- On-device data resides in Android's private application sandbox and can be further protected with optional Biometric App Lock.

---

## 6. Data Retention, Control & Deletion

You remain in full control of your data at all times:

- **Export Local Backup:** Export a copy of your moments, entities, and circles anytime from **Settings → Backup & Restore**.
- **Delete All In-App & Cloud Data:** Open **Settings → Clear All Data** to delete your local database, saved photos, synced Firestore records, and synced Drive AppData photos.
- **Revoke Google Drive Access:** Disconnect Until's Drive AppData access anytime from your Google Account at [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions), or delete hidden app data in Google Drive Settings → *Manage Apps*.
- **Manage or Cancel Subscriptions:** Cancel or manage Until Pro anytime in **Google Play → Payments & subscriptions → Subscriptions**.
- **Account & Complete Data Deletion Request:** To request complete deletion of your Firebase Authentication account and any remaining cloud records associated with your account, email **sanjusanjusanjay10@gmail.com** from your registered Google email address with the subject **"Until Account Deletion Request"**. Requests are processed within 30 days.

---

## 7. Children's Privacy

Until is not directed to children under the age of 13 (or the minimum digital consent age in your jurisdiction), and we do not knowingly collect personal information from children. If you believe a child has provided personal data through Cloud Sync, please contact us so we can delete it promptly.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect app updates or legal requirements. Any changes will be posted on this page with an updated **Effective Date**.

---

## 9. Contact Us

If you have any questions about this Privacy Policy or your data, contact us at:

- **Email:** sanjusanjusanjay10@gmail.com
- **Privacy Policy URL:** https://sanjay110995.github.io/Until/
