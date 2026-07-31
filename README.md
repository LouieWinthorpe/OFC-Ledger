# OFC Ledger

A private-use, installable Progressive Web App for keeping a three-player OFC points ledger.

## Publish with GitHub Pages

1. Sign in to GitHub and create a new public repository named `ofc-ledger`.
2. Open the repository and choose **Add file → Upload files**.
3. Upload the CONTENTS of this folder:
   - `index.html`
   - `manifest.webmanifest`
   - `service-worker.js`
   - `.nojekyll`
   - the `icons` folder
4. Commit the files to the `main` branch.
5. Open **Settings → Pages**.
6. Under **Build and deployment**, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/(root)`
7. Save. GitHub will display the live site address after deployment.

The address will normally be:
`https://YOUR-GITHUB-USERNAME.github.io/ofc-ledger/`

## Install on iPhone

Open the address in Safari, tap Share, choose **Add to Home Screen**, enable **Open as Web App** if offered, then tap Add.

## Install on Android

Open the address in Chrome, open the menu, and choose **Install app** or **Add to Home screen**.

## Storage and privacy

The ledger data stays in local browser storage on each individual device. It is not uploaded to GitHub and is not shared between players.
