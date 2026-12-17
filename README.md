# Pixel Pal Trainer Academy

A kids' guide (ages 10–12) to playing Pixel Pal, with real screenshots from the device.
It is one static page: `index.html` plus the `img/` folder. There is no build step.

## Host it on GitHub Pages

1. Create a repository and upload `index.html`, `README.md` and the `img/` folder.
2. Open **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**,
   then pick **main** and **/ (root)**.
3. After a minute the guide is live at `https://<your-user>.github.io/<repo>/`.

## Notes

- Screenshots were taken with firmware 1.24-full39's serial `SHOT` command
  (`tools/shot.py` in the firmware workspace).
- Fonts load from Google Fonts. Without internet, the page falls back to system fonts.
- Pokémon names and characters are © Nintendo, Creatures and Game Freak. This is an
  unofficial fan guide. Sprites are from PMD SpriteCollab (CC BY-NC), so keep it non-commercial.
