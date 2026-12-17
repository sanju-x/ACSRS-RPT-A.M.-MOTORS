# ACSRS Accessories Dashboard (A.M. Motors)

A single-file website: `index.html` holds the whole dashboard and its data (up to 16 Dec 2026).

## 1. Put it on GitHub Pages
1. On GitHub, create a new repository, e.g. `acsrs-dashboard`. Keep it **Private** if your plan allows Pages on private repos (the file contains sales data).
2. Upload `index.html`, `.nojekyll` and this `README.md` (Add file > Upload files > Commit).
3. Settings > Pages > "Deploy from a branch" > branch `main`, folder `/ (root)` > Save.
4. After about a minute the site is live at `https://<your-user>.github.io/acsrs-dashboard/`.

GitHub Pages from a private repository needs a paid plan (Pro, Team or Enterprise). On a free plan the repository must be public, and anyone with the link can see the data.

## Data update page
Four cards: ACSRS data (month sheets), Tax Invoice, ONROAD DATA and Master Branch Sheet. Each shows when it was last updated and how far its data goes, and has **Upload file** (manual) and **Update from link** (Google Drive file or folder link). Files land in "Files waiting to apply"; check the preview, then **Apply update**.

## 2. Update data from your local folder (Chrome or Edge)
Open the site > **Data update** > "Folder on this computer" > **Choose folder** and pick `D:\ACSRS\drive data` (once).
Next time just tap **Check folder**: new or changed Excel files are listed, tap **Bring in**, check the preview, then **Apply update**.
This also works in the offline `index.html` opened from your computer.

## 3. Update data from Google Drive (one-time setup)
The site reads Drive with your own Google sign-in. Google needs a free "Client ID" for your site:
1. Go to https://console.cloud.google.com and create a project (e.g. "ACSRS Dashboard").
2. APIs & Services > Library > search **Google Drive API** > Enable.
3. Google Auth Platform (OAuth consent screen) > Get started: app name "ACSRS Dashboard", your email, Audience **External**. Under Audience > Test users, add your Gmail address.
4. Clients > Create client > **Web application**. Under "Authorized JavaScript origins" add `https://<your-user>.github.io`. Create, then copy the **Client ID** (ends with `.apps.googleusercontent.com`).
5. Open the site > Data update > "Google sign-in setup" > paste the Client ID.
Then tap **Check Drive**, sign in with Google and allow read-only Drive access. Both folders in the box are read, and there is no 10 MB limit here.
(Google sign-in needs the https website; in the offline file use the local folder option instead.)

## How duplicates are handled
- Accessories: Invoice No + Invoice Return No. An invoice already present is skipped in full.
- Tax Invoice: Engine No + Chassis. Existing cars are updated, new cars added.
- ONROAD DATA: Jobcard + invoice numbers + final amount + sub vertical.
Updates are saved in that browser. Use **Download updated offline file** and upload it to the repo as `index.html` to share them with everyone.
