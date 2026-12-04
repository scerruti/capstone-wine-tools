# Capstone wine tools

> **Limited prototypes, a student's sketches, not official course material.**

Four small learning tools a student built while taking Capstone California Level 1 (the Wine Institute's California wine course). Each one sketches how a chapter could teach causes and connections more interactively. They are rough prototypes, not part of the course, and each page carries the same label.

Live site: https://scerruti.github.io/capstone-wine-tools/

| Tool | What it does |
| --- | --- |
| [Soil texture triangle](https://scerruti.github.io/capstone-wine-tools/soil/) | Plots Napa County soils by sand, silt and clay on the USDA texture triangle and an AVA map. A live lookup asks the USDA soil survey about any spot in California, straight from your browser. |
| [Climate influences assessment](https://scerruti.github.io/capstone-wine-tools/climate/) | A model quiz on how the Pacific High, the California Current, inland heat and the Coast Range shape a site, plus a spoken case with a rubric. |
| [Soil to grape](https://scerruti.github.io/capstone-wine-tools/soil-to-grape/) | Pick a soil type, texture or California place and follow what it does to water, warmth and vigor, then see which of the course's seven grapes it suits and why, with sources. |
| [Grapes by cause](https://scerruti.github.io/capstone-wine-tools/grapes/) | Seven grapes placed on cause axes, with a NOAA heat-summation map of California. |
| [California winery timeline](https://scerruti.github.io/capstone-wine-tools/timeline/) | Place people and events in their era and say why, beside a curve of California's winery count. |

## How the live soil lookup works

Turn on **Look up any spot, live** on the soil page, then tap the map, type a latitude and longitude, or use **Use my location**. The page sends a query to USDA NRCS [Soil Data Access](https://sdmdataaccess.sc.egov.usda.gov/) and shows the top layer of the main soil at that point. Answers are saved in your browser, so a spot you've looked up loads instantly next time. If the service can't be reached, the built-in Napa County data still works.

## Data sources and credits

- **Soils:** USDA Natural Resources Conservation Service, Soil Survey Geographic Database (SSURGO). The built-in data is Napa County, survey area CA055, from Web Soil Survey. Live lookups use USDA NRCS Soil Data Access.
- **AVA boundaries:** UC Davis Library, [AVA Digitizing Project](https://ucdavislibrary.github.io/ava/), simplified for these maps.
- **State and county outlines:** US Census Bureau cartographic boundaries, via the [us-atlas](https://github.com/topojson/us-atlas) package.
- **Temperature:** NOAA NCEI nClimGrid monthly mean temperature, from NOAA's open data on AWS. Heat summation follows the Winkler and Amerine regions (UC Davis, 1944).
- **Pictures in the timeline:** Wikimedia Commons, each in the public domain or under the Creative Commons license named with it. Full credits are in the timeline's Picture credits section.
- **Winery counts in the timeline:** the sources listed on the timeline page.
- **Course content:** facts follow Capstone California Level 1 where it covers them. Items marked "beyond the course" use outside sources.

## Running it locally

Each tool is a static page with no build step. Serve the folder with any static server, for example `python3 -m http.server`, and open `http://localhost:8000/`.
