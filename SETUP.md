# Life Planner: setup guide

You do this once. It takes about 20 minutes. After that, the app installs on your laptop and phone, and your data syncs through a "Life Planner" folder in your Google Drive.

Everything here is free.

---

## Step 1: Put the app online with GitHub Pages (about 5 min)

1. Go to **github.com** and create a free account (skip this if you have one).
2. Click **+** (top right) → **New repository**.
   - Repository name: `life-planner`
   - Set it to **Public**. Free GitHub Pages needs that. Only the app's code is public. Your data stays in your Google Drive.
   - Click **Create repository**.
3. On the new repository page, click **uploading an existing file**.
4. Unzip `life-planner.zip` on your computer. Drag **everything inside the folder** into the GitHub page: `index.html`, `config.js`, `sw.js`, `manifest.webmanifest`, `SETUP.md` and the `icons` folder.
5. Click **Commit changes**.
6. Go to **Settings** → **Pages** (left menu).
   - Source: **Deploy from a branch**
   - Branch: **main**, folder **/ (root)** → **Save**.
7. Wait 1–2 minutes and refresh. GitHub shows your link:
   `https://YOUR-USERNAME.github.io/life-planner/`

Open that link. The app should load and work already. Data saves on that device until you finish step 2.

---

## Step 2: Get a Google "client ID" for sign-in (about 10 min)

This lets the app sign in to your Google account and use its own folder in your Drive.

1. Go to **console.cloud.google.com** and sign in with the Google account you'll use for the planner.
2. At the top, click the project picker → **New project** → name it `Life Planner` → **Create**. Make sure it is selected afterwards.
3. Turn on Drive:
   - Search the top bar for **Google Drive API** → open it → **Enable**.
4. Set up the sign-in screen:
   - Search the top bar for **Google Auth Platform** (older screens call it **OAuth consent screen**) → **Get started**.
   - App name: `Life Planner`. Support email: your email.
   - Audience: **External**.
   - Contact email: your email → agree → **Create**.
5. Add yourself as a user:
   - Go to **Audience** → **Test users** → **Add users** → enter your Gmail address → **Save**.
6. Add the Drive permission:
   - Go to **Data access** → **Add or remove scopes**.
   - Search `drive.file` and tick **…/auth/drive.file** ("See, edit, create and delete only the specific Google Drive files you use with this app") → **Update** → **Save**.
   - This permission only lets the app see files it created itself, not the rest of your Drive.
7. Create the client ID:
   - Go to **Clients** → **Create client**.
   - Application type: **Web application**. Name: `Life Planner`.
   - Under **Authorized JavaScript origins** click **Add URI** and enter `https://YOUR-USERNAME.github.io` (no `/life-planner`, no slash at the end).
   - Click **Create**.
8. Copy the **Client ID**. It ends in `.apps.googleusercontent.com`.

---

## Step 3: Paste the client ID into the app (2 min)

1. On GitHub, open your `life-planner` repository → click **config.js** → click the pencil icon (Edit).
2. Paste your client ID between the quotes:
   ```js
   googleClientId: "123456789-abc123.apps.googleusercontent.com"
   ```
3. Click **Commit changes**.
4. Wait about a minute, then open the app link. If it still says "Sync not set up", close and reopen it once to load the new version.

---

## Step 4: Install on your laptop

1. Open your app link in **Chrome** or **Edge**.
2. Click the **install icon** at the right end of the address bar (a small monitor with an arrow), or open the **⋮** menu → **Cast, save and share** → **Install page as app**. In Edge: **…** → **Apps** → **Install this site as an app**.
3. It opens in its own window and appears in the Start menu. Right-click its taskbar icon → **Pin to taskbar**.
4. In the app: choose how to start → open **Settings** → **Sign in with Google** → pick your account → allow access.
   - Google may say "Google hasn't verified this app". That's expected for your own app: click **Continue**.

## Step 5: Install on your phone (Android)

1. Open the same link in **Chrome** on your phone.
2. Tap **⋮** → **Add to Home screen** (or **Install app**) → **Install**.
3. Open it from the home screen.
4. Tap **I already use it on another device** → sign in with the same Google account. Your data appears.

(iPhone: open the link in Safari → Share → **Add to Home Screen**.)

---

## Day to day

- **Sync:** changes save on the device first, so the app works offline. They upload to Drive a few seconds later, and also whenever you open the app.
- **"Tap to sync":** Google sign-ins last about an hour. If you see this, tap it. It reconnects in a second, usually with no password.
- **Both devices:** each item keeps its own "last changed" time, so edits from laptop and phone merge item by item.
- **Your data file:** Google Drive → **Life Planner** → `life-planner-data.json`. Don't edit or move it by hand.
- **Extra backup:** Settings → **Export backup** saves a file you keep yourself. **Import backup** merges it back in.
- **New phone or laptop:** install the app (steps 4–5) and sign in. Everything comes back.

## Importing a card statement or UPI payments (free)

1. Money → **Import a statement** → choose **Credit card** or **UPI** → **Copy instructions**.
2. Open Claude (claude.ai or the Claude app), attach your statement PDF or screenshots, paste the instructions, send.
3. Copy Claude's whole reply → paste it in the app → **Review transactions** → untick anything wrong → **Add**.

A password-protected PDF won't open in Claude. Open it, then print or save it as a new PDF first, or use screenshots.

## Monthly review (free)

Money → **Monthly review** → **Copy month summary** → paste it into a Claude chat. Claude gives you where the money went, what changed from last month, and ways to save.

## Updating the app later

When you get a new `index.html` (or any file) from Claude, upload it to the same GitHub repository, replacing the old one. Installed apps pick it up the next time they open with internet. Your data is not touched.
