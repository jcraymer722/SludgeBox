# Sludge Box: put it on your iPad as an app

Your beats, songs and loops are saved on the iPad itself, not on the website.
The website only hands the app to Safari. Nothing personal is stored online.

## One-time setup (about 15 minutes, all on the iPad)

1. **Unzip.** In the Files app, tap `Sludge Box app.zip`. A folder appears.
2. **Get a free GitHub account.** In Safari go to github.com and sign up (or sign in).
3. **Make a repository.** Tap **+** (top right), then **New repository**.
   - Name: `sludgebox`
   - Public (free hosting needs this; the code isn't private, but your beats never leave the iPad)
   - Tap **Create repository**.
4. **Upload the files.** On the new repository page, tap **uploading an existing file**.
   Tap **choose your files**, open the unzipped folder, select **every file** in it, and upload.
   Scroll down and tap **Commit changes**.
5. **Turn on the website.** Tap **Settings**, then **Pages** (left menu).
   Under *Branch* choose **main** and **/(root)**, then **Save**.
   Wait 1 to 2 minutes, then refresh. It shows your address, like
   `https://YOUR-NAME.github.io/sludgebox/`.
6. **Install it.** Open that address in **Safari**. Tap **Share**, then **Add to Home Screen**, then **Add**.
7. **Open it once from the new icon while online.** After that it works offline too.

## Tips

- **No sound?** Turn off Silent mode (Control Center bell icon or side switch). The app also asks iPadOS to play through Silent mode where supported.
- **Back up your songs.** Deleting the Home Screen icon deletes its saved songs. In the Song tab, use **Save project file** now and then and keep the files in iCloud Drive.
- **Exporting MP3s:** tap **Export MP3**, then **Save**. Pick **Save to Files** or AirDrop.
- **Updating later:** upload the new `index.html` to the same repository (replace the old one), and change `sludgebox-1` to `sludgebox-2` in `sw.js`. The app updates the next time you open it online.

## Files

- `index.html`: the whole app
- `sw.js`: lets it work offline
- `manifest.webmanifest` and `icon-*.png`: the app name and icon
- `lame.min.js`: MP3 encoder (LAME via lamejs, LGPL; see `LAME-LICENSE.txt`)
