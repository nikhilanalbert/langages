> **After downloading:** rename these three files (dotfiles don't survive the download here):
> - `firebaserc.txt` → `.firebaserc`
> - `gitignore.txt` → `.gitignore`
> - `github-workflows-firebase-deploy.yml` → `.github/workflows/firebase-deploy.yml` (create the folders)

# Soniox Live Translation — langages.web.app

Real-time captioning + translation (Soniox), with per-account **Admin** and **Viewer** modes. Live at **https://langages.web.app/**

- **Admin mode** — the whole page: start/stop, settings, saved sessions, Copy viewer link.
- **Viewer mode** — `https://langages.web.app/?mode=viewer&account=<UID>` shows only the active session's caption/translation board.
- While live, the admin page publishes to Firestore `live/<uid>`; viewers subscribe to that one document.

## Deploy

Pushing to `main` deploys automatically via the GitHub Action (`.github/workflows/firebase-deploy.yml` → Firebase Hosting, project `langages`).

One-time setup for the Action:

1. `firebase login`, then create a service account for CI: `firebase init hosting:github` in this folder and follow the prompts (it prints the JSON to paste as a secret), **or** create one in Google Cloud Console → IAM → Service Accounts for the `langages` project with the Firebase Hosting Admin role and download its JSON key.
2. GitHub repo → Settings → Secrets → Actions → add `FIREBASE_SERVICE_ACCOUNT_LANGAGES` with that JSON.
3. Push — the Action deploys `public/` to the live channel.

Manual deploy also works: `firebase deploy --only hosting,firestore:rules` (see `README_DEPLOY.md`).

## First run (Firebase Console, project `langages`)

- Authentication → enable **Anonymous** + **Google**.
- In the app: Settings → paste the `langages` project's web config → Connect Firebase; paste your Soniox API key → Save Key.

## Local preview

```bash
cd public && python3 -m http.server 8000
# open http://localhost:8000
```

## Files

| File | What it is |
| --- | --- |
| `public/index.html` | The app (single file) |
| `firebase.json` | Hosting + Firestore rules wiring |
| `.firebaserc` | Project: `langages` |
| `firestore.rules` | `sessions` + `live` rules |
| `README_DEPLOY.md` | Full deploy + console setup walkthrough |
