# Pixel Pal Trainer Academy

A kids' guide (ages 10–12) to playing Pixel Pal, with real screenshots from the device.
It is one static page: `index.html` plus the `img/` folder. There is no build step.

It covers both Pixel Pals: the **round** 1.75" screen and the **square** 1.8" screen.
A switch at the top of the page picks one and is remembered in the browser. A link can
choose it too: `index.html?device=square` or `index.html?device=round`.

## Host it on GitHub Pages

1. Create a repository and upload `index.html`, `README.md` and the `img/` folder.
2. Open **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**,
   then pick **main** and **/ (root)**.
3. After a minute the guide is live at `https://<your-user>.github.io/<repo>/`.

## Notes

- Screenshots were taken with the firmware's serial `SHOT` command (`tools/shot.py` in
  the firmware workspace): round screens in `img/` on 1.24-full41 (`settings-display.png` on 1.24-full42h; `settings-game.png` and
  `star-*.png` on 1.24-full43), square screens in `img/sq/` on 1.24-full42f and 42g (`settings-game.png` and `star-*.png` on 1.24-full43). A picture with no square version stays round in square mode,
  labelled "Same on square".
- Fonts load from Google Fonts. Without internet, the page falls back to system fonts.
- Pokémon names and characters are © Nintendo, Creatures and Game Freak. This is an
  unofficial fan guide. Sprites are from PMD SpriteCollab (CC BY-NC), so keep it non-commercial.
