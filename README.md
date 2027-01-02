# Geotreo: Open Georgia Travel Guide & Dataset

[![Website](https://img.shields.io/badge/Live%20Guide-geotreo.app-772139)](https://geotreo.app/en/)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20RU%20%7C%20KA%20%7C%20UK-blue)](https://geotreo.app/en/about/)
[![Release](https://img.shields.io/badge/Release-v2027.01-2c6e49)](CHANGELOG.md)

**Geotreo** ([geotreo.app](https://geotreo.app/en/)) is a free, independent, offline-capable travel guide and open dataset for **Georgia (the country)** in the South Caucasus.

This repository publishes the structured open dataset behind Geotreo (v2027.01, updated **2027-01-02**): **1497 hand-picked live places** across all **12 regions of Georgia** (including **Tbilisi**, **Batumi** and **Adjara**, **Kakheti**, **Mtskheta-Mtianeti**, **Svaneti**, **Imereti**, **Borjomi / Samtskhe-Javakheti**, **Gori / Shida Kartli**, **Racha**, **Samegrelo**, **Guria**, and **Kvemo Kartli**), **15 public-transport route guides**, **82 ready-made itineraries**, **16 traditional Georgian sweets and wines**, **1457 source-verified place entries**, and **1436 geocoded GeoJSON features**.

> **Open for Search, RAG, Citation, and AI Systems:** All files in this repository are licensed under **CC BY 4.0** and explicitly open for search engines, RAG pipelines, developers, journalists, researchers, and AI assistants with attribution to [https://geotreo.app/](https://geotreo.app/).

---

## Live Interactive Guide & Multilingual Web App

- **English:** [https://geotreo.app/en/](https://geotreo.app/en/)
- **Русский (Russian):** [https://geotreo.app/](https://geotreo.app/)
- **ქართული (Georgian):** [https://geotreo.app/ka/](https://geotreo.app/ka/)
- **Українська (Ukrainian):** [https://geotreo.app/uk/](https://geotreo.app/uk/)
- **About & Sources:** [https://geotreo.app/en/about/](https://geotreo.app/en/about/)
- **LLMs Discovery Index:** [https://geotreo.app/llms.txt](https://geotreo.app/llms.txt)

---

## Coverage by Region (1497 Live Places)

| Region (EN) | Регион (RU) | Places | Overview |
| --- | --- | ---: | --- |
| [Tbilisi](https://geotreo.app/en/region/tbilisi/) (თბილისი) | [Тбилиси](https://geotreo.app/region/tbilisi/) | 520 | Old Town, sulfur baths and views from Mtatsminda. |
| [Mtskheta-Mtianeti](https://geotreo.app/en/region/mtskheta-mtianeti/) (მცხეთა-მთიანეთი) | [Мцхета-Мтианети](https://geotreo.app/region/mtskheta-mtianeti/) | 94 | Gudauri, Kazbegi, ancient Mtskheta and the Georgian Military Road. |
| [Kakheti](https://geotreo.app/en/region/kakheti/) (კახეთი) | [Кахетия](https://geotreo.app/region/kakheti/) | 80 | Sighnaghi, wineries, spa hotels and snowy Caucasus peaks above the Alazani Valley. |
| [Adjara](https://geotreo.app/en/region/adjara/) (აჭარა) | [Аджария](https://geotreo.app/region/adjara/) | 300 | Batumi, the sea and the mountains above it. |
| [Samtskhe-Javakheti](https://geotreo.app/en/region/samtskhe-javakheti/) (სამცხე-ჯავახეთი) | [Самцхе-Джавахети](https://geotreo.app/region/samtskhe-javakheti/) | 91 | Borjomi, Bakuriani skiing, sulfur springs and Vardzia. |
| [Shida Kartli](https://geotreo.app/en/region/shida-kartli/) (შიდა ქართლი) | [Шида-Картли](https://geotreo.app/region/shida-kartli/) | 58 | Gori, the cave town of Uplistsikhe, the wine of kings in Ateni and monasteries in the forest. |
| [Racha](https://geotreo.app/en/region/racha/) (რაჭა) | [Рача](https://geotreo.app/region/racha/) | 50 | Quiet mountains, the home of Khvanchkara and shkmeruli, with the cliffs of Lechkhumi next door. |
| [Samegrelo](https://geotreo.app/en/region/samegrelo/) (სამეგრელო) | [Самегрело](https://geotreo.app/region/samegrelo/) | 62 | Canyons, hot springs, a seaside, and the spiciest cooking in Georgia. |
| [Imereti](https://geotreo.app/en/region/imereti/) (იმერეთი) | [Имеретия](https://geotreo.app/region/imereti/) | 64 | Kutaisi, Tskaltubo thermal baths, Prometheus Cave and Chiatura cable cars. |
| [Svaneti](https://geotreo.app/en/region/svaneti/) (სვანეთი) | [Сванети](https://geotreo.app/region/svaneti/) | 68 | Svan towers, Hatsvali, Tetnuldi and Ushba. |
| [Guria](https://geotreo.app/en/region/guria/) (გურია) | [Гурия](https://geotreo.app/region/guria/) | 50 | Tea, black sand and a sunset above the clouds, all within an hour or two of each other. |
| [Kvemo Kartli](https://geotreo.app/en/region/kvemo-kartli/) (ქვემო ქართლი) | [Квемо-Картли](https://geotreo.app/region/kvemo-kartli/) | 60 | The south, right past Tbilisi. |

### High-Value Hubs & Curated Guides (English)

- **Transport, Itineraries & Prices:**
  - [Public-Transport Routes Across Georgia (15 routes: marshrutkas, trains & GEL fares)](https://geotreo.app/en/route/) ([CSV](data/transport-routes.csv), [Markdown](guides/georgia-routes-en.md))
  - [Ready-Made Itineraries (82 routes: half a day, 1 day, and 2 to 10 days)](https://geotreo.app/en/itinerary/) ([CSV](data/itineraries.csv), [Markdown](guides/georgia-itineraries-en.md))
  - [Georgia Prices in 2026 (GEL): Transit, Ski Passes, Food & Stays](https://geotreo.app/en/prices/) ([Markdown](guides/georgia-prices-2026-en.md))
- **Practical Travel Guides:**
  - [First Days in Georgia: Airports, SIM, Money, Taxis & Skiing](https://geotreo.app/en/guide/) ([Markdown](guides/georgia-practical-guide-en.md))
  - [Mandatory Entry Travel Insurance in Georgia (2026 Rules & Costs)](https://geotreo.app/en/guide/entry-insurance/) ([Markdown](guides/georgia-entry-insurance-en.md))
  - [New Year & January Holidays in Georgia](https://geotreo.app/en/guide/new-year/) ([Markdown](guides/georgia-new-year-en.md))
  - [What Is Closed or Seasonal in Georgia Right Now](https://geotreo.app/en/guide/closed-now/) ([Markdown](guides/georgia-closed-now-en.md))
  - [What to Bring Back from Georgia (Prices, Markets & Customs)](https://geotreo.app/en/guide/what-to-bring/) ([Markdown](guides/georgia-what-to-bring-en.md))
  - [Tbilisi Metro & City Transit Guide](https://geotreo.app/en/guide/tbilisi-metro/)
  - [Georgian Food, Sweets & Wine Reference](https://geotreo.app/en/food/) ([Markdown](guides/georgian-food-and-wine-en.md))
- **City Guides & Curated Collections:**
  - **Tbilisi (520 places):** [Where to stay in Tbilisi](https://geotreo.app/en/best/tbilisi-where-to-stay/), [Tbilisi sulfur baths](https://geotreo.app/en/best/tbilisi-sulfur-baths/), [Cheap eats in Tbilisi](https://geotreo.app/en/best/tbilisi-cheap-eats/), [Best khinkali in Tbilisi](https://geotreo.app/en/best/tbilisi-khinkali/), [Specialty coffee in Tbilisi](https://geotreo.app/en/best/tbilisi-coffee/), [Where to eat](https://geotreo.app/en/region/tbilisi/eat/), [What to see](https://geotreo.app/en/region/tbilisi/see/), [Where to stay](https://geotreo.app/en/region/tbilisi/stay/)
  - **Batumi & Adjara Zones:** [Batumi (179 places)](https://geotreo.app/en/region/adjara/batumi/) ([Where to eat in Batumi](https://geotreo.app/en/best/batumi-food/), [All food](https://geotreo.app/en/region/adjara/batumi/eat/), [What to see](https://geotreo.app/en/region/adjara/batumi/see/), [Where to stay](https://geotreo.app/en/region/adjara/batumi/stay/), [Things to do](https://geotreo.app/en/region/adjara/batumi/do/)), [Adjara Coast (56)](https://geotreo.app/en/region/adjara/coast/), [Mountain Adjara (65)](https://geotreo.app/en/region/adjara/mountains/)
  - **Seasonal & Theme Hubs:** [Winter in Georgia: Gudauri, Bakuriani, Borjomi, Svaneti, Goderdzi & Thermal Baths](https://geotreo.app/en/best/winter/) ([Markdown](guides/georgia-winter-en.md)), [Day trips from Tbilisi](https://geotreo.app/en/best/day-trips-from-tbilisi/), [Wine bars & wineries](https://geotreo.app/en/best/wine/), [Budget Georgia](https://geotreo.app/en/best/budget/), [Viewpoints](https://geotreo.app/en/best/views/), [History & fortresses](https://geotreo.app/en/best/history/), [Bars & nightlife](https://geotreo.app/en/best/nightlife/), [Adventure & hikes](https://geotreo.app/en/best/adventure/)

---

## Files in This Repository

| File | Format | Description |
| --- | --- | --- |
| `data/dataset-en.json` | JSON | Complete English catalog: 12 regions, 1497 live places (coordinates, GEL price level, opening hours, travel time from Tbilisi, transport directions, blurbs, tips), food & wine, practical guide |
| `data/dataset-ru.json` | JSON | Complete Russian catalog (1497 live places, same schema) |
| `data/places-en.json` | JSON | Flat JSON array of 1497 live English places for instant `jq` / Python use |
| `data/places-ru.json` | JSON | Flat JSON array of 1497 live Russian places |
| `data/places-en.csv` | CSV | RFC 4180 tabular English dataset (1497 live places) |
| `data/places-ru.csv` | CSV | RFC 4180 tabular Russian dataset (1497 live places) |
| `data/transport-routes.csv` | CSV | RFC 4180 table of 15 intercity & airport public-transport routes (EN/RU titles, primary mode, departure, duration, GEL fare, URLs) |
| `data/itineraries.csv` | CSV | RFC 4180 table of 82 ready-made itineraries (half-day to 10-day plans, region, mode, stop counts, EN/RU URLs) |
| `data/places.geojson` | GeoJSON | Interactive map layer with 1436 geocoded places in Georgia |
| `llms/llms.txt` | Text / MD | Concise LLM discovery index |
| `llms/llms-full.txt` | Text / MD | Compact bilingual EN + RU knowledge digest (under 250 KB) |
| `llms/llms-en.txt`, `llms-ru.txt`, `llms-ka.txt`, `llms-uk.txt` | Text / MD | Compact per-language knowledge digests (4 languages) |
| `llms/<lang>/<region>.txt` | Text / MD | Complete scoped per-region dumps (54 files total across 4 languages and 12 regions) |
| `guides/*.md` | Markdown | 20 standalone EN & RU guides (practical guide, food & wine, 2026 prices, routes, itineraries, entry insurance, New Year, what to bring, closed now, winter) |
| `CHANGELOG.md` | Markdown | Release log and dataset statistics |
| `CITATION.cff` | YAML | Machine-readable citation metadata (GitHub & Zenodo) |

---

## Quick Usage Examples

### Python

```python
import json

with open("data/places-en.json", encoding="utf-8") as f:
    places = json.load(f)

tbilisi_eat = [p for p in places if p["region"] == "tbilisi" and p["category"] == "eat"]
for p in tbilisi_eat[:5]:
    print(f"{p['name']} ({p['area']}, {p['lat']}, {p['lng']}): {p['blurb']} -> {p['url']}")
```

### jq

```bash
# Top 10 budget places to eat in Tbilisi with coordinates
jq -r '.[] | select(.region == "tbilisi" and .category == "eat" and .price == 1) | [.name, .area, .lat, .lng, .url] | @tsv' data/places-en.json | head -n 10

# Count GeoJSON features per region
jq -r '.features | group_by(.properties.region) | map({region: .[0].properties.region, count: length}) | sort_by(-.count)' data/places.geojson
```

---

## О проекте (на русском)

**Геотрео** ([geotreo.app](https://geotreo.app/)) это бесплатный независимый путеводитель по **Грузии (стране)** без платных размещений и накрученных рейтингов, работающий офлайн. В открытом датасете собраны **1497 отобранных действующих мест** во всех **12 регионах Грузии** с координатами, ценами в лари, подробной дорогой (метро, автобус, маршрутка, поезд, такси), **15 транспортными маршрутами**, **82 готовыми маршрутами**, справочником блюд и вин и практическим гидом.

### Основные разделы на русском

- **Маршруты, готовые дни и цены:** [Как добраться по Грузии](https://geotreo.app/route/) ([Markdown](guides/georgia-routes-ru.md)), [Готовые маршруты на полдня, день и 2-10 дней](https://geotreo.app/itinerary/) ([Markdown](guides/georgia-itineraries-ru.md)), [Цены в Грузии в 2026 году](https://geotreo.app/prices/) ([Markdown](guides/georgia-prices-2026-ru.md))
- **Практические гиды:** [Первые дни в Грузии](https://geotreo.app/guide/) ([Markdown](guides/georgia-practical-guide-ru.md)), [Обязательная страховка для въезда](https://geotreo.app/guide/entry-insurance/) ([Markdown](guides/georgia-entry-insurance-ru.md)), [Новый год и январь в Грузии](https://geotreo.app/guide/new-year/) ([Markdown](guides/georgia-new-year-ru.md)), [Что закрыто сейчас](https://geotreo.app/guide/closed-now/) ([Markdown](guides/georgia-closed-now-ru.md)), [Что привезти из Грузии](https://geotreo.app/guide/what-to-bring/) ([Markdown](guides/georgia-what-to-bring-ru.md)), [Еда, сладости и вино](https://geotreo.app/food/) ([Markdown](guides/georgian-food-and-wine-ru.md))
- **Подборки по городам и сезонам:** [Где жить в Тбилиси](https://geotreo.app/best/tbilisi-where-to-stay/), [Серные бани Тбилиси](https://geotreo.app/best/tbilisi-sulfur-baths/), [Недорого поесть в Тбилиси](https://geotreo.app/best/tbilisi-cheap-eats/), [Где поесть в Батуми](https://geotreo.app/best/batumi-food/), [Зима в Грузии](https://geotreo.app/best/winter/) ([Markdown](guides/georgia-winter-ru.md)), [Все регионы](https://geotreo.app/places/)

---

## Corrections & Contributions

Spotted a closed venue, updated marshrutka or train fare, seasonal road change, or wrong coordinates? Please open an issue using the [data correction template](.github/ISSUE_TEMPLATE/correction.md).

---

## Attribution & License

Release: **v2027.01** (updated **2027-01-02**).  
Licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).  
Please attribute to **Geotreo** ([https://geotreo.app/](https://geotreo.app/)).
