# Foldbound

A paper deck-building RPG for phones: origami heroes, Slay the Spire-style card battles, Path of Exile-style support gems, WoW-style talents, TERA-style weapon forging and Pokémon-style stats and natures.

The whole game is `index.html`. The other files let you add it to your Home Screen as an app with its own icon, and play offline.

## Put it on GitHub Pages

1. Sign in at github.com and create a new **public** repository, for example `foldbound`.
2. On the new repository's page, choose **Add file → Upload files**, and upload every file in this folder (`index.html`, `sw.js`, `manifest.webmanifest`, the three `.png` icons, `.nojekyll` and this README). Commit.
   - `.nojekyll` is a hidden file. If your computer hides it, skip it — the site still works.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, branch **main**, folder **/ (root)**. Save.
4. Wait a minute or two. The page shows your address: `https://YOUR-USERNAME.github.io/foldbound/`.

## Add it to your iPhone

Open the address in **Safari**, tap **Share → Add to Home Screen**, then **Add**. It opens full screen with the paper-crane icon and works without a connection after the first visit.

## Bring your progress over

Saves live in each browser separately, so the GitHub address starts fresh. To move your progress:

1. In the old copy, open **☰ Menu → Move save → Copy save code**.
2. In the new copy, open **☰ Menu → Move save** (or **Import a save** on the title screen), paste the code and tap **Import save**.

Use the same steps to back up your progress now and then. The code is plain text, so it fits in a note or an email.

## Updating

To update the game later, upload the new `index.html` over the old one. The installed app picks up the new version the next time it is opened with a connection (close and reopen it once if you still see the old one).
