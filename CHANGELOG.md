# Changelog

## v72.1 · 24 Dec 2026
- 3D view: hip roofs on every building (auto-generated from the footprint, ridge at the LiDAR height), basic windows, rendered walls, concrete crossovers in the verge for the neighbours' confident driveways too, a small purple 3D house icon on the BUILD 3D VIEW button, and the coordinate system stated on the 3D view (GDA2020 / MGA Zone 56, EPSG:7856; levels m AHD) with true MGA E/N in the click readout.

## v72 · 24 Dec 2026
- New: BUILD 3D VIEW button. An interactive 3D model of the existing site from the run (LiDAR surface, contours, road, kerbs, crossovers, buildings, street trees, boundaries, services), downloadable as one HTML file. Indicative only.

## v71.1 · 8 Dec 2026
- Fix: the PDF / PNG sheet failed in the headless SITEBASE CLI since v66 ("document.getElementById is not a function" - the Align-to-lot lookup). Page lookups in the sheet code are now guarded; headless runs default to align on, or set G.sheetAlign.

## v71 · 7 Dec 2026
- Collard St feedback: neighbouring buildings now also use the LiDAR outlines (the aerial roofs lean 1-2 m, the colour trace was poor), existing contours always grey on the sheet and in the preview, the preview shows LiDAR poles / O/H lines so it updates after a point cloud is added, and LiDAR refine now names every tile the site needs, keeps tiles dropped one after another, and warns when the site or plan area isn't covered.

## v70 · 5 Dec 2026
- Kerbs checked against the LiDAR: the 0.5 m ground DEM (no cars, no canopy) gives the gutter line across every frontage run, calibrated per run to the aerial where both read cleanly. It places the kerb where the aerial is weak (trees, shadow, parked cars) and flags runs where the two disagree by more than 0.6 m. JSON schema 1.15: roads kerbs.lidar_check.

## v69 · 5 Dec 2026
- New SITE CHECK PDF output: one A4 page for the inspector - the plan cropped round the site (with scale bar and north point, using the same aerial / flood / align choices), the desktop findings (stormwater, sewer, flood, levels, frontage, buildings, power) and a tick-box checklist built from what the run found, plus notes lines.

## v68 · 5 Dec 2026
- Buildings on the subject site now come from the state's LiDAR building outlines (DoR, newest LiDAR project) instead of the aerial colour trace; neighbours stay on the aerial trace. The aerial still checks the site: a roof on the aerial that the LiDAR doesn't have (built / extended since) is kept and drawn dashed orange on V-MISC_BLDG_ROOF_CHK with a CHECK note, and LiDAR buildings with little roof under them on the aerial are noted. JSON schema 1.14: per-building source, LiDAR capture, roof-top / ground RL and height; site.building_outlines.

## v67.1 · 5 Dec 2026
- LiDAR refine now accepts compressed LAZ tiles (some ELVIS projects, e.g. Brisbane 2019, only offer LAZ) as well as LAS - decoded in the browser with laz-perf (LASzip in WebAssembly), loaded from jsDelivr the first time a LAZ is dropped.

## v67 · 4 Dec 2026
- Flood overlays: new "Flood" tick box with its own transparency slider shades the council flood, overland flow and storm tide overlays on the PDF / PNG (BCC, MBRC, Logan, Redland, Sunshine Coast, Ipswich via the ePlan relay; darker = higher risk). The site is always checked against them: a FLOOD / OVERLAND FLOW row in the feasibility box, a warning note when the site is in an overlay, and JSON schema 1.13 adds site.flood and summary.flood_verdict.

## v66 · 4 Dec 2026
- PDF / PNG plan turns to suit the lot ("Align to lot", on by default): when the lot is more than ~8° off the page axes the plan is rotated so its long edge runs along or up the page, if that plots at the same or a larger scale; text, aerial and north point turn with it (the DXF stays in true MGA).

## v65 · 4 Dec 2026
- Servicing feasibility box (bottom right of the PDF / PNG): stormwater LPOD (kerb discharge vs falls away, fill needed, usable lines behind, council pits low enough) and gravity sewer (nearest main, depth, spare fall at 1:60 with 600 mm cover). Indicative desktop check from LiDAR and open data. JSON schema 1.12 adds site.feasibility and summary stormwater_verdict / sewer_verdict.

