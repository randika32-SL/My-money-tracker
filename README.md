# My Money Tracker

Track your wallet and bank money, monthly bills and savings goals in one place.
Colourful charts, reports in PDF / Excel / CSV, and three languages: English, Sinhala (සිංහල) and Tamil (தமிழ்), each mixed with simple English words.
Your data is encrypted with your own PIN and saved in **your own Claude account**.

News and update announcements: https://www.facebook.com/profile.php?id=61595124975307

![Dashboard](screenshots/1-dashboard.png)

| | |
|---|---|
| ![Deposit slip check](screenshots/3-deposit-slip-confirm.png) | ![Settings](screenshots/2-settings-accounts.png) |
| ![Sinhala](screenshots/5-sinhala-dashboard.png) | ![Tamil](screenshots/6-tamil-dashboard.png) |

## Install (about 2 minutes)
1. Go to **Releases** on this page and download `My_Money_Tracker.html` from the latest release.
2. Open your own Claude (claude.ai) and start a new chat.
3. Upload the file and send this message:

   > Publish this file as an artifact called My Money Tracker. When you publish it, declare these runtime capabilities: db, user, sample and downloads.

4. Open the artifact link Claude gives you and sign in. Choose a PIN the first time (8 or more characters is safer).

**If it asks you to sign in:** press **Sign in to Claude**. If it only opens the Claude home page, go back to the app tab, copy the link from its address bar, paste it into the box on that screen and press **Save link**. From then on, signing in brings you straight back to the app.

## Update to a new version
1. Click **Watch → Custom → Releases** on this page to get a notification for each new release.
2. Make a **Backup** in the app first (Backup and restore, on the right).
3. Download `My_Money_Tracker.html` from the new release.
4. Upload it to your Claude and send:

   > Please update my existing My Money Tracker artifact with the attached file. Keep the same artifact and do not create a new one, so my saved data stays.

(In the app: Settings → About → **Check for updates** shows these steps and has a **Copy update message** button.)

## Privacy and safety
- **Reading bills uses your own Claude.** When you import a bill, slip or statement, its contents are sent to your own Claude to be read. The app hides long numbers in the notes it saves, but the file itself is sent. Do not import anything you do not want Claude to read.
- **Download only from the official release page.** A copy from another place could have been changed, and the app cannot tell. Every release shows a SHA-256 fingerprint of `My_Money_Tracker.html`. To check your download:
  - Windows (PowerShell): `Get-FileHash My_Money_Tracker.html -Algorithm SHA256`
  - Linux or Mac (terminal): `sha256sum My_Money_Tracker.html`

  The result must be the same as the fingerprint in the release.
- Choose a long passcode (8 or more characters, with letters and numbers). Your data is encrypted with it, and it cannot be recovered if you forget it.

## Sinhala (සිංහල)
1. Releases වලින් `My_Money_Tracker.html` Download කරන්න.
2. ඔබේම Claude එකේ file එක upload කරලා "Publish this file as an artifact called My Money Tracker. When you publish it, declare these runtime capabilities: db, user, sample and downloads." කියලා යවන්න.
3. Update කරන්න: අලුත් file එකත් එක්ක App එකේ Settings → About → "Update තියෙනවාද බලන්න" → "Update message එක Copy කරන්න" එක Claude එකට paste කරන්න.
4. Bill/slip Import කරද්දී file එක ඔබේම Claude වෙත කියවීමට යවනවා. Release page එකෙන් පමණක් Download කරලා SHA-256 fingerprint එක පරීක්ෂා කරන්න.

## Tamil (தமிழ்)
1. Releases-இல் இருந்து `My_Money_Tracker.html`-ஐ Download செய்யவும்.
2. உங்கள் சொந்த Claude-இல் file-ஐ upload செய்து "Publish this file as an artifact called My Money Tracker. When you publish it, declare these runtime capabilities: db, user, sample and downloads." என்று அனுப்பவும்.
3. Update செய்ய: புதிய file-உடன் App-இல் Settings → About → "Update உள்ளதா எனப் பார்க்கவும்" → "Update message-ஐ Copy செய்யவும்" என்பதை Claude-இல் paste செய்யவும்.
4. Bill/slip Import செய்யும்போது file உங்கள் சொந்த Claude-க்கு அனுப்பப்படும். Release page-இல் இருந்து மட்டும் Download செய்து SHA-256 fingerprint-ஐச் சரிபார்க்கவும்.

## Licences
The app uses jsPDF (MIT), PDF.js (Apache-2.0), xlsx-js-style (Apache-2.0) and the Atkinson Hyperlegible font (SIL OFL 1.1). Each stays under its own licence.
