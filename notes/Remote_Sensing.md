# Remote Sensing

**Summary**: Notes on satellite and aerial imagery for Earth observation.
**Last updated**: 2026-12-04

---

## 2026

- [Geospatial Heritage Science](https://soniadas123.github.io/geospatial-heritage-science/index.html): Sonia Das's free introductory course on GIS and remote sensing for archaeology and history students, with nine lessons (satellite imagery, cropmarks and NDVI, old maps, declassified imagery, elevation, ground-truthing, site databases, ethics) using QGIS and Google Earth Pro. Related: [[Teaching]], [[QGIS]]. Keywords: archaeology, heritage, GIS course, cropmarks, declassified imagery, QGIS

- [Timing the Flames: Geostationary Satellite Detection of Diurnally Shifting Stubble Burning in Northwestern India](https://www.mdpi.com/2072-4292/18/10/1506): Hiren Jethva (Remote Sensing, 2026) shows that since 2022, farmers in Punjab/Haryana have shifted stubble burning to around and after 4 p.m., outside the noon–2 p.m. MODIS/VIIRS overpasses. A 3.8/11.2 μm fire detection algorithm applied to GEO-KOMPSAT-2A AMI geostationary data (2019–2025) reveals these fires, which polar-orbiting sensors miss, and this leads to underestimated emissions in air quality forecasts. Related: [[Agriculture]], [[Climate]], [[Papers]]. Keywords: stubble burning, fire detection, geostationary satellite, MODIS, VIIRS, air quality

- [EO Overpass Predictor](https://github.com/julianManning/eo-overpass-predictor): Python notebooks predicting when Sentinel-2 or Landsat 8/9 will image an AOI and how much of it each pass covers, using SGP4 orbit propagation and swath footprints; exports CSV reports, GeoPackage footprints, and a live satellite tracker. Related: [[Python]], [[QGIS]]. Keywords: Sentinel-2, Landsat, overpass prediction, acquisition planning, orbit propagation, Skyfield

- [Earth Watcher](https://www.fused.io/share/fc_34KmH7Yrc3e7qOFlzPwXQ9/earth_watcher): Interactive satellite database app built in Fused, with fun facts about satellites suitable for kids. Related: [[Teaching]], [[Data]]. Keywords: satellites, satellite database, kids, Fused, education

- [Researchers test the GlobalBuildingAtlas](https://researchmatters.in/news/researchers-test-globalbuildingatlas-worlds-newest-global-map-buildings-our-cities): ISRO's NRSC validated the GlobalBuildingAtlas (GBA), a global 3D building dataset with 2.75 billion footprints, against NASA's ICESat-2 laser altimeter and Bhuvan imagery across Indian cities. Footprint mapping was near-perfect (>99% completeness), but building heights were systematically underestimated — a 266m Mumbai skyscraper was measured at just 113m — since the AI is trained mostly on Europe/North America data and struggles with dense Indian urban form. Comparing GlobalBuildingAtlas (GBA) building heights with ICESat-2 altimeter. Related: [[Urban_Planning]], [[Data]]. Keywords: GlobalBuildingAtlas, ICESat-2, building height, 3D buildings, ISRO, NRSC, India, urban planning, remote sensing validation

- [Montado Tree Mapping](https://github.com/veronikastengel/montado-tree-mapping): Automated individual tree detection and vegetation classification from LiDAR, with examples of UMAP unsupervised classification. Related: [[Machine_Learning]]. Keywords: LiDAR, tree detection, vegetation classification, UMAP, unsupervised classification, remote sensing

- [APEx Algorithm Catalogue](https://algorithm-catalogue.apex.esa.int/): ESA's platform for discovering and accessing Earth observation algorithms and services, letting EO projects showcase their algorithms and results to a broader community. Related: [[STAC]]. Keywords: ESA, algorithm catalogue, Earth observation, remote sensing, platform

- [Agribound](https://github.com/montimaj/agribound): A Python toolkit for agricultural field boundary delineation from satellite imagery, combining seven approaches including object detection, semantic segmentation, vision transformers, foundation models, and multi-engine ensembling, with support for Landsat, Sentinel-2, HLS, NAIP, SPOT, and pre-computed embeddings. Related: [[Agriculture]], [[Python]], [[Deep_Learning]]. Keywords: agriculture, field boundaries, satellite imagery, Python, deep learning, remote sensing, Sentinel-2, Landsat

- [NISAR Soil Moisture Analytics](https://github.com/anil002/nisar-analysis): Python tools for analyzing NISAR satellite data for soil moisture retrieval and related surface parameter estimation. Related: [[Agriculture]], [[Python]], [[Data]]. Keywords: NISAR, SAR, soil moisture, remote sensing, Python

## 2025

- [Potato: Pan Sharpening Neural Net](https://github.com/celoyd/potato): A compact neural network-based pansharpener for satellite imagery focused on accurate perceptual color output for human viewers. Related: [[Deep_Learning]], [[Python]]. Keywords: pan sharpening, deep learning, satellite imagery, neural network, Python

- [OmniCloudMask](https://github.com/DPIRD-DMA/OmniCloudMask): A Python library for fast, accurate cloud and cloud shadow segmentation in satellite imagery, supporting Sentinel-2, Landsat 8, and PlanetScope at 10-50m resolution. Related: [[Deep_Learning]], [[Python]]. Keywords: cloud masking, Sentinel-2, Landsat, deep learning, Python, remote sensing

- [Methane mapping of landfills](https://www.nature.com/articles/s41558-025-02391-1): Nature paper on mapping methane emissions from landfills using Landsat downscaling and satellite remote sensing data. Related: [[Climate]], [[Data]]. Keywords: methane, Landsat, remote sensing, atmospheric, climate

- [Sentinel-2 Super Resolution (Colab)](https://github.com/samuel-c-santos/s2dr3_inferencia_automatizada_sentinel2): Google Colab notebook for automated Sentinel-2 super-resolution inference using deep learning. Related: [[Deep_Learning]], [[Python]]. Keywords: Sentinel-2, super resolution, deep learning, Python, remote sensing

- [Playing with Fire: Satellite images and Cellular Automata for Wildfire Spread](https://jcwons.github.io/github-blogs/2025/05/05/Playing-with-Fire-Part-2-Using-Satellite-images-and-Cellular-Automata-to-predict-Wildfire-Spread.html): Using satellite imagery combined with cellular automata models to predict and visualize wildfire spread patterns. Related: [[Climate]]. Keywords: wildfire, cellular automata, satellite imagery, remote sensing, prediction

- [Geospatial Foundational Disappointments](https://christopherren.substack.com/p/geospatial-foundational-disappointments): Article critiquing geospatial foundation model performance, arguing undertraining and lack of clear objectives are primary causes. Related: [[Deep_Learning]], [[Machine_Learning]]. Keywords: foundation models, geospatial AI, remote sensing, machine learning

## 2024

- [Sentinel-2 Super Resolution](https://github.com/Evoland-Land-Monitoring-Evolution/sentinel2_superresolution): Tools to enhance Sentinel-2 satellite imagery by upscaling 10-meter resolution bands to 5-meter resolution using deep learning models trained on the Sen2Venµs dataset. Related: [[Deep_Learning]], [[Tools]]. Keywords: Sentinel-2, super resolution, deep learning, EVOLAND, Horizon Europe

- [EUDR Compliance Solutions](https://satelligence.com/): Satelligence and Nadar.earth provide EUDR (EU Deforestation Regulation) compliance monitoring using satellite remote sensing. Related: [[Agriculture]]. Keywords: EUDR, deforestation, compliance, Sentinel, satellite monitoring

- [Agroforestry Methods PDF](https://apps.worldagroforestry.org/downloads/Publications/PDFS/B20033.pdf): World Agroforestry Center publication on agroforestry mapping methods and techniques. Related: [[Agriculture]], [[Cartography]]. Keywords: agroforestry, mapping, remote sensing

- [Automated road detection in Congo basin](https://www.sciencedirect.com/science/article/pii/S0034425724004061): Paper on automated forest road mapping and detection in the Congo basin using satellite remote sensing. Related: [[Deep_Learning]]. Keywords: road detection, Congo basin, forest mapping, remote sensing, deep learning

- [Microsoft Planetary Computer STAC API Example](https://medium.com/@geonextgis/getting-started-with-microsoft-planetary-computer-stac-api-67cbebe96e5e): Tutorial on using the Microsoft Planetary Computer STAC API with platform filters for Landsat 8/9 data access. Related: [[STAC]], [[Python]], [[CNG]]. Keywords: Planetary Computer, STAC, Landsat, Python, cloud-native

- [Ian Woodhouse on Test/Train split for Regression](https://twitter.com/i/bookmarks?post_id=1754910069806809223): Twitter thread on best practices for test/train splitting in remote sensing regression workflows. Related: [[Machine_Learning]], [[Deep_Learning]]. Keywords: machine learning, remote sensing, regression, train/test split

## Earlier

- [satellite-image-deep-learning](https://github.com/robmarkcole/satellite-image-deep-learning): Comprehensive resource list for performing deep learning on satellite imagery. Related: [[Deep_Learning]]. Keywords: deep learning, satellite imagery, resources, remote sensing

- [SAR Polarimetry Open Access Book](https://link.springer.com/book/10.1007/978-3-030-56504-6#): Open access Springer book on SAR polarimetry theory and applications. Related: [[Papers]]. Keywords: SAR, polarimetry, radar, remote sensing

- [SatClip location embedding](https://arxiv.org/abs/2311.17179): Location embedding approach extracting features that describe geographic location from Sentinel-2 imagery, similar to Planet georeferencing data. Related: [[Deep_Learning]], [[Data]]. Keywords: location embedding, Sentinel-2, geospatial AI, foundation models

- [Sea Surface Salinity - Ocean vs Freshwater Delineation](https://isprs-archives.copernicus.org/articles/XLVIII-4-W2-2022/59/2023/isprs-archives-XLVIII-4-W2-2022-59-2023.pdf): ISPRS paper on using remote sensing for sea surface salinity mapping and ocean-freshwater boundary delineation. Related: [[Water_Resources]]. Keywords: sea surface salinity, ocean, remote sensing, satellite

- [SIAM Land Cover](https://www.star.nesdis.noaa.gov/star/documents/seminardocs/2011/Baraldi20110225.pdf): NOAA seminar on SIAM (Satellite Image Automatic Mapper) for automatic land cover classification. Related: [[Machine_Learning]]. Keywords: land cover, classification, NOAA, satellite, automatic mapping
