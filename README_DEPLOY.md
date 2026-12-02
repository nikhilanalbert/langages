# Deploy to https://langages.web.app/

This folder is the whole deployment. `public/index.html` is the app (v47: Admin/Viewer modes, live publishing, per-account sessions). No build step — it is a single static file.

## 1. Install + log in (once)

```bash
npm install -g firebase-tools
firebase login
```

## 2. Deploy from this folder

```bash
cd langages-deploy
firebase deploy --only hosting,firestore:rules
```

`firebase.json` points hosting at `public/` and rules at `firestore.rules`. `.firebaserc` points at the `langages` project. The `** → /index.html` rewrite keeps `?mode=viewer&account=...` links working. `index.html` is served with `no-cache` so updates show up immediately.

## 3. Firebase Console — project `langages` (once)

- **Authentication → Sign-in method:** enable **Anonymous** and **Google**. Anonymous is required — viewers read the live doc with it, and the page saves without a login.
- **Firestore → Rules:** already deployed by step 2. The rules allow any signed-in account to read `live/<uid>`, and only the owner to write it; `sessions` are fully owner-scoped via `ownerUid`.

## 4. Connect the page (each admin, in the browser)

Open https://langages.web.app/ → **Settings** → paste the **langages** project's web config (Console → Project settings → Your apps → Web app — the JSON object or the `firebaseConfig` snippet, both work) → **Connect Firebase**. Then paste your Soniox API key and **Save Key**.

Your Firebase config and Soniox key live in the browser's storage, not in these files — each admin enters their own.

## 5. Google sign-in on the new domain (optional, One Tap only)

The page tries Google One Tap with the OAuth client ID baked into `public/index.html` (`GOOGLE_CLIENT_ID`), then falls back to a Firebase Google popup — and the popup uses the langages config from step 4, so **sign-in works even without this step**. To make One Tap work too, replace `GOOGLE_CLIENT_ID` in `public/index.html` with the langages project's OAuth web client ID (Google Cloud Console → APIs & Services → Credentials → OAuth 2.0 Client IDs → Web client), redeploy, and make sure `https://langages.web.app` is in that client's Authorized JavaScript origins.

## 6. Viewer link

In the sidebar: **Copy viewer link** → share it. It looks like:

```
https://langages.web.app/?mode=viewer&account=<YOUR-UID>
```

Viewers see only the active session's caption/translation board. Admin mode is the same URL without the query string.

## Files

| File | What it is |
| --- | --- |
| `public/index.html` | The app (v47) |
| `firebase.json` | Hosting + Firestore rules wiring |
| `.firebaserc` | Project: `langages` |
| `firestore.rules` | `sessions` + `live` rules, same as shown in the app's Settings |
