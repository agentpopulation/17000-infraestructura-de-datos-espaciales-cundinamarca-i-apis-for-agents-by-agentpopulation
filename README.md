<p align="center"><img src="assets/banner.svg" width="100%" alt="Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online): 17,153 API endpoints for AI agents. agentpopulation.com."></p>

# Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online) API endpoints

**17,153 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Infraestructura_de_Datos_Espaciales_Cundinamarca_IDEC_ArcGIS_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 17,153.

Selection rule: rows of one service, `Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online)` (https://services7.arcgis.com/lsxbLWF2l19Rmhqj); rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-19 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Infraestructura_de_Datos_Espaciales_Cundinamarca_IDEC_ArcGIS_API_Endpoints_AgentPopulation_part01.csv.gz` | 17,153 |
| `data/Infraestructura_de_Datos_Espaciales_Cundinamarca_IDEC_ArcGIS_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Infraestructura_de_Datos_Espaciales_Cundinamarca_IDEC_ArcGIS_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online) | services7.arcgis.com | 17,153 |

## Examples

- [Ciclorrutas Proyectadas (57.513 m)](https://services7.arcgis.com/lsxbLWF2l19Rmhqj/arcgis/rest/services/Ciclorrutas_Contrato_57_de_2016_Integraci%C3%B3n_con_Bogot%C3%A1/FeatureServer/4/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online) · 2026-12-19
- [Administrativo P Sesquile25K](https://services7.arcgis.com/lsxbLWF2l19Rmhqj/arcgis/rest/services/Sesquil%C3%A9%20Escala%2025000/FeatureServer/30/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online) · 2026-12-19
- [Puente L](https://services7.arcgis.com/lsxbLWF2l19Rmhqj/arcgis/rest/services/Cogua%20Rinc%C3%B3n%20Santo%20Escala%202000/FeatureServer/17/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online) · 2026-12-25
- [Metadato Imagenes Carmen de Carupa25K](https://services7.arcgis.com/lsxbLWF2l19Rmhqj/arcgis/rest/services/Carmen%20de%20Carupa%20Escala%2025000/FeatureServer/44/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online) · 2026-12-25
- [Cerca](https://services7.arcgis.com/lsxbLWF2l19Rmhqj/arcgis/rest/services/CartBasica2000_Chipaque_CP_Llano_FL/FeatureServer/9/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · Infraestructura de Datos Espaciales Cundinamarca IDEC (ArcGIS Online) · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 17,153.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
