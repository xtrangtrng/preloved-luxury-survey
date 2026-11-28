# Pre-loved Luxury Survey

A bilingual (Vietnamese / English) online questionnaire for the student research project
*"Green status or smart status? What drives Vietnamese Gen Z and Millennials to buy pre-loved luxury"*
(Business Research Methods, International University – VNU-HCM).

- **Anyone can open it** through its GitHub Pages link, on phone or computer.
- **Only the repository owner can change it.** Others can read or copy the open-source code, but cannot edit your site.
- **Responses go to the owner's private Google Sheet.** No names, emails or phone numbers are collected.

## Files

| File | What it is |
|---|---|
| `index.html` | The survey website |
| `Code.gs` | Google Apps Script that saves each response as a row in your Google Sheet |
| `LICENSE` | MIT open-source licence |

## Setup (about 15 minutes, free)

### 1. Make the Google Sheet that receives answers
1. Create a new Google Sheet, e.g. *Pre-loved Luxury Survey – Responses*.
2. Menu **Extensions → Apps Script**. Delete the sample code, paste all of `Code.gs`, click **Save**.
3. Click **Deploy → New deployment**. Gear icon → **Web app**.
   - *Execute as*: **Me**
   - *Who has access*: **Anyone**
4. Click **Deploy**, allow the permissions Google asks for, then copy the **Web app URL** (starts with `https://script.google.com/macros/s/...`).

### 2. Connect the website to the Sheet
Open `index.html`, find this line near the top of the `<script>`:

```js
const SCRIPT_URL="PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE";
```

Replace the text inside the quotes with your Web app URL and save.

### 3. Publish on GitHub Pages
1. Sign in to GitHub → **New repository**, name it e.g. `preloved-luxury-survey`, set it to **Public**.
2. **Add file → Upload files**: upload `index.html`, `README.md`, `LICENSE` (and `Code.gs` if you want it public too). Commit.
3. **Settings → Pages** → *Source*: **Deploy from a branch** → Branch **main**, folder **/ (root)** → **Save**.
4. After 1–2 minutes your survey is live at
   `https://<your-github-username>.github.io/preloved-luxury-survey/`

### 4. Test before sharing
Answer the survey once yourself. A new row should appear in the **Responses** tab of your Sheet.
Delete the test row before fieldwork.

## Keeping it safe
- Do not add other people as collaborators on the repository; then only you can change the site.
- Turn on two-factor authentication on your GitHub and Google accounts.
- If you edit `Code.gs` later, use **Deploy → Manage deployments → Edit → New version** so the URL stays the same.

## Data notes
- One row per response. `SC4` is reverse-coded; `ATT_CHK` is an attention check (correct answer = 6).
- Multi-choice answers (`PB2`) are joined with `|`.
- Respondents who fail screening are not recorded.
- If saving fails (for example, no internet), respondents see a code to copy and send to the researcher.
- The site cannot stop someone answering twice from different devices; check `respondentId`, timestamps and the attention check when cleaning data.

## Measurement sources
GCV – Haws, Winterich & Naylor (2014) · GSI – Sparks & Shepherd (1992); Whitmarsh & O'Neill (2010) ·
SC – Eastman, Goldsmith & Flynn (1999) · VC – Lichtenstein, Ridgway & Netemeyer (1993) ·
PSV – Sweeney & Soutar (2001), adapted · ATT – adapted from Ajzen (1991) ·
AR – adapted from the perceived-risk literature (validate in pilot) · PI – Dodds, Monroe & Grewal (1991), adapted.
