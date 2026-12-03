# side

The sidebar's Spaces list, with color dots and without the "Search or run" row
above it. A clone of Herdr's shipped `sheet-side` (0.1.19, recorded in
`mod.json`) with that row removed from `spaceList` in `main.js`.

## Use

`layouts/pcheng.json` places it in the `spaces` block with `"part": "spaces"`.
Its popup menus (space and machines) still open the shipped `sheet-side`.

## Notes

- Clones are never updated: a change to the shipped `sheet-side` has to be
  copied over by hand. Diff against `~/.config/herdr-app/mods/sheet-side/`.
