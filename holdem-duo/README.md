# Hold'em Duo

No-limit Texas Hold'em against the computer, made for the iPhone Duo. One page, no build step.

## Put it on GitHub Pages

1. Sign in at github.com and click **New repository**. Name it `holdem-duo`, set it to **Public**, and click **Create repository**.
2. On the new repository's page, click **uploading an existing file**. Drag in everything from this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` and the whole `icons` folder. Click **Commit changes**.
3. Go to **Settings › Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder **/ (root)**, then **Save**.
4. Wait a minute or two. The address appears at the top of the Pages screen: `https://YOUR-USERNAME.github.io/holdem-duo/`.

## Add it to the home screen

1. Open that address in **Safari** on the phone.
2. Tap **•••** › **Share** › **Add to Home Screen**, keep **Open as Web App** on, and tap **Add**.

It opens full screen with its own icon, and works with no internet once it has been opened once.

## Updating

Upload the new `index.html` over the old one (Add file › Upload files, then Commit). Open the app while online and it picks up the new version; if it doesn't, close it and open it again.
If you change `sw.js` or the icons, bump `CACHE = 'holdem-duo-v1'` to `v2` in `sw.js` so phones refresh their cache.
