# Meliora Site Base Generator

Single-file browser tool by Meliora Engineering: type a SEQ address and get a GIS site base (DXF, PDF, PNG, JSON) built from Queensland and council open data. Indicative only — verify by survey and BYDA before design.

Live: https://mblyth88.github.io/site-base-generator/

## 3D view
After a run, **3D VIEW (Meliora only, same passcode as JSON)** shows the existing site in 3D and can download it as a single HTML file (loads three.js from cdnjs, so it needs internet). Built from the same open data as the drawing: not a survey.

## Data in this repo
`data/seqwater/` holds Seqwater's published "Network and Easement" data (trunk mains and easements), tiled for the tool. Seqwater provides it for general information and early planning or design purposes only; alignments are approximate and works near Seqwater assets need Seqwater's consent. Property addresses in the source data are not included. Refresh it when Seqwater publishes a new release.

## Refine with LiDAR (optional)
After a normal run, the "Refine with LiDAR" panel lists the 1 km QLD LiDAR tile(s) for the site and opens ELVIS (elevation.fsdf.org.au) with the site box drawn. Order the newest QLD Government point cloud (AHD), download it from the emailed link and drop the zip on the panel. The tool reads the point cloud in the browser (nothing is uploaded) and adds power poles and inferred overhead lines. These come from the State of Queensland's LiDAR (CC BY 4.0), not from Energex data: they may include streetlight poles, can miss poles under trees, and must be confirmed by BYDA and on site.
