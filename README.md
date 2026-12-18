# Monumenta Static Data

Static JSON data consumed by MonumentaAddons.

## Files

- `splits/content-splits.v1.json`: Dynamic content split definitions for bosses, strikes, dungeons, raids, hunts, and SKR rooms.
- `skr/riddles.v1.json`: Dynamic SKR riddle locations and accepted riddle text variants.
- `tov/treasures-of-viridia.v1.json`: Known Treasures of Viridia candidate locations.
- `translator/glossary.v1.json`: Translator glossary of words that should never be translated (replaced with `__KEEP<index>__` before API calls).
- `alerts/alerts.v1.json`: Chat alert definitions. Each alert has an id/displayName, the text to display when triggered, and a list of chat message triggers (compared against stripped chat messages).
- `charms/zenith-charms.v1.json`: Zenith Charm noun-to-vanilla-item mappings, rarity colors, CP budgets, effect rarity budget costs, and charm type multipliers.
- `dungeons/dungeon-trackers.v1.json`: Per-dungeon counter definitions and chat regex/exact triggers for the Dungeon Tracker HUD overlay.
- `worlds/worlds.v1.json`: Monumenta internal world IDs mapped to display names, POI types, and regions.

## Formatting

All JSON files are formatted with [Prettier](https://prettier.io/) using the settings in `.prettierrc` (2 spaces, 80 columns, LF line endings).

```sh
npm install
npm run format        # rewrite JSON files in place
npm run format:check  # verify formatting without writing
```

Run `npm run format` before committing changes to any JSON file.
