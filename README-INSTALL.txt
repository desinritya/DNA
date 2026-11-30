DNA Academy — updated installable website app (PWA)

PACKAGE CONTENTS
- index.html — latest approved DNA website, including the animated DNA-themed FAQ assistant
- manifest.webmanifest — app name, colours and install settings
- service-worker.js — app-shell caching and update handling
- icon-192.png, icon-512.png, apple-touch-icon.png — app icons

PUBLISH TO GITHUB PAGES
1. Open the desinritya / DNA GitHub repository.
2. Upload all six files in this ZIP to the repository root (same folder as the current index.html).
3. Replace the existing index.html and supporting app files when GitHub asks.
4. Commit the changes and wait for GitHub Pages to publish.
5. Open https://desinritya.github.io/DNA/ and test the website first.

INSTALL ON ANDROID
1. Open the published website in Chrome.
2. Open the three-dot menu and choose Install app (or Add to Home screen).
3. Confirm the installation.

INSTALL ON IPHONE
1. Open the published website in Safari.
2. Tap Share, then Add to Home Screen.
3. Keep the name DNA Academy and tap Add.

IMPORTANT
- This is a Progressive Web App (PWA), not a separate Play Store or Apple App Store listing.
- The website and app use the same published files. Future website updates appear in the installed app when it reconnects.
- Offline support is basic: the main app shell can be opened, but registration, external fonts/libraries, video and third-party services require internet.
- After publishing, close and reopen the installed app if it continues showing an older cached version.
