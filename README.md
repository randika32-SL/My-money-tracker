# My Money Tracker

Track your wallet and bank money, monthly bills and savings goals in one place.
Colourful charts, reports in PDF / Excel / CSV, English and Sinhala (Singlish).
Your data is encrypted with your own PIN and saved in **your own Claude account**.

News and update announcements: https://www.facebook.com/profile.php?id=61595124975307

## Install (about 2 minutes)
1. Go to **Releases** on this page and download `My_Money_Tracker.html` from the latest release.
2. Open your own Claude (claude.ai) and start a new chat.
3. Upload the file and send this message:

   > Publish this file as an artifact called My Money Tracker. When you publish it, declare these runtime capabilities: db, user, sample and downloads.

4. Open the artifact link Claude gives you and sign in. Choose a PIN the first time.

## Update to a new version
1. Click **Watch → Custom → Releases** on this page to get a notification for each new release.
2. Download `My_Money_Tracker.html` from the new release.
3. Upload it to your Claude and send:

   > Please update my existing My Money Tracker artifact with the attached file. Keep the same artifact and do not create a new one, so my saved data stays.

(In the app: Settings → About → **Check for updates** shows these steps and has a **Copy update message** button.)

Tip: make a **Backup** (right side of the app) before updating.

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

## Licences
The app uses jsPDF (MIT), PDF.js (Apache-2.0), xlsx-js-style (Apache-2.0) and the Atkinson Hyperlegible font (SIL OFL 1.1). Each stays under its own licence.

**Privacy (සිංහලෙන්):** Bill/slip Import කරද්දී file එක ඔබේම Claude වෙත කියවීමට යවනවා. Release page එකෙන් පමණක් Download කරලා SHA-256 fingerprint එක පරීක්ෂා කරන්න.
