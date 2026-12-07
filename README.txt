HOME INVENTORY (standalone)
===========================

Your inventory is stored only on your iPad. The website just delivers the app.
Nothing here depends on Claude.

FILES (upload all 9, keep the names exactly)
  index.html, sw.js, manifest.webmanifest,
  icon-192.png, icon-512.png, apple-touch-icon.png,
  archivo-400.woff2, archivo-600.woff2, archivo-800.woff2

ONE-TIME SETUP ON GITHUB PAGES (free, works from Safari on the iPad)
 1. Unzip this file in the Files app (tap it once).
 2. In Safari, go to github.com and sign up or sign in.
 3. Tap "+" > New repository. Name it, for example: inventory. Choose Public.
    (Only the app's code is public. Your data never leaves the iPad.)
 4. In the new repository: "Add file" > "Upload files" > choose all 9 files > Commit changes.
 5. Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root) > Save.
 6. Wait 1 to 2 minutes. Your address will be:
      https://YOUR-USERNAME.github.io/inventory/
    Save this address in Notes. You need it to reinstall.

INSTALL ON THE IPAD
 7. Open that address in Safari > Share > Add to Home Screen > Add.
 8. Open the app from the new icon (not from Safari). It works offline from now on.

MOVE YOUR CURRENT DATA OVER
 9. In your Claude version: gear > Save backup file > Save to Files.
10. In the new app: tap "Restore from a backup" (or gear > Restore from backup) and pick that file.

KEEPING IT SAFE
 - Use gear > Save backup file now and then. The gear menu shows "Last backup".
 - Deleting the Home Screen icon deletes the data on the iPad. Your backup files are not affected.
 - Reinstall: steps 7 and 10.

UPDATING THE APP LATER
 - Upload the changed files to the same repository, and change VERSION in sw.js
   (for example inventory-v2). The app updates the next time it is opened online.
