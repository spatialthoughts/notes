# Web Mapping

**Summary**: Notes on web mapping libraries, tools, and interactive visualizations.
**Last updated**: 2026-12-16

---

## 2026

- [Living Boston](https://github.com/RealMithrandir/living-boston): MIT-licensed WebGL digital twin of Boston built with Three.js and TypeScript, rendering a 3D city from open data (city 3D model, USGS LiDAR, OpenStreetMap, Overture) with live MBTA transit, aircraft, tides and weather. Includes a pipeline to build other cities. Related: [[Urban_Planning]], [[Data]]. Keywords: 3D city, digital twin, three.js, open data, live transit, Boston

- [OpenGeoWorld](https://github.com/perezjoan/opengeoworld): MIT-licensed browser app by Urban Geo Analytics that builds an interactive 3D city for any location from open data (OpenStreetMap, IGN, USGS) with three.js, no API key or server. Exports GLB, GeoJSON and 3D Tiles. Related: [[Urban_Planning]], [[Data]]. Keywords: 3D city, OpenStreetMap, three.js, 3D Tiles, browser, digital twin

- [TerraServe](https://terraserve.io/): Rust-based OGC map server that turns satellite imagery and map data into WMS, WMTS, and TMS tiles for any GIS client, with custom implementations of reprojection, tiling, and styling that skip GDAL, MapServer, and GeoServer entirely, in a 146MB footprint. Related: [[CNG]]. Keywords: web mapping, Rust, OGC, WMS, WMTS, map server, cloud-native

- [Treinenradar](https://treinen.pointiful.com/): Real-time train tracking map for Dutch railways, showing live train positions, searchable train lists, and delay information on an interactive map. Related: [[Cartography]]. Keywords: web mapping, live tracking, trains, Netherlands, realtime, transit

- [Where the Shadow Fell](http://eclipses.bogachev.fr/): Interactive visualization mapping all 11,898 solar eclipses between 2000 BCE and 3000 CE, showing each eclipse's path of totality and enabling exploration by type, time period, and the saros and inex predictive cycles. Related: [[Cartography]]. Keywords: web mapping, astronomy, eclipse, visualization, saros, interactive

- [Eclipse Explorer](https://eclipse.alokm.com/solar/2026-08-12): Interactive web tool for exploring solar and lunar eclipse events, showing path and timing details for a given eclipse date — this link points to the August 12, 2026 total solar eclipse. Related: [[Cartography]]. Keywords: web mapping, astronomy, eclipse, interactive, visualization

- [Morphocode Explorer](https://explorer.morphocode.com/map): Interactive browser-based tool for urban data analysis, letting users measure urban indicators and explore site conditions in real-time by dragging a circular pedshed overlay across data layers. Built with Mapbox GL JS for 60fps rendering, with datasets prepared via Python/Jupyter. [Making of](https://morphocode.com/the-making-of-morphocode-explorer/) Related: [[Urban_Planning]], [[Python]], [[Data]]. Keywords: web mapping, urban planning, Mapbox GL JS, Python, Jupyter, interactive, urban data

- [spatial-access-measures](https://github.com/developmentseed/spatial-access-measures): Web map using DuckDB-WASM and GeoParquet for in-browser SQL queries and filtering of Statistics Canada spatial access measures (transit, cycling, and walking accessibility to jobs, schools, and services). No server backend required — everything runs in the browser. [Demo](https://developmentseed.org/spatial-access-measures/) Related: [[DuckDB]], [[CNG]], [[Tools]]. Keywords: DuckDB-WASM, GeoParquet, deck.gl, in-browser SQL, accessibility, Canada, cloud-native

- [deck.gl-raster](https://developmentseed.org/deck.gl-raster/): Client-side visualization library for large raster datasets like COGs and Zarr arrays directly in the browser using WebGL2 through deck.gl, with GPU-accelerated processing for color mapping and reprojection. Related: [[CNG]], [[Remote_Sensing]]. Keywords: deck.gl, COG, Zarr, WebGL, raster, visualization, cloud-native, JavaScript

- [PocketBase](https://pocketbase.io/): Open-source backend delivered as a single executable file, with a realtime SQLite database, built-in authentication, file storage, and an admin dashboard — can be extended with Go and JavaScript hooks. Related: [[Tools]]. Keywords: backend, SQLite, authentication, JavaScript, Go, open-source, web development

- [Leaflet.Canvas-Flowmap-Layer](https://github.com/jwasilgeo/Leaflet.Canvas-Flowmap-Layer): A Leaflet plugin for mapping the flow of objects, ideas, or people using animated Bezier curves rendered on HTML canvas — great for origin-destination flow map visualizations. Related: [[Cartography]]. Keywords: web mapping, Leaflet, flowmap, origin-destination, animation, canvas, JavaScript

- [Standalone Web Maps Workshop - FOSS4G 2025](https://mizmay.github.io/standalone_web_maps_foss4g2025/workshop/welcome/): Workshop teaching creation of standalone web maps using Overpass and MapLibre, then deploying to GitHub Pages without a server. Related: [[CNG]]. Keywords: web mapping, MapLibre, GitHub Pages, OSM, FOSS4G, JavaScript

## 2025

- [Mapweaver](https://dosull.github.io/mapweaver/app/): A web app for making tiled and woven maps for multivariate and bivariate data visualization. Related: [[Cartography]], [[Data]]. Keywords: web mapping, cartography, bivariate, tiled, visualization, JavaScript

## 2024

- [QGIS Web Viewer Plugin](https://plugins.qgis.org/plugins/QuickWebViewer/): QGIS plugin for publishing maps as web viewers. Related: [[QGIS]]. Keywords: web mapping, QGIS, plugin, viewer, JavaScript

## Earlier

- [Web GIS Development Roadmap](https://www.gislounge.com/open-source-web-gis-development-roadmap/): GIS Lounge guide to open source web GIS development roadmap and technology stack. Related: [[Tools]]. Keywords: web mapping, GIS, roadmap, open source, JavaScript

- [Cloud Native Geospatial Map](https://web.archive.org/web/20260420185727/https://www.postholer.com/articles/Next-Generation-Interactive-Maps): Article on next-generation interactive maps using cloud-native geospatial technologies. Related: [[CNG]], [[STAC]]. Keywords: web mapping, cloud-native, interactive, COG, STAC