## v64 · 3 Dec 2026
- Contours over the aerial: light grey up to 70 % aerial transparency, switching straight to the normal greys above 70 % (and with no aerial).

## v63 · 3 Dec 2026
- Contours over the aerial: no more yellow. At 0 % transparency (dark photo) contour lines are very light grey, darkening to dark grey at 20 %; above 20 % they are the normal greys, as with no aerial. Labels unchanged (dark on a white knock-out).

## v62 · 3 Dec 2026
- Three average-fall arrows spread along the lot's long dimension (each kept clear of the lot labels); with the aerial on, contours on the PDF / PNG shift from grey to yellow as the aerial transparency goes up (0 % grey, 90 % full yellow). JSON site.fall_arrow.arrows lists the arrow positions.

## v61 · 3 Dec 2026
- Minor contours dashed and major contour labels twice the size in bold; one blue average-fall arrow in the site (LiDAR plane fit, grade % along it, kept clear of the lot labels); unformed road reserves beside the site are labelled and frontages take the DCDB road name (the west frontage of 78-80 Johnston St, Bellbird Park was missing / named Johnston St); new Aerial tick box and Transparency slider put the QLD aerial under the PDF / PNG. JSON schema 1.11 adds site.unformed_road_frontages, site.fall_arrow and frontages[].formed.

## v60 · 3 Dec 2026
- Layout: the PDF / PNG / dpi / JSON / DXF buttons moved to their own OUTPUTS panel at the bottom of the page; the status text beside Generate is green while working and grey once done; the ELVIS link is yellow so it reads on the dark panel.

## v59 · 3 Dec 2026
- Optional "Refine with LiDAR" step after a run: drop the ELVIS point-cloud download (QLD classified LAS, CC BY 4.0) and the tool finds power poles (crossarm-height returns), joins road-reserve poles into inferred overhead lines on V-SERV-ELEC-POLE / V-SERV-ELEC_OVHD, warns when a line is within 5 m of the site, and rebuilds the DXF, sheet and JSON. Not Energex data. The panel names the tile(s) and opens ELVIS with the site box drawn. JSON schema 1.10 adds existing.oh_power_lidar.

## v58 · 27 Nov 2026
- Seqwater trunk mains and easements (Seqwater Network and Easement data, hosted in data/seqwater/): heavy main line, red dashed easements, red boxed labels at twice the service text size, and a warning when a main or easement is within 10 m of the site (Seqwater consent is needed for works within 5 m). JSON schema 1.9 adds existing.seqwater.

## v57 · 18 Nov 2026
- Faster on slow connections: aerial imagery as JPEG (q95, ~3x smaller than PNG), the building image cropped from the kerb image (only the edge strips downloaded), and downloads only abandoned if no data arrives for 45 s (the old 60 s cut-off re-requested slow downloads from scratch and could fail the run). Download progress shows in the status line.

## v56 · 18 Nov 2026
- Kerb anchor trace: only high-confidence kerb points are locked in (max one per 15 m), joined with straight lines parallel to the boundary, with an 8 m minimum radius on every curve - removes the lumps around trees, shadows and parked cars.

## v55 · 18 Nov 2026
- Access restriction strips (sliver lots of 1.0 m or less between the site and a road) are flagged: the road stays a frontage, the strip is labelled on the plan with a red sheet note, and the JSON (schema 1.8) records it on the frontage and in the summary.

## v54 · 26 Oct 2026
- Version stamp in the header. First GitHub Pages release.

## v53 · 23 Oct 2026
- Live Ipswich road hierarchy from ePlan (via the read-only relay). The 2014 ICC map is the fallback, and the log says so.

## v52 · 20 Oct 2026
- Ipswich road hierarchy digitised from the 2014 ICC existing road hierarchy map.

## v51 · 19 Oct 2026
- Road hierarchy and major-road frontage in the export JSON (schema 1.7) for BCC, Logan, Moreton Bay and state roads.

## v50 · 19 Oct 2026
- Side-by-side houses on one lot traced as separate buildings.

## v49 · 19 Oct 2026
- Houses straddling lot lines, outlines aligned to the building axis, blue-grey roofs.

## v48 · 18 Oct 2026
- Cream and grey roofs, driveway cut-outs.

## v47 · Oct 2026
- Address ranges (86-88 …), near-number substitution, imagery size limit fix.
