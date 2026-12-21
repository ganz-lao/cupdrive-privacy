# CupDrive privacy policy site

This folder is **not part of the Android build**. It contains the page to publish with
GitHub Pages for the Google Play "Privacy policy" URL.

## 1. Fill in the placeholders

Open `index.html` and replace:

| Placeholder | Replace with |
| --- | --- |
| `[YOUR NAME OR STUDIO]` | Your developer name as shown in Play Console |
| `[YOUR SUPPORT EMAIL]` | A real, monitored support email |
| `[EFFECTIVE DATE]` | e.g. `December 21, 2026` |
| `[YEAR]` | e.g. `2026` |

Keep the wording accurate. If you later add crash reporting, analytics or ads, update the
policy and the Play Data Safety form before releasing that version.

## 2. Publish with GitHub Pages

GitHub Pages on a public repository is free.

1. Create a new **public** repository, for example `cupdrive-privacy`.
2. Copy `index.html` to the repository root and push it:

```bash
git init
git add index.html
git commit -m "Add CupDrive privacy policy"
git branch -M main
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/cupdrive-privacy.git
git push -u origin main
```

3. In the repository: **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Branch: `main`, folder: `/ (root)`, then **Save**.
6. Wait 1–3 minutes for GitHub to publish.

Your URL will be:

```
https://<YOUR_GITHUB_USERNAME>.github.io/cupdrive-privacy/
```

Open it in a private/incognito window to confirm it is publicly accessible with no login.

## 3. Where to use the URL

- **Play Console → App content → Privacy policy** — paste the URL.
- **Play Console → Data safety** — keep the answers consistent with the policy text.
- Optionally add it to the in-app Settings/Privacy page as a link.

## 4. Data safety answers that match this policy

- Location: used for app functionality; not for advertising; not sold.
- Data is processed on-device and not uploaded to the developer.
- No account creation, so no account deletion flow is required.
- No ads, no analytics SDKs in the current version.
- Address lookup via the Android system geocoder may send coordinates to the OS geocoding
  provider; disclose this in the policy and keep the Play form consistent.