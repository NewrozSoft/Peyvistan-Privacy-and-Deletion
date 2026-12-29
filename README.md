# Privacy Policy & Account Deletion — Peyvistan

This repository (`https://github.com/NewrozSoft/Users`) hosts the official **Privacy Policy** and **Account Deletion Guidelines** for the Android application **Peyvistan** (`com.newrozSoft.peyvistan`), published by **newrozSoft (Walî Bedelpûr)**.

---

## Quick Links
- 🌐 **Web Version:** [https://github.com/NewrozSoft/Users](https://github.com/NewrozSoft/Users) (or `index.html` via GitHub Pages)
- 📜 [Privacy Policy Document](#privacy-policy)
- 🗑️ [Account Deletion Policy Document](#account-deletion)

---

## Privacy Policy

**Last updated:** December 29, 2026  
**App:** Peyvistan (`com.newrozSoft.peyvistan`)  
**Developer:** newrozSoft (Walî Bedelpûr)  
**Contact Email:** [newrozsoft@gmail.com](mailto:newrozsoft@gmail.com)  

Peyvistan ("the Game", "we", "us") is a Kurdish (Kurmanji) word puzzle game for Android. This policy explains what information the Game processes, why, and how user privacy is safeguarded.

### 1. Key Principles
- **100% Offline Gameplay:** The main campaign is completely playable without registration or internet access.
- **No Ads & No Monetization Tracking:** We do not display third-party advertisements, sell user data, or use advertising analytics SDKs.
- **Optional Cloud Features:** Data is transmitted off-device only when you voluntarily sign in with Google to use cloud backup and public leaderboards.

### 2. Local Device Data Processing
The Game stores gameplay data locally on your device via Android Room database and DataStore Preferences:
- **Progress & Stats:** Completed levels, stars, high scores, target & bonus words found, coin wallet, hint counts, and chest progress.
- **Settings:** Sound, vibration, onboarding state, and language preferences.

Local data remains on your physical device until you clear app storage or uninstall the application.

### 3. Optional Online Data Processing (Google Sign-In & Firebase)
When you choose to sign in with Google:
- **Authentication:** Uses Google Credential Manager and Firebase Authentication to retrieve your Firebase UID, Google display name, and basic profile info (email address).
- **Cloud Backup (`users/{uid}`):** Backs up coins, hints, level progress, and achievements to Cloud Firestore for cross-device restore.
- **Leaderboards (`leaderboard/{uid}`):** Displays your display name (or "Lîstikvan") and total cumulative score on the public top 20 leaderboard.

### 4. Permissions
- `android.permission.INTERNET`: Used exclusively for Google Sign-In, Cloud Save, and Leaderboards.
- `android.permission.VIBRATE`: Used for game haptic feedback.

### 5. Third-Party Links & Services
- [Google Privacy Policy](https://policies.google.com/privacy)
- [Firebase Privacy & Security Guidelines](https://firebase.google.com/support/privacy)

---

## Account Deletion

### In-App Deletion
1. Open **Peyvistan** -> Go to **Main Menu**.
2. Tap the **Leaderboard (trophy icon)**.
3. Sign in with Google if not already signed in.
4. Tap **"Hesabê min jê bibe"** (Delete my account).
5. Confirm with **"Erê, jê bibe"** (Yes, delete).

In-app deletion immediately erases your Cloud Firestore save (`users/{uid}`), leaderboard record (`leaderboard/{uid}`), and Firebase Authentication account.

### Email Request Deletion
Send an email to [newrozsoft@gmail.com](mailto:newrozsoft@gmail.com) from your Google email address with the subject line `Peyvistan Account Deletion Request`. Cloud data will be removed within 30 days.

---

## Contact Developer
- **Developer:** newrozSoft (Walî Bedelpûr)
- **Contact Email:** [newrozsoft@gmail.com](mailto:newrozsoft@gmail.com)
- **Official Repository:** [https://github.com/NewrozSoft/Users](https://github.com/NewrozSoft/Users)
