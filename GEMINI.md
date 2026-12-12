# TerraLab

TerraLab MCP (the terralab server) gives geodata for any place: places and addresses, coordinate conversion,
open map data extracts, elevation and contours, satellite images, routes and travel-time areas, distances,
areas and buffers, GIS file reading, conversion and processing, French cadastral parcels and French building
heights.

- Pass a place name straight to the tool that needs it; most tools locate the place themselves.
- Use `find_datasets` to compare sources. For a GeoParquet collection, inspect its columns
  with `inspect_dataset`, then use `aggregate_dataset` for figures or `extract_dataset` for a layer.
- For TerraLab setup or plugin help, use `search_docs`. If no tools are connected, give
  the setup page https://terra-lab.ai/mcp#add.
- Ask before filing a data request with `request_data`. Give the user the returned request id.
- Give the user the download links and the sources and licences each result returns.
- Results are approximate and not for navigation, surveying or legal boundaries.

Workflow details live in `skills/` (use-terralab for routing, reporting and what a call counts,
map-data-for-a-place, buildings-and-heights, terrain-and-elevation, satellite-images, site-study,
places-files-and-coordinates, files-for-qgis-and-python, licence-check).
