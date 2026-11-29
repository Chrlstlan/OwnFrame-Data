# Notice — Data Sources and Attribution

This repository contains game data for Digital Extremes' game Warframe,
restructured for OwnFrame's use. Nothing in this repository is official
Warframe content.

## Sources

| Data | Source |
|---|---|
| Item names, descriptions, stats, recipes, mod data | Digital Extremes official Public Export (`content.warframe.com/PublicExport`) |
| Item images | Digital Extremes official Public Export image CDN (`content.warframe.com/PublicExport`) |
| Drop tables (missions, enemies, relics) | Digital Extremes official drop data |
| Tradable item slugs | [warframe.market](https://warframe.market) public item data |
| Slot polarities (`data/polarities.json`) | Community-maintained item snapshot (polarity data only) |
| Per-locale name overlays | Digital Extremes localized Public Exports, plus community corrections |
| Vendor offers, syndicate ranks and rank-up costs (`data/vendors/`, `data/syndicates/`) | Partly recorded in game, partly taken from the [Warframe Wiki](https://wiki.warframe.com) (facts only, no wiki text) |

## Trademarks

Warframe, the Warframe logo, and all related names and assets are trademarks or
copyrights of Digital Extremes Ltd. This project is unaffiliated with and not
endorsed by Digital Extremes Ltd.

## Licensing

- Game-derived data files (`data/`, `i18n/`): see [LICENSE.md](LICENSE.md)
- Schemas and repository configuration (`schema/`): MIT, see [LICENSE.md](LICENSE.md)