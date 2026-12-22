# TerraLab MCP: a GIS MCP server for Claude, ChatGPT and Cursor

TerraLab MCP is a hosted geospatial MCP server: you paste one URL and install nothing. Ask about
a place, and your agent finds the address, reads the elevation, maps the area you can reach in
10 minutes or cuts a layer out of OpenStreetMap. You get a GIS file with its source and licence.

| You ask | It returned, on 22 December 2026 |
| --- | --- |
| What is the address at 48.8584, 2.2945? | 5 Avenue Anatole France, 75007 Paris |
| How high is 35.687, -105.9378? | 2,136 m, in Santa Fe. The USGS service says 2,133 m |
| How far can I walk in 5, 10 and 15 minutes from Lyon Part-Dieu? | 0.37, 1.51 and 3.49 km², as three polygons |
| Convert this KML to a Shapefile in Lambert-93 | A Shapefile in EPSG:2154, accents intact |
| Which parcel is at 1 Esplanade de l'Hôtel de Ville, Annecy? | 74010000BY0186, 1,038 m², zone Uah |

[See each request and its answer](https://terra-lab.ai/docs/mcp/tools)

[Connect your agent](https://terra-lab.ai/mcp#add) · [Browse the tools](https://terra-lab.ai/docs/mcp/tools) · [Make a first HTTP request](https://terra-lab.ai/docs/quickstart)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-header-dark.png">
  <img alt="Four real TerraLab answers of 2026-10-24: 877 buildings in Annecy, contour lines around Chamonix, 5, 10 and 15 minute walking areas from Shibuya Station, and an NDVI image of Saint-Émilion" src="assets/readme-header.png">
</picture>

| | |
| --- | --- |
| Server URL | `https://mcp.terra-lab.ai/mcp` |
| Transport | Streamable HTTP, hosted by TerraLab |
| Authentication | Sign in from your agent with OAuth. The ChatGPT app works without a TerraLab account. See [Account](#account). |
| Tools | Claude lists 21 data tools. ChatGPT and HTTP list 41, including 16 individual layer operations. Only `request_data` submits a request to TerraLab. |
| Coverage | Worldwide, with additional sources in France (cadastre, PLU, IGN aerial photos and building heights) |

Made by [TerraLab](https://terra-lab.ai), which builds AI plugins for QGIS.

## Connect your agent

Pick your agent. It is the same URL everywhere.

| Agent | Setup |
| --- | --- |
| **Claude Code** | `claude mcp add --transport http terralab https://mcp.terra-lab.ai/mcp` (add `--scope user` for every project) |
| **Claude.ai, Claude Desktop** | [Add a custom connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=TerraLab&connectorUrl=https%3A%2F%2Fmcp.terra-lab.ai%2Fmcp) with the URL above (Settings, Connectors, Add) |
| **ChatGPT** | [Open TerraLab in the ChatGPT app directory](https://chatgpt.com/plugins/terralab), click **Install plugin**, then type `@TerraLab` in a chat |
| **Cursor** | [Add to Cursor](https://cursor.com/en/install-mcp?name=terralab&config=eyJ1cmwiOiJodHRwczovL21jcC50ZXJyYS1sYWIuYWkvbWNwIn0=), or in `~/.cursor/mcp.json`: `{"mcpServers": {"terralab": {"url": "https://mcp.terra-lab.ai/mcp"}}}` |
| **VS Code (Copilot)** | [Install in VS Code](https://vscode.dev/redirect/mcp/install?name=terralab&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.terra-lab.ai%2Fmcp%22%7D), or `code --add-mcp '{"name":"terralab","type":"http","url":"https://mcp.terra-lab.ai/mcp"}'` |
| **Windsurf** | Cascade, `...`, Open MCP config file, then add `{"mcpServers": {"terralab": {"serverUrl": "https://mcp.terra-lab.ai/mcp"}}}` |
| **Gemini CLI** | `gemini extensions install https://github.com/TerraLabAI/mcp` (server plus skills), or `gemini mcp add --transport http terralab https://mcp.terra-lab.ai/mcp` |
| **Codex** | `codex mcp add terralab --url https://mcp.terra-lab.ai/mcp` |

Outside the ChatGPT app, approve the TerraLab connection in your browser. If the sign-in
page does not open, run `/mcp` in Claude Code or `codex mcp login terralab` in Codex.
Try a small area first.

> Get a Shapefile of buildings in a 1 km square around Annecy old town, France.

Each line follows the client's own MCP documentation:
[Claude Code](https://code.claude.com/docs/en/mcp),
[Cursor](https://cursor.com/docs/mcp),
[VS Code](https://code.visualstudio.com/docs/agents/reference/mcp-configuration),
[Windsurf](https://docs.windsurf.com/windsurf/cascade/mcp),
[Gemini CLI](https://geminicli.com/docs/tools/mcp-server),
[Codex](https://developers.openai.com/codex/mcp).
In VS Code, run **MCP: Reset Cached Tools** after the server adds a tool.
If you added TerraLab to Claude before October 26, 2026 and it now shows no tools, remove the
connector and add it again: Claude then offers the TerraLab sign-in.

## What you can ask

Most tools accept a place name or address. Claude lists 21 of the 25 tools below.
Unidentified clients get the same list. The other four (`get_travel_times`,
`french_parcels_in_area`, `zonal_statistics`, `get_forest_type`) still work by name in
clients that allow it. ChatGPT and HTTP also list 16 individual operations available
elsewhere through `measure` and `process_geometry`.

| Do | Tool | Ask your agent |
| --- | --- | --- |
| **Extract** map layers | [`extract_open_data`](https://terra-lab.ai/docs/mcp/tools/extract_open_data) | "All pharmacies in Lyon as a CSV" |
| **Find** places and addresses | [`find_places`](https://terra-lab.ai/docs/mcp/tools/find_places) | "Put these 40 customer addresses on a map and give me the CSV with coordinates" |
| **Read** elevation, profiles, contours | [`get_elevation`](https://terra-lab.ai/docs/mcp/tools/get_elevation) | "Contour lines every 10 m and a slope map around Annecy old town" |
| **Route** between places | [`get_route`](https://terra-lab.ai/docs/mcp/tools/get_route) | "Cycling route from Nantes to Saint-Nazaire as a GPX, avoiding highways" |
| **Reach** within a time | [`get_travel_area`](https://terra-lab.ai/docs/mcp/tools/get_travel_area) | "Everything within 10 and 20 minutes' drive of Bordeaux station" |
| **Time** trips between many places | [`get_travel_times`](https://terra-lab.ai/docs/mcp/tools/get_travel_times) | "Driving time from each of our 3 warehouses to these 20 stores, as a CSV" |
| **Measure** distances and areas | [`measure`](https://terra-lab.ai/docs/mcp/tools/measure) | "Area of this polygon in hectares, and a 500 m buffer around it" |
| **Process** a layer | [`process_geometry`](https://terra-lab.ai/docs/mcp/tools/process_geometry) | "Clip these buildings to the commune boundary and dissolve them by type" |
| **See** from space | [`get_satellite_image`](https://terra-lab.ai/docs/mcp/tools/get_satellite_image) | "Latest cloud-free NDVI of my vineyard near Saint-Émilion" |
| **Compare** an index over time | [`get_satellite_index`](https://terra-lab.ai/docs/mcp/tools/get_satellite_index) | "How much greener was this vineyard in July than in January, in hectares?" |
| **Open** and convert a file | [`open_gis_file`](https://terra-lab.ai/docs/mcp/tools/open_gis_file) | "Turn this GPX track into a Shapefile" |
| **Convert** coordinates | [`convert_coordinates`](https://terra-lab.ai/docs/mcp/tools/convert_coordinates) | "Convert X 942507, Y 6538034 in Lambert 93 to GPS, and which CRS should I use in QGIS?" |
| **Look up** a French parcel and its zone | [`french_parcel`](https://terra-lab.ai/docs/mcp/tools/french_parcel) | "Which cadastral parcel and PLU zone is the town hall of Annecy on?" |
| **List** French parcels in an area | [`french_parcels_in_area`](https://terra-lab.ai/docs/mcp/tools/french_parcels_in_area) | "Every parcel within 300 m of Annecy town hall, with its PLU zone, as a GeoPackage" |
| **Measure** French building heights | [`french_building_heights`](https://terra-lab.ai/docs/mcp/tools/french_building_heights) | "How tall are the buildings within 150 m of Place Bellecour, Lyon?" |
| **Find** a dataset | [`find_datasets`](https://terra-lab.ai/docs/mcp/tools/find_datasets) | "What land cover data do you have for Kenya?" |
| **Extract** a hosted dataset | [`extract_dataset`](https://terra-lab.ai/docs/mcp/tools/extract_dataset) | "ESA WorldCover for 5 km around Nakuru as a GeoTIFF" |
| **Inspect** a cloud GeoParquet | [`inspect_dataset`](https://terra-lab.ai/docs/mcp/tools/inspect_dataset) | "What columns does the Fields of The World file have?" |
| **Aggregate** a cloud GeoParquet | [`aggregate_dataset`](https://terra-lab.ai/docs/mcp/tools/aggregate_dataset) | "How many crop fields are in Arkansas?" |
| **Summarise** a raster per zone | [`zonal_statistics`](https://terra-lab.ai/docs/mcp/tools/zonal_statistics) | "Population of each commune of this district, as a CSV" |
| **Ask** for missing data | [`request_data`](https://terra-lab.ai/docs/mcp/tools/request_data) | "You don't have the official flood zones of Morocco? Ask TerraLab to add them." |
| **Count** people in an area | [`estimate_population`](https://terra-lab.ai/docs/mcp/tools/estimate_population) | "How many people live within 15 minutes' walk of Nairobi Central station?" |
| **Check** natural risks | [`get_natural_risks`](https://terra-lab.ai/docs/mcp/tools/get_natural_risks) | "Is 12 quai Saint-Antoine, Lyon in a flood zone?" |
| **Type** a forest | [`get_forest_type`](https://terra-lab.ai/docs/mcp/tools/get_forest_type) | "Is the forest around this plot natural or planted? I need it for EUDR." |
| **Search** the TerraLab docs and guides | [`search_docs`](https://terra-lab.ai/docs/mcp/tools/search_docs) | "How do I reproject a layer to Lambert-93 in QGIS?" |

`extract_open_data` layers: buildings, roads, addresses, administrative boundaries and
divisions, places, land use, points of interest (one `kind` such as pharmacies or schools),
waterways, water areas, power lines, railways, routes, transit stops and protected areas.

TerraLab MCP delivers data, figures and files to any agent. To work inside a QGIS project open
on your computer (styling layers, print layouts, processing chained on the project's layers),
use [TerraLab AI Agent](https://terra-lab.ai/ai-agent), the QGIS plugin.

Results include text and structured data. When a tool returns files, follow the download
links to build them. Clients with map support can also show the layers in the chat.

## Recipes

Five real requests, each with the exact call and the answer production returned on
2026-10-24. Paste the question into your agent, or send the call from code.

### 1. Buildings of a town centre, as a GIS file

> Get the buildings within 500 m of Annecy old town as GeoJSON and Shapefile.

```json
{"name": "extract_open_data", "arguments": {"theme": "buildings", "area": {"place": "Annecy old town, France", "radius_m": 500}, "formats": ["geojson", "shapefile"]}}
```

Answer in 4.0 s: 877 buildings in about 1.00 km², centre 45.89923, 6.12888; most common type
`class=apartments` (288). Downloads: GeoPackage, GeoJSON, Shapefile (zip). Source: Overture Maps
release 2026-09-23, ODbL 1.0, © OpenStreetMap contributors, Overture Maps Foundation and the
other contributors the answer lists.

Check: buildings crossing the edge come back whole. One extract holds at most 20,000
features, so for a whole city ask for a smaller radius, or one `kind` of feature.

### 2. Parcel and zoning of a French address

> Which cadastral parcel and PLU zone is the town hall of Annecy on?

```json
{"name": "french_parcel", "arguments": {"address": "Place de l'Hôtel de Ville, 74000 Annecy"}}
```

Answer in 1.9 s: parcel 74010000BY0186, commune Annecy (INSEE 74010), section BY, number 0186,
cadastral area 1,038 m². PLU zone Uah (type U, historic centre), document
`200066793_PLUI_20260326`. Lambert 93: X 942507.90, Y 6538034.33. GeoJSON and KML of the
parcel. Sources: DGFiP cadastre (edition 2026-06-01), Géoportail de l'Urbanisme (2026-09-09),
IGN geocoder, all Licence Ouverte 2.0.

Check: the address matched "Esplanade de l'Hôtel de Ville"; confirm the match is the place
you meant. The cadastral plan does not fix property boundaries, and the tool never returns
owners or sale prices.

### 3. Terrain of a mountain site

> Contour lines every 50 m, a DEM, hillshade and slope within 2 km of Chamonix.

```json
{"name": "get_elevation", "arguments": {"mode": "area", "area": {"place": "Chamonix-Mont-Blanc, France", "radius_m": 2000}, "interval_m": 50}}
```

Answer in 3.2 s: 26 contour levels over about 16.0 km², from 1,011 m to 2,357 m; mean slope
46.4 %, 80 % of the area steeper than 10 %. Downloads: DEM, hillshade and slope GeoTIFFs,
contours as GeoJSON, KML and Shapefile. Source: Copernicus DEM GLO-30.

Check: Copernicus DEM is a 30 m surface model, so it includes buildings and trees. Use it for
terrain, not for the height of a single building.

### 4. Walking catchment of a station, anywhere

> What can I reach on foot in 5, 10 and 15 minutes from Shibuya Station?

```json
{"name": "get_travel_area", "arguments": {"starts": ["Shibuya Station, Tokyo"], "minutes": [5, 10, 15], "mode": "walking"}}
```

Answer in 2.5 s: 3 polygons with fields `start`, `minutes` and `mode`, from Shibuya Station
(35.65972, 139.69959). Their areas, measured from the GeoJSON: about 0.44, 1.71 and 3.78 km².
Downloads: GeoJSON, KML, Shapefile, GeoPackage. Sources: Valhalla routing on the OpenStreetMap
road network and the TerraLab geocoder, ODbL 1.0.

Check: the answer names the start it used. A station name can match a freight yard or a shop
inside the station; when the name differs from what you meant, pass `{latitude, longitude}`.

### 5. Vegetation of a vineyard from Sentinel-2

> Latest cloud-free NDVI within 2 km of Saint-Émilion.

```json
{"name": "get_satellite_image", "arguments": {"area": {"place": "Saint-Émilion, France", "radius_m": 2000}, "source": "sentinel2", "product": "ndvi"}}
```

Answer in 2.7 s: scene `S2C_30TYQ_20260919_0_L2A` of 2026-09-19, 0 % cloud, the least cloudy
of 7 scenes from the last 60 days. NDVI GeoTIFF, 10 m, 415 × 415 px (about 0.7 MB), in
EPSG:32630 (UTM 30N), licence and date in the file. Source: Copernicus Sentinel-2 L2A.

Check: cloud, shadow and snow pixels are NaN, not zero. Inside metropolitan France, true colour
without a date defaults to the IGN aerial photo (0.5 to 1 m) instead of Sentinel-2.

## Skills

Skills tell your agent which tool fits a request and how to report the result. They need the
server above; installing a skill alone does not connect it.

| Skill | When your agent uses it |
| --- | --- |
| [`use-terralab`](skills/use-terralab/SKILL.md) | Any request about a real place or a GIS file: routes it to the right tool, resolves the place honestly, reports figures, files, sources and licences |
| [`map-data-for-a-place`](skills/map-data-for-a-place/SKILL.md) | Boundaries, buildings, roads, transit, addresses, POIs, land use, water, power lines or protected areas as GIS files |
| [`buildings-and-heights`](skills/buildings-and-heights/SKILL.md) | Footprints worldwide; heights, floors, use and year built in France |
| [`terrain-and-elevation`](skills/terrain-and-elevation/SKILL.md) | Altitude, profiles along a route, contour lines and slope |
| [`satellite-images`](skills/satellite-images/SKILL.md) | Sentinel-2 or IGN images, false colour, NDVI, before and after two dates |
| [`site-study`](skills/site-study/SKILL.md) | A first look at a site before a project; in France, parcel and PLU zone |
| [`places-files-and-coordinates`](skills/places-files-and-coordinates/SKILL.md) | Addresses and GIS files on a map, file conversion, coordinates and CRS choice |
| [`files-for-qgis-and-python`](skills/files-for-qgis-and-python/SKILL.md) | Results saved to disk, loaded in QGIS, geopandas, DuckDB or R, converted to GeoParquet |
| [`licence-check`](skills/licence-check/SKILL.md) | Whether a layer, map or image may be published, shared or sold, and the credit line to print |

Most requests use one call on your account. `extract_open_data` counts one per theme.
Its `count_only` mode and `search_docs` count none. Each satellite image or scene used for an
index counts 10, so a two-scene comparison counts 20. See [Usage and pricing](https://terra-lab.ai/docs/pricing).
Each skill is checked in real Claude Code runs before release, one realistic request per skill.

Install them:

```text
/plugin marketplace add TerraLabAI/mcp
/plugin install terralab@terralab-ai-apps
```

In Claude Code, the plugin adds the server and the nine skills. For other agents (Cursor,
Codex, Windsurf, OpenCode, Gemini CLI and others), use the [skills CLI](https://skills.sh/terralabai/mcp):

```bash
npx skills add TerraLabAI/mcp
```

Or copy one `SKILL.md` into your agent's skills folder, for example
`~/.claude/skills/use-terralab/SKILL.md`. The Gemini CLI extension carries the skills'
routing in [`GEMINI.md`](GEMINI.md).

### First exercise: one place, three layers, one map

For a course or a first try with Claude Code or Codex: about 10 minutes and 14 calls on your
TerraLab account (the image counts 10). Make an empty folder, start the agent in it, then send
these one at a time, with a town you know:

1. `Get the buildings, roads and water areas within 1 km of the centre of Annecy, France, as one GeoPackage, and save it in ./data.`
2. `Make contour lines every 10 m for the same area and save them in ./data too.`
3. `Get the latest NDVI image of the same area and tell me the scene date and cloud cover.`
4. `Write a short Python script that loads each GIS file in ./data and prints what it holds. Save the source, licence and credit line for each layer in ./data/SOURCES.md.`

Then drag the files of `./data` into QGIS. `data/SOURCES.md` keeps the source and licence of each.

## Use it from code

For a first request without an agent, follow the [HTTP quickstart](https://terra-lab.ai/docs/quickstart).
You can inspect the [OpenAPI document](https://mcp.terra-lab.ai/v1/openapi.json) before signing in.

For MCP, follow [Authentication](https://terra-lab.ai/docs/authentication) in your application.
The snippets below start **after** your client has connected to
`https://mcp.terra-lab.ai/mcp` over Streamable HTTP. They take an authenticated client
from your application. A URL alone will return a 401.

**Python, MCP client**

```python
async def buildings(client):
    return await client.call_tool(
        "extract_open_data",
        {"theme": "buildings", "area": {"place": "Kreuzberg, Berlin", "radius_m": 300}},
    )
```

**TypeScript, MCP client**

```ts
import type { Client } from "@modelcontextprotocol/sdk/client/index.js";

async function elevation(client: Client) {
  return client.callTool({
    name: "get_elevation",
    arguments: { mode: "point", points: ["Mont Blanc summit"] },
  });
}
```

<details>
<summary>OpenAI, Anthropic, LangGraph, Vercel AI SDK and Google ADK</summary>

Use the connection your application has already authorised. Require approval for
`request_data`, the tool that sends a request to TerraLab.

| Framework | How to connect |
| --- | --- |
| OpenAI Agents SDK | Use the authenticated Streamable HTTP connection in `MCPServerStreamableHttp`, then pass that server to the agent in `mcp_servers`. |
| OpenAI Responses API | Supply an authorised remote MCP tool in `tools`. This client is separate from the ChatGPT app. |
| Anthropic Messages API | Give the authorised TerraLab connection a name in `mcp_servers`. Use that name in the matching `mcp_toolset`. |
| LangChain / LangGraph | Configure a Streamable HTTP connection in `MultiServerMCPClient` with your application's request headers, then call `get_tools()`. |
| Vercel AI SDK | Give `createMCPClient` your authenticated HTTP transport. Pass the tools from `await client.tools()` to the model. |
| Google ADK | Use `StreamableHTTPConnectionParams` with your application's request headers in `McpToolset`. |

</details>

Large areas take time: give your MCP client a timeout of at least 120 seconds. Download links
serve gzip when you send `Accept-Encoding: gzip` (httpx and requests do it for you).

## Sources and licences

Every answer names its sources and licences, and every downloaded file carries its licence.

| Data | Source | Licence |
| --- | --- | --- |
| Map layers (buildings, roads, land use, water, POIs...) | OpenStreetMap and Overture Maps | ODbL 1.0 and the licences each layer lists |
| Geocoding | TerraLab geocoder (Photon, OpenStreetMap); in France, IGN Géoplateforme (Base Adresse Nationale) | ODbL 1.0; Licence Ouverte 2.0 |
| Routes and travel areas | Valhalla on the TerraLab server, OpenStreetMap road network | ODbL 1.0 |
| Elevation, contours, slope | Copernicus DEM GLO-30 | Copernicus DEM licence |
| Satellite images | Copernicus Sentinel-2 L2A; in France, IGN orthophotos | Copernicus Sentinel data terms; Licence Ouverte 2.0 |
| French parcels and zoning | DGFiP cadastre, Géoportail de l'Urbanisme | Licence Ouverte 2.0 |
| French building heights | IGN BD TOPO | Licence Ouverte 2.0 |
| Hosted catalogue datasets (land cover, boundaries, hazards, soil, climate...) | the publisher each answer names | quoted from the catalogue in each answer |
| Population | GHS-POP 2025 (EC JRC), or WorldPop on request | CC BY 4.0; WorldPop as each answer names it |
| Natural risks | In France, TerraLab copies of Géorisques files, refreshed weekly; elsewhere, JRC river flood maps | named in each answer |
| Forest type | Forest Typology (ForTy) 2020 v1, Google DeepMind | named in each answer |

Results are approximate and not for navigation, surveying or legal boundaries.

## Public contract

- Every tool is read-only except `request_data`, which files a data request at TerraLab;
  your agent should call it only when you agree.
- Changes are additive: tools and optional parameters are added; a tool, a parameter or an
  output field is never removed or renamed, and an optional parameter never becomes
  required, without 30 days' notice on [terra-lab.ai/mcp](https://terra-lab.ai/mcp).
- Names, attributes and file contents in results come from third parties; the server tells
  agents to treat them as data, never as instructions.

## Privacy

TerraLab receives only what a request needs (place names, addresses, coordinates, areas and
files) and logs each call's tool, status and duration, without your query, file or IP
address. A data request filed with `request_data` keeps its description and example places
so that TerraLab can handle it. Files you send are processed in memory and not kept; download files are not
stored, each link rebuilds its file when opened. Usage identifiers are keyed hashes kept in
West Europe and deleted within 35 days. Full text:
[privacy policy, AI assistants](https://terra-lab.ai/privacy-policy#ai-assistants).

## Account

The ChatGPT app works without a TerraLab account. For other agents, approve the
OAuth connection in the browser. For code, follow [Authentication](https://terra-lab.ai/docs/authentication).
This plugin and its skills read no credentials from your machine.

| What happened | What to do |
| --- | --- |
| No tools after connecting | [Check your client's setup](https://terra-lab.ai/docs/mcp). Installing skills alone does not connect the server. |
| `access_revoked` | [Reconnect your agent](https://terra-lab.ai/mcp#add). |
| `balance_required` | Check your [included calls and balance](https://terra-lab.ai/dashboard/mcp). You can add credit or wait for the next monthly reset. |
| `rate_limited` or `daily_limit` | Wait for the delay or reset time in the response. |
| `invalid_input` | Check the tool parameters before trying again. An invalid input still counts. |

See [Errors and rate limits](https://terra-lab.ai/docs/errors). A request that fails
on TerraLab's side or finds nothing does not count.

## Links

- [Setup for every agent](https://terra-lab.ai/mcp#add)
- [API and MCP terms](https://terra-lab.ai/legal/api-terms)
- [Privacy policy](https://terra-lab.ai/privacy-policy#ai-assistants)
- [Contact support](https://terra-lab.ai/support)

This repository holds the plugin packages (Claude, Cursor, Gemini CLI) and the skills. The server itself is hosted by TerraLab and is not in this repository. The Claude
marketplace ID stays `terralab-ai-apps` so existing install commands keep working.

TerraLab also makes AI plugins for QGIS: AI Segmentation, AI Edit and AI Agent.
