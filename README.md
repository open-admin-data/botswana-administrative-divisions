# Botswana Administrative Divisions / Botswana



## Overview

| Item | Details |
|------|---------|
| District | 17 |
| Sub-district | 28 |
| Locality | 519 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/bw](https://openadmindata.org/bw/) |
| API | [openadmindata.org/api/bw](https://openadmindata.org/api/bw/) |
| Flag | [PNG](https://onlygames.me/flags-png/bw/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Botswana National Anthem MP3](https://onlygames.me/national-anthems/bw/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/bwa) · [Population](https://nationdata.org/population/country/bwa) — via [NationData.org](https://nationdata.org) |

## Browse by District

| # | District | Sub-districts | Localitys | Link |
|---|----|----|----|------|
| 1 | CENTRAL | 5 | 159 | [Browse](divisions/central/) |
| 2 | CHOBE | 1 | 11 | [Browse](divisions/chobe/) |
| 3 | FRANCISTOWN | 1 | 1 | [Browse](divisions/francistown/) |
| 4 | GABORONE | 1 | 1 | [Browse](divisions/gaborone/) |
| 5 | GHANZI | 2 | 28 | [Browse](divisions/ghanzi/) |
| 6 | JWANENG | 1 | 1 | [Browse](divisions/jwaneng/) |
| 7 | KGALAGADI | 2 | 36 | [Browse](divisions/kgalagadi/) |
| 8 | KGATLENG | 1 | 22 | [Browse](divisions/kgatleng/) |
| 9 | KWENENG | 2 | 59 | [Browse](divisions/kweneng/) |
| 10 | LOBATSE | 1 | 1 | [Browse](divisions/lobatse/) |
| 11 | NORTH EAST | 1 | 45 | [Browse](divisions/north-east/) |
| 12 | NORTH WEST | 3 | 52 | [Browse](divisions/north-west/) |
| 13 | ORAPA | 1 | 1 | [Browse](divisions/orapa/) |
| 14 | SELIBE PHIKWE | 1 | 1 | [Browse](divisions/selibe-phikwe/) |
| 15 | SOUTH EAST | 1 | 8 | [Browse](divisions/south-east/) |
| 16 | SOUTHERN | 3 | 92 | [Browse](divisions/southern/) |
| 17 | SOWA TOWN | 1 | 1 | [Browse](divisions/sowa-town/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-district.json](data/all-district.json) | JSON | All 17 district records |
| [all-sub_district.json](data/all-sub_district.json) | JSON | All 28 sub-district records |
| [all-locality.json](data/all-locality.json) | JSON | All 519 locality records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-district.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['sub_district']} sub-districts")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-district.json", "utf-8"));
console.log(`Total: ${data.length} districts`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=district, 2=sub-district, 3=locality |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{district-slug}/
divisions/{district-slug}/{sub_district-slug}/
```

Localitys are listed inline in each sub-district's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-district links
- [Per-district data](docs/llms-full/) — Full data by district

## Citation

```
Botswana Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/botswana-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
