# Privacy Policy — Peyvistan

**Last updated:** December 29, 2026

**App:** Peyvistan (`com.newrozSoft.peyvistan`)  
**Developer:** newrozSoft (Walî Bedelpûr)  
**Contact:** newrozsoft@gmail.com  
**Privacy Policy Web Page:** [https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion](https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion)

Peyvistan ("the Game", "we", "us") is a Kurdish (Kurmanji) word puzzle game for Android. This Privacy Policy explains what information the Game processes, why, how it is protected, and your choices regarding your data.

---

## 1. Executive Summary

- The core game campaign is playable **100% offline** and does **not** require creating an account or providing personal details.
- We do **not** display third-party advertisements, sell personal data, or integrate tracking/marketing analytics SDKs.
- Data leaves your device **only** if you voluntarily choose to sign in with Google to enable cloud save backup/restore and online leaderboards.
- You can sign out at any time, and you can permanently delete your online account and cloud data directly inside the Game or by contacting us.

---

## 2. Information Stored Locally on Your Device

The Game saves gameplay data locally on your device using Android Room database and Preferences DataStore:

- **Game Progress:** Completed levels, stars earned, best scores per level, target words and bonus words discovered, revealed board cells, and mistake/hint counts.
- **Wallet & Statistics:** Coin balance, free hint counters, current campaign level, lifetime word and bonus word counters, and bonus chest milestone progress.
- **Achievements:** Unlocked achievements and unlock timestamps.
- **Settings:** Sound effect and vibration feedback toggles, onboarding state, and language selection.

This local data remains on your physical device. It is completely removed when you clear the Game's data in Android settings or uninstall the Game.

---

## 3. Optional Online Features (Google Sign-In & Firebase)

If you tap the leaderboard icon and choose to sign in with Google, the Game uses **Google Credential Manager** and **Firebase Authentication** to authenticate your identity.

### Data Collected Upon Sign-In
- **Firebase User ID (UID):** A unique alphanumeric identifier assigned to your account.
- **Google Display Name:** Used on the public leaderboard (or defaulted to "Lîstikvan" if unspecified).
- **Email Address:** Provided via Google Sign-In / Firebase Auth. Your email is used solely for account authentication and handling deletion requests; it is **never** used for marketing or shared with third parties.

### Cloud Data Storage (Firebase Cloud Firestore)
When signed in, the Game securely syncs the following to Cloud Firestore under your UID:
- **Cloud Save (`users/{uid}`):** Syncs wallet values (coins, free hints, current level, lifetime statistics), completed level progress, achievements, and sync timestamps to allow restoring progress across devices.
- **Leaderboard (`leaderboard/{uid}`):** Stores your display name (or "Lîstikvan", max 40 characters) and your total combined score across completed levels. The top 20 player scores and your own relative rank are visible to other signed-in players.

Cloud sync occurs automatically when opening the main menu while signed in. Disabling internet or signing out stops cloud synchronization immediately.

---

## 4. App Permissions Explained

- **`android.permission.INTERNET`:** Required exclusively for optional Google Sign-In, Cloud Save synchronization, and Leaderboard retrieval.
- **`android.permission.VIBRATE`:** Used for tactile haptic feedback during letter selection and puzzle interactions (can be disabled at any time in Settings).

---

## 5. Third-Party Services & Links

Online capabilities rely on Google infrastructure:
- **Google Play Services & Credential Manager** (Sign-In)
- **Firebase Authentication** (User management)
- **Cloud Firestore** (Database)

Google processes data in accordance with the [Google Privacy Policy](https://policies.google.com/privacy) and [Firebase Security and Privacy Guidelines](https://firebase.google.com/support/privacy). All network communications are encrypted using HTTPS (TLS/SSL).

---

## 6. Data Retention & Account Deletion

### In-App Account Deletion
You can permanently delete your online account and all cloud data at any time inside the Game:
1. Open **Peyvistan** and go to the **Main Menu**.
2. Tap the **Leaderboard (trophy icon)**.
3. Tap **"Hesabê min jê bibe"** (Delete my account).
4. Confirm with **"Erê, jê bibe"** (Yes, delete).

**What happens upon deletion:**
- Your Cloud Firestore save document (`users/{uid}`) is permanently erased.
- Your leaderboard entry (`leaderboard/{uid}`) is permanently removed.
- Your Firebase Authentication user account is deleted.
- You are signed out of the Game.

### Delete by Email Request
If you cannot access the Game, email **newrozsoft@gmail.com** from the Google account associated with your profile, with the subject line *"Peyvistan Account Deletion Request"*. We will process your deletion request within 30 days.

### Local Data Deletion
Account deletion does not erase offline progress saved on your device. To erase local device data, clear app storage in **Android Settings → Apps → Peyvistan → Storage → Clear Data**, or uninstall the Game.

---

## 7. Children's Privacy

Peyvistan is a general-audience word puzzle game and is not directed at children under the age of 13. We do not knowingly collect personal information from children. Optional online features require a valid Google account. If a parent or guardian believes a child has submitted personal data, please contact us at **newrozsoft@gmail.com** and we will promptly delete it.

---

## 8. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any changes will be posted on this page and on our official repository page at [https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion](https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion) with an updated revision date.

---

## 9. Contact Developer

If you have any questions or concerns regarding this Privacy Policy or your data:

- **Developer:** newrozSoft (Walî Bedelpûr)
- **Email:** [newrozsoft@gmail.com](mailto:newrozsoft@gmail.com)
- **Website / Repository:** [https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion](https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion)
