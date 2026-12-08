# Privacy Policy for Mandi Khata

**Effective Date:** November 2026  
**Last Updated:** November 2026  
**Application Name:** Mandi Khata  
**Application ID:** `com.zahidbhat.mandikhata` (or your configured `com.<MYNAME>.mandikhata`)  
**Developer Support Email:** `SUPPORT_EMAIL` *(Replace in AppConfig.kt and this policy before release)*  

---

## 1. Introduction & Architecture

**Mandi Khata** is an accounting, digital Watak slip, apple stock inventory, and commission khata ledger application designed for fruit commission agents (Arhtiyas), growers (Zamindars), and buyers (Laddani) in agricultural fruit markets (mandis).

The application operates under a hybrid architecture:
1. **Local-First On-Device Storage:** All daily operations, calculations, Watak generation, and khata entries function entirely offline on your device using a local SQLite database (Android Room).
2. **Optional Cloud Synchronization (Supabase):** If you choose to create an account via **Email** or **Continue with Google** (Android Jetpack `CredentialManager`), the app synchronizes your business records to a cloud PostgreSQL database hosted on Supabase to enable multi-device access and cloud backup.

---

## 2. Information We Process, Store, and Transmit

### A. Local Storage (Stored on Your Device)
When using Mandi Khata offline without cloud sign-in, all data remains stored solely within your device's isolated app-private SQLite database (Android Room). Device-level cloud backup and device-to-device auto-transfer are disabled (`android:allowBackup="false"`) so financial databases and credentials are never copied to Google Drive OS backups. Authentication sessions and subscription status caches are encrypted at rest using `EncryptedSharedPreferences` backed by `AndroidKeyStore`. Note: Enabling the in-app PIN / Biometric **App Lock** protects UI access on launch and resume (with the PIN hash sealed using a key in `AndroidKeyStore`), but it does **not** encrypt the underlying Room SQLite database file on flash storage:
- **Business Profile:** Firm name, mandi location, shop address, contact phone (optional), GSTIN (optional), and trading preferences.
- **Parties & Contacts:** Farmer / buyer names, Khata account names, phone numbers (optional), village, and orchard details.
- **Stock & Consignments:** Apple variety, grade, packaging marks, box counts, box weights, and warehouse locations.
- **Watak Slips & Accounts:** Auction rates, gross amounts, deduction line items (commission %, mandi cess, labour, freight), net payable amounts, previous balance adjustments, and advances.
- **Financial Ledgers:** Payments recorded, daily mandi expenses, loans / Udhar records, and double-entry journal transactions.

### B. Cloud Storage (When Signed In to Supabase)
If you choose to create an account and enable cloud synchronization, the following data is transmitted over HTTPS and stored on Supabase servers:
1. **Account Credentials & Identity:** Your registered email address (including verified Google account email/name when using Continue with Google) and session tokens. Passwords are hashed and managed directly by Supabase Auth (we never store plain text passwords), and tokens are stored locally using AES-256 `EncryptedSharedPreferences`.
2. **Business & Trade Records:** Your business profile, party accounts, stock lots, Watak slips, payment histories, expenses, loans, double-entry journals, and ledger entries are stored in relational PostgreSQL tables.
3. **Multi-Tenant Security:** Server tables are protected by PostgreSQL Row Level Security (RLS) policies and role checks ensuring that each trader's data is strictly isolated and accessible only by authenticated members of that specific business.

---

## 3. How We Use the Information

The information processed by Mandi Khata is used solely to provide core software functionality:
- Generating multi-page A4 PDF Watak slips and consignment bills.
- Maintaining balanced double-entry accounting ledgers (Jama / Naam).
- Tracking inventory levels across warehouse consignments.
- Synchronizing records across your devices when signed in.
- Formatting WhatsApp text summaries when you choose to share bills directly with farmers.

We do **not** sell, rent, or trade your commercial records or farmer contact details to data brokers or advertising networks, and we **never** pass Watak slips, ledger balances, party names, phone numbers, or rupee amounts to any advertising SDK.

---

## 4. Permissions & Third-Party Sharing

- **Internet (`android.permission.INTERNET`):** Used to communicate with Supabase servers for authentication and data synchronization when you sign in, and for checking network connectivity.
- **Notifications (`android.permission.POST_NOTIFICATIONS`):** Used on Android 13+ to display scheduled payment, loan due-date, backup, and consignment reminders.
- **Exact Alarms (`android.permission.SCHEDULE_EXACT_ALARM`):** Used on Android 12+ to schedule timed business reminders cleanly, with an inexact fallback if exact-alarm permission is denied.
- **Document Sharing:** When you tap "Share PDF" or "WhatsApp Bill", the app uses standard Android system intents and a secure `FileProvider` (`${applicationId}.fileprovider`) to share the document with the app you select. No data is shared without your explicit action.
- **Storage Access Framework (SAF):** When saving or restoring database backup files, the app uses Android's system document picker (`ACTION_CREATE_DOCUMENT` / `ACTION_OPEN_DOCUMENT`). The app does not request broad storage permissions (`READ_EXTERNAL_STORAGE` or `MANAGE_EXTERNAL_STORAGE`).
- **Advertising & Consent (Google AdMob & UMP — Free Tier Only):**
  - Mandi Khata displays banner ads and optional user-initiated rewarded video ads **only to Free-tier users** via Google AdMob (`com.google.android.gms:play-services-ads`) and Google's User Messaging Platform (`com.google.android.ump:user-messaging-platform`).
  - When active for Free users, Google AdMob may collect and process your device's **Advertising ID**, coarse IP-based location, app interaction events (such as ad impressions and clicks), and ad-performance diagnostics for ad serving, frequency capping, and fraud prevention.
  - **Consent Control:** Where required by law (such as the EEA, UK, or regulated regions), Google UMP presents a consent form before ads load, and you can revisit or change your choices anytime via **Settings → Privacy options**.
  - **Premium (Pro) Users:** Subscribers with an active Mandi Khata Pro plan (including Play Billing grace periods) are **never shown ads**, and the Google Mobile Ads / UMP SDK is **not initialized** for them.
  - **Not Directed to Children:** Mandi Khata is a commercial agricultural accounting tool and is not directed to children. We never forward business records, farmer contacts, or custom user targeting keywords to AdMob.

