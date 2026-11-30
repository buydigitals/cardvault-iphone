# Card Vault for iPhone

This is the same Card Vault app, packaged as an iPhone web app. You install it from Safari onto your Home Screen. After that it opens full-screen from its own icon and works without internet.

It has the same features as the Android version: cards with renaming, a 4- or 6-digit PIN, the USD/GBP/LKR balance, dark and light mode, and auto-lock. Everything is encrypted and stored only on your iPhone.

## Step 1: Put it online once (free, GitHub Pages)

The iPhone has to download the app from a secure (https) web address the first time.

1. On github.com, create a **new repository**, for example `card-vault`, and set it to **Public**. Free GitHub Pages needs a public repository. Only the app's code is public; your cards are never uploaded anywhere.
2. Click **Add file → Upload files** and upload everything in this folder: `index.html`, `sw.js`, `manifest.webmanifest`, and the `icons` folder. Commit.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch **main** and folder **/ (root)**. Click **Save**.
4. Wait 1–2 minutes. Pages then shows your address, something like `https://yourname.github.io/card-vault/`.

## Step 2: Install on the iPhone

1. Open that address in **Safari**. It must be Safari, not Chrome.
2. Tap the **Share** button (the square with an arrow), then **Add to Home Screen**, then **Add**.
3. From now on, **always open Card Vault from the Home Screen icon**. The Home Screen app keeps its own data, separate from the Safari tab.
4. Create your PIN and add your cards.

After the first launch, the app opens even in airplane mode.

## Good to know on iPhone
- **Your data lives only in the Home Screen app.** If you delete the icon, your saved cards and balance are deleted too. There's no cloud backup.
- If you only use it in a Safari tab and don't open it for a while, Safari may clear its data. Installing it on the Home Screen avoids that.
- iPhone web apps can't block screenshots or clear the clipboard automatically. To be safe, paste copied card numbers soon after copying, then copy something else.
- The app still locks whenever you leave it and after the inactivity time you choose.
- **Updating:** upload the new files to the same GitHub repository. The app picks up the update the next time you open it while online. Your cards stay.

## Want a "real" App Store-style iPhone app instead?
That needs a Mac with Xcode. With a free Apple ID, the app expires after 7 days and must be reinstalled. A paid Apple Developer account ($99/year) removes that limit. The web app above avoids all of this.
