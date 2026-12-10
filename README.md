# Vietnamese Đạo Mẫu (Mother Goddess Worship) Open Cultural Heritage Dataset

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![UNESCO ICH 2016](https://img.shields.io/badge/UNESCO_ICH-2016-gold.svg)](https://ich.unesco.org/en/RL/practices-related-to-the-viet-beliefs-in-the-mother-goddesses-of-three-realms-01064)

An open, structured, trilingual (**English / Vietnamese / Simplified Chinese**) cultural heritage dataset documenting **Đạo Mẫu** — *Practices related to the Viet beliefs in the Mother Goddesses of Three Realms*, inscribed by UNESCO in 2016 as Intangible Cultural Heritage of Humanity.

Maintained by the **[ADELA Đạo Mẫu Digital Heritage Archive](https://daomau.adela.com.vn/en/)** (strictly educational & non-commercial).

---

## Live Interactive Resources

- **Official Open Dataset Portal:** https://daomau.adela.com.vn/en/dataset/ (also [Tiếng Việt](https://daomau.adela.com.vn/vi/du-lieu-mo/) · [简体中文](https://daomau.adela.com.vn/zh/dataset/))
- **Interactive 14 Sacred Shrines Map (WGS84 GPS):** https://daomau.adela.com.vn/en/map/
- **Lunar-to-Solar Festival Calendar (2026–2028, GMT+7 + `.ics`):** https://daomau.adela.com.vn/en/festivals/
- **Trilingual Cultural Glossary (18 Terms):** https://daomau.adela.com.vn/en/glossary/
- **3D Interactive Temple Sanctuary (Free Web):** https://daomau.adela.com.vn/pl/?ngu=en
- **Machine-Readable AI Knowledge Base:** https://daomau.adela.com.vn/llms-full.txt
- **Pantheon & 7-Rank Taxonomy Guide (36 Giá Đồng):** [English](https://daomau.adela.com.vn/en/heritage/dao-mau-pantheon-36-rituals-seven-ranks/) · [Tiếng Việt](https://daomau.adela.com.vn/vi/di-san/he-thong-36-gia-dong-va-7-ban-tu-phu/) · [中文](https://daomau.adela.com.vn/zh/heritage/dao-mau-pantheon-36-rituals-seven-ranks/)
- **Ceremony Roles Guide (Thanh Đồng, Cung Văn & Hầu Dâng):** [English](https://daomau.adela.com.vn/en/heritage/inside-hau-dong-ceremony-mediums-musicians-attendants/) · [Tiếng Việt](https://daomau.adela.com.vn/vi/di-san/vai-tro-thanh-dong-cung-van-va-hau-dang/) · [中文](https://daomau.adela.com.vn/zh/heritage/inside-hau-dong-ceremony-mediums-musicians-attendants/)


---

## Files Included (`v1.0.0`)

| File | Format | Contents |
| :--- | :--- | :--- |
| `daomau-heritage-dataset.json` | JSON (UTF-8) | Complete structured dataset: 22 spirits (*giá hầu*) with palace/robe hex colors & trilingual URLs, 14 historic Northern & Central Vietnamese shrines with verified WGS84 coordinates, 18 trilingual cultural glossary definitions, and 16 major lunar-solar feast days (2026–2028, GMT+7). |
| `daomau-shrines-geo.csv` | CSV (UTF-8 BOM) | Flat geospatial table of 14 historic Đạo Mẫu sanctuaries (`id, name_vi, name_en, location, palace, latitude, longitude, google_maps_url`) ready for GIS, Leaflet, Mapbox, or QGIS. |
| `CITATION.cff` | YAML | Machine-readable academic citation metadata. |

---

## Linked Open Data & Entity Alignment

- **Đạo Mẫu:** Wikidata [`Q5221505`](https://www.wikidata.org/wiki/Q5221505) · [UNESCO ICH #01064](https://ich.unesco.org/en/RL/practices-related-to-the-viet-beliefs-in-the-mother-goddesses-of-three-realms-01064)
- **Hầu Đồng / Lên Đồng:** Wikidata [`Q6711248`](https://www.wikidata.org/wiki/Q6711248)
- **Chầu Văn Music:** Wikidata [`Q5119040`](https://www.wikidata.org/wiki/Q5119040)

---

## License & Citation

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Free for academic research, digital humanities, GIS visualization, cultural journalism, and open AI evaluation benchmarks.

```bibtex
@dataset{adela_daomau_2026,
  author       = {{ADELA Đạo Mẫu Digital Heritage Archive}},
  title        = {{Vietnamese Đạo Mẫu (Mother Goddess Worship) Open Cultural Heritage Dataset}},
  year         = 2026,
  version      = {1.0.0},
  publisher    = {ADELA Building JSC},
  url          = {https://daomau.adela.com.vn/en/dataset/}
}
```
