# Privacy Policy — Peyvistan / Rêzbenda Taybetmendiyê — Peyvistan

**Last updated / Dîrok:** December 29, 2026  
**App / Bername:** Peyvistan (`com.newrozSoft.peyvistan`)  
**Developer / Pêşdebir:** newrozSoft (Walî Bedelpûr)  
**Contact / Têkilî:** newrozsoft@gmail.com  
**Web Page / Malper:** [https://newrozsoft.github.io/Peyvistan-Privacy-and-Deletion/](https://newrozsoft.github.io/Peyvistan-Privacy-and-Deletion/)

---

## English Version

### 1. Executive Summary
- The core game campaign is playable **100% offline** and does **not** require creating an account or providing personal details.
- We do **not** display third-party advertisements, sell personal data, or integrate tracking/marketing analytics SDKs.
- Data leaves your device **only** if you voluntarily choose to sign in with Google to enable cloud save backup/restore and online leaderboards.
- You can sign out at any time, and you can permanently delete your online account and cloud data directly inside the Game or on our website.

### 2. Information Stored Locally on Your Device
The Game saves gameplay data locally on your device using Android Room database and Preferences DataStore:
- **Game Progress:** Completed levels, stars earned, best scores per level, target words and bonus words discovered, revealed board cells, and hint counts.
- **Wallet & Economy:** Coin balance, free hint counters, current campaign level, lifetime word counters, and bonus chest progress.
- **Achievements:** Unlocked achievements and unlock timestamps.
- **Settings:** Sound effect and vibration feedback toggles, onboarding state, and language selection.

This local data remains on your physical device. It is completely removed when you clear the Game's data in Android settings or uninstall the Game.

### 3. Optional Online Features (Google Sign-In & Firebase)
If you tap the leaderboard icon and choose to sign in with Google, the Game uses **Google Credential Manager** and **Firebase Authentication**.
- **Firebase User ID (UID):** A unique alphanumeric identifier assigned to your account.
- **Google Display Name:** Used on the public leaderboard (or defaulted to "Lîstikvan" if unspecified).
- **Email Address:** Provided via Google Sign-In / Firebase Auth for account verification. Never used for marketing or shared with third parties.
- **Cloud Save (`users/{uid}`):** Syncs wallet values, level progress, achievements, and sync timestamps to Cloud Firestore for cross-device restore.
- **Leaderboard (`leaderboard/{uid}`):** Stores your display name and total combined score across completed levels. The top 20 player scores are visible to other signed-in players.

### 4. Permissions Explained
- `android.permission.INTERNET`: Required exclusively for optional Google Sign-In, Cloud Save synchronization, and Leaderboard fetching.
- `android.permission.VIBRATE`: Used for tactile haptic feedback during letter selection (can be disabled in Settings).

### 5. Data Retention & Account Deletion
You can delete your account directly on our website at [https://newrozsoft.github.io/Peyvistan-Privacy-and-Deletion/#deletion](https://newrozsoft.github.io/Peyvistan-Privacy-and-Deletion/#deletion) or inside the Android app under the Leaderboard menu (*"Hesabê min jê bibe"*).

---

## Benda Kurmancî (Kurdish Kurmanji Version)

### 1. Kurte
- Peyvistan **100% offline** tê lîstin û tu qeydkirinê naxe neçariyê.
- Em reklaman nîşan nadin, daneyên kesane nafiroşin û amûrên şopandinê bikar naynin.
- Daneyên te serhêl nabin heya ku tu bi daxwaza xwe bi hesabê Google têkevî ji bo parastina ewrî û tabloya lîstikvanan.
- Tu dikarî her dem hesabê xwe û daneyên xwe di nav lîstikê de an li ser malperê bi tevahî jê bibî.

### 2. Daneyên Cîhazê
Lîstik daneyên pêşveçûnê di nav cîhaza te de di Room DB û DataStore de diparêze (ast, stêrk, zêr, alîkarî, peyvên hatine dîtin û mîheng). Ev dane tenê li ser cîhaza te dimînin.

### 3. Taybetmendiyên Serhêl (Google & Firebase)
Gava ku tu bi Google têkevî:
- **Cloud Save (`users/{uid}`):** Zêr, ast û serkeftinên te di Cloud Firestore de têne parastin.
- **Leaderboard (`leaderboard/{uid}`):** Nav û pûana te di lîsteya lîstikvanan de tê nîşandan.

### 4. Jêbirina Hesabê
Tu dikarî rasterast li ser malpera [https://newrozsoft.github.io/Peyvistan-Privacy-and-Deletion/#deletion](https://newrozsoft.github.io/Peyvistan-Privacy-and-Deletion/#deletion) an di nav lîstikê de hesab û hemû daneyên xwe jê bibî.

---

## Contact / Têkilî
- **Developer / Pêşdebir:** newrozSoft (Walî Bedelpûr)
- **Email:** [newrozsoft@gmail.com](mailto:newrozsoft@gmail.com)
- **Repository / Malper:** [https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion](https://github.com/NewrozSoft/Peyvistan-Privacy-and-Deletion)
