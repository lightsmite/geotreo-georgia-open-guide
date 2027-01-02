# Changelog

All notable releases of the Geotreo Open Georgia Travel Dataset (`geotreo-georgia-open-guide`).

## v2027.01 (2027-01-02)

### Dataset Snapshot
- **Live places:** 1497 open places across all 12 regions of Georgia (Tbilisi: 520; Adjara: 179 Batumi, 56 Coast, 65 Mountains)
- **GeoJSON features:** 1436 geocoded points in `data/places.geojson`
- **Ready-made itineraries:** 82 curated half-day, full-day, and multi-day (2 to 10 days) itineraries in `data/itineraries.csv` and `guides/georgia-itineraries-*.md`
- **Public-transport routes:** 15 intercity and airport route guides in `data/transport-routes.csv` and `guides/georgia-routes-*.md`
- **Source-verified reference depth:** 1457 place guides, 564 place stories, 16 traditional Georgian sweets and wines, and 14 practical guide sections
- **Languages:** 4 languages (RU, EN, KA, UK) across 54 `llms/` digests and scoped per-region dumps

### Added in v2027.01
- Added flat JSON arrays `data/places-en.json` and `data/places-ru.json` (live places with coordinates, GEL price level, opening hours, travel time from Tbilisi, and canonical URLs)
- Added `data/transport-routes.csv` (15 routes with EN/RU titles, primary option, departure, travel time, GEL fare, summaries, and URLs)
- Added `data/itineraries.csv` (82 itineraries with EN/RU names, region, days, transport mode, stop counts, and URLs)
- Added 12 additional standalone EN & RU Markdown guides: itineraries, mandatory entry insurance, New Year holidays, what to bring back, closed & seasonal places, and winter in Georgia (20 guides total)
- Added community data correction template (`.github/ISSUE_TEMPLATE/correction.md`) and `CHANGELOG.md`
- Upgraded `README.md` with dynamic regional/zone counts, complete EN/RU canonical hub links, and Python + `jq` examples
