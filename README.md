# Shift — Training Log

A phone-friendly workout tracker for the strength + hockey plan, with movement-prep prompts, workout logging, recovery check-ins, rule-based progression suggestions, training-week-aware set/effort prescriptions, ACSM-informed progression suggestions with references, and deload/recovery nudges, an optional easy-aerobic logger, and a custom Shift app icon. Set progression waits for training exposure as well as calendar time. Upper sessions include low-load band external rotations for gradual shoulder capacity; modify or omit if symptomatic or not appropriate for prior injury. No build step or dependencies are required. Keep `index.html`, `manifest.webmanifest`, `sw.js`, `icon.png`, `icon-192.png`, and `icon-180.png` together in the repository root.

## Data and privacy

Workout data is saved in the browser's local storage on the device where the app is used. The app does not transmit training data to GitHub Pages or a backend. GitHub contains the app's source code and version history, not your log. Browser data can be lost if site data is cleared, so use **Settings → Download backup (JSON)** periodically. Restore via **Settings → Import backup**.

## Run locally

Open `index.html` in a modern browser. For the best phone experience, use the hosted HTTPS GitHub Pages URL below.

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `shift-training-log`). Choose **Public** if using GitHub Free Pages, or check your account's Pages availability for private repositories.
2. Upload `index.html` and `README.md` to the repository root, or push this folder's contents using Git.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then save.
6. Wait for the Pages deployment to complete. The site URL will appear in the Pages settings, usually `https://YOUR-USERNAME.github.io/REPOSITORY/`.
7. Open the HTTPS URL on your phone. On iPhone, use Safari's Share menu → **Add to Home Screen**. On Android, use the browser menu → **Install app** or **Add to Home screen**.

## Version history and restoring a change

Commit changes to `index.html` to preserve versions. In GitHub, open **History** on the file to inspect previous commits. To undo a change, use **Revert** on the relevant commit, or restore the prior file contents and commit that as a new change. A new commit will trigger a Pages redeployment. The app's service worker uses a versioned cache; when changing the app shell, increment the cache name in `sw.js` (for example, `shift-static-v2` to `shift-static-v3`) so installed copies fetch the new files. On a phone, fully close and reopen the installed app, then reload. If it remains stale, open the Pages URL in the browser and reload, or remove and re-add the Home Screen install. Export your local log before removing site data or resetting the browser.

## Important storage behavior

- Browser storage is scoped to the exact site origin and browser profile. The GitHub Pages URL stores data separately from a local file URL and from any custom domain.
- Hosting the app does not make the data private from someone who can access the same unlocked phone/browser profile; it only means the app itself does not upload the log.
- Moving to a new URL, browser, or phone does not automatically move logs. Export a JSON backup before making that change and import it from the new app location.
- Clearing browser/site storage can permanently erase unexported logs.