---

## 5. Offline Backup & App Lock Security

- When exporting an offline backup file, Mandi Khata offers optional password encryption.
- **Encryption Method:** When a password is provided, the backup JSON is encrypted using AES-256 in GCM mode (authenticated encryption with 128-bit authentication tag) using a cryptographic key derived via PBKDF2WithHmacSHA256 (65,536 iterations and 16-byte random salt).
- If you choose not to set a password, the exported backup file is plain JSON. Traders should handle unencrypted backup files with strict commercial confidentiality.
- **App Lock Scope:** The optional App Lock (4-digit PIN + BiometricPrompt) gates app UI access and protects the stored PIN hash with an AES key held in `AndroidKeyStore` (excluded from backups). It does **not** encrypt the Room SQLite database file itself.

---

## 6. Data Retention & Deletion (Google Play Compliance)

You maintain complete ownership and control over your records.

### A. In-App Complete Deletion
You can permanently delete all your data at any time directly inside the app:
1. Open Mandi Khata $\rightarrow$ **Settings** (under All Modules).
2. Scroll to **Account, Privacy & Support**.
3. Tap **"Delete My Account and Data"** (an optional backup export is offered before confirming).
4. **Action Taken:**
   - **Cloud First (if signed in):** The app invokes the `delete-account` Edge Function and `delete_user_account_and_data()` RPC first. If you are the sole member of a business, that business's relational records and Storage files (removed via the Supabase Storage API) are deleted; if a business has other members, ownership transfers to another active Admin or deletion is blocked with an explanation.
   - **Local After Server Confirmation:** Only after the server confirms success (or immediately if operating purely offline without a cloud account) are all 29 local Room database tables and App Lock keystore preferences wiped from your device and your session cleared.

### B. Web Deletion Request (Outside the App)
If you uninstalled the app and wish to delete your cloud account and stored data, submit a deletion request via our web page:
- **Deletion Request URL:** `ACCOUNT_DELETION_URL` *(See `docs/delete-account.html`)*
- Or email our support contact at `SUPPORT_EMAIL` with your registered account email. Web requests are verified and processed within 7 calendar days.

---

## 7. Contact Information

For any questions regarding this Privacy Policy, your trade records, or data deletion requests, please contact:

**Developer Support Contact:**  
- **Email:** `SUPPORT_EMAIL` *(Set your production email in `AppConfig.kt`)*  
- **Helpline:** `SUPPORT_PHONE` *(Optional - set in `AppConfig.kt` or leave blank)*  
- **Official Policy URL:** `PRIVACY_POLICY_URL`  
- **Account Deletion URL:** `ACCOUNT_DELETION_URL`

---

## 8. Digital Personal Data Protection Act, 2023 (DPDP Act, India)

Where applicable to Data Principals in India under the **Digital Personal Data Protection Act, 2023 (DPDP Act)** and notified rules:
- **Data Fiduciary:** Mandi Khata acts as the Data Fiduciary for account/registration data collected directly from you, while your firm/commission agent remains responsible as the primary business controller for farmer and buyer contact details entered into your private khata ledger.
- **Notice, Purpose Limitation & Consent:** You are shown clear notice before optional cloud sign-in, encrypted cloud backups, or Free-tier Google AdMob/UMP ads, and you can use Mandi Khata 100% locally without creating a cloud account.
- **Withdrawal of Consent & Erasure:** You may revoke ad personalization/consent via **Settings → Privacy options**, disable auto-backup anytime, or permanently erase your cloud and local data using **Settings → Delete My Account and Data** (or via `ACCOUNT_DELETION_URL`).
- **Data Principal Rights:** Subject to legal/tax record-keeping obligations, you have the right to access summaries of your stored personal data, request correction of inaccurate profile records, nominate an authorized representative, and seek grievance redressal.
- **Grievance Officer Contact:** Contact the developer's Grievance Officer at `SUPPORT_EMAIL` with subject line `"DPDP Grievance — Mandi Khata"`. Verified requests are acknowledged promptly and resolved within legally mandated timelines (target within 7 calendar days for account deletion/correction).
  
