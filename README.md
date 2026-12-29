<p align="center"><img src="assets/banner.svg" width="100%" alt="Latvia: 6,033 API endpoints for AI agents. agentpopulation.com."></p>

# Latvia API endpoints

**6,033 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 39 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Latvia_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 6,033.

Selection rule: rows where `country` is `LV` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Latvia_API_Endpoints_AgentPopulation_part01.csv.gz` | 6,033 |
| `data/Latvia_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Latvia_API_Services_AgentPopulation.csv` | 39 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Riga Technical University (ArcGIS Online) | services.arcgis.com | 1,674 |
| data.stat.gov.lv | data.stat.gov.lv | 1,538 |
| data.gov.lv | data.gov.lv | 656 |
| Riga City Council (ArcGIS Online) | services-eu1.arcgis.com | 581 |
| Vides aizsardzības un reģionālās attīstības ministrija (ArcGIS Online) | services9.arcgis.com | 330 |
| Kuldīgas novada pašvaldība (ArcGIS Online) | services-eu1.arcgis.com | 244 |
| statistika.spkc.gov.lv | statistika.spkc.gov.lv | 111 |
| Jūrmalas valstspilsētas pašvaldība (ArcGIS Online) | services-eu1.arcgis.com | 99 |
| Tālmācības vidusskolas “Vidusskola.com” (ArcGIS Online) | services4.arcgis.com | 93 |
| Saldus novada pašvaldība (ArcGIS Online) | services-eu1.arcgis.com | 78 |

## Examples

- [Depths](https://geolatvija.lv/api/v1/atom/b12ebcd3-5882-494d-951d-b96d1085c4c2/serviceatoma) · geolatvija.lv · 2026-12-16
- [Forest area and standing timber in forests of Latvia by forest ownership form 19](https://data.stat.gov.lv/api/v1/en/OSP_PUB/NOZ/ME/MEP/MEM030) · data.stat.gov.lv · 2026-12-16
- [Veselibas centri Riska zonas](https://services.arcgis.com/DIKWh1SUr7cpgam6/arcgis/rest/services/DRO%C5%A0%C4%AABAS_ANAL%C4%AAZE_R%C4%AAGA_WFL1/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Riga Technical University (ArcGIS Online) · 2026-12-17
- [Mikromobilitātes rīku ierobežojumi](https://services-eu1.arcgis.com/JzVauvrMa89dBJ9D/arcgis/rest/services/Toyota_velomaratons_2026/FeatureServer/13/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Riga City Council (ArcGIS Online) · 2026-12-19
- [MSP 3 7 INFRA pts](https://services9.arcgis.com/AW5pFI46lnz0wQIw/arcgis/rest/services/MSP03_skats/FeatureServer/3/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Vides aizsardzības un reģionālās attīstības ministrija (ArcGIS Online) · 2026-12-19

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 5,997, xml 34, csv 2.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
