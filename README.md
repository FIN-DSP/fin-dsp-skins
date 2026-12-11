# fin-dsp-skins

Winamp (.wsz) and QMMP skins for the FIN-DSP MOD Radio player.

Skins live in `skins/`. The player reads the list live from this repo
(GitHub tree API, `skins/index.json` as fallback), so a skin dropped in
`skins/` shows up in the player's skin picker without a page rebuild.
The player loads the .wsz straight from this repo and dresses itself in
the skin's colors and main-window bitmap — the player itself stays ours.

## Adding a skin

1. Drop a `.wsz` (or `.zip`) skin file into `skins/`.
2. Add one line to `skins/index.json` with its file name and a display name.
3. That's it — the picker lists it on the next page load.

## Rules

- Only freely-shareable skins go here. A skin you made, a skin released
  as freeware, or a skin whose author allows redistribution. No commercial
  or ripped skins.
- Winamp 2 / classic (.wsz) skins and QMMP skins are the same format —
  QMMP's skinned UI loads Winamp 2 .wsz files. Modern (Winamp 3) skins
  (.wal) are a different format and are not supported.
- The seed skin, FIN-DSP Classic, is our own drawing — a green-on-black
  Winamp-classic homage, no Winamp artwork copied.

Live list: https://raw.githubusercontent.com/FIN-DSP/fin-dsp-skins/main/skins/index.json
