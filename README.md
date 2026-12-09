# Autonomous-Route-Evaluation-System
Autonomous Route Evaluation system also known as ARES is my groups project for the 2026 Nasa space apps.
# A.R.E.S. — Mars EVA Route Planner

A.R.E.S. is a Python project for planning routes for astronauts on Mars.
It uses maps and terrain data from the Jezero Crater area.

The idea is to plan a route, estimate how much oxygen, water and battery
the astronaut would use, and check the journey back to base as well.

## Features

- Switch between geographical, topographical and terrain maps.
- Choose a destination by clicking the map or entering coordinates.
- Calculate routes using A*, with terrain and slope limits.
- Calculate the outbound route and the return route separately.
- Estimate distance, travel time, oxygen, water and battery use.
- Change the starting resources and the time spent at the destination.
- Follow the journey through the EVA simulation and wrist display.
- Export the route as a JSON file.

## Getting started

### Requirements

- Python 3.10 or newer.
- A modern desktop browser.
- The complete project folder, including `web/` and `data/`.

You do not need to install any additional Python packages for this version.

### Windows

1. Download the project ZIP and extract it.
2. Open the extracted `ARES` folder.
3. Double-click `START-ARES.bat`.
4. Keep the terminal open while using the app.

You can also open a terminal in the project folder and run:

    python frontend.py

The app opens in your browser at:

    http://127.0.0.1:8765/

It runs locally on your computer. It is not an online website.
The maps and terrain data are included, so you can use it without an
internet connection once everything is installed.

To close the server, press Ctrl+C in the terminal.

## Using the planner

1. Choose the map layer you want to use.
2. Click a destination on the map, or enter its coordinates.
3. Wait for the route to finish calculating.
4. Check the route, return journey and resource estimates.
5. Change the starting resources or route settings if needed.
6. Start the EVA simulation or export the route.

## Project structure

    ARES/
    ├── backend.py
    ├── frontend.py
    ├── START-ARES.bat
    ├── START-HERE.txt
    ├── web/
    │   └── index.html
    ├── data/
    ├── test_backend.py
    ├── README.md
    ├── COPYRIGHT.txt
    └── THIRD_PARTY_NOTICES.md

The backend calculates the routes and resource use.
The frontend opens the local interface and connects it to the planner.

Keep the whole `data/` folder. It contains the terrain grids and
text-encoded copies of the same compressed data.

## Tests

To run the included tests, open a terminal in the project folder and enter:

    python -m unittest -v test_backend

## Development status

This is still a prototype. It is made for testing ideas, working on the
interface and exploring how a Mars route planner could work.

There are still things that need more work:

- The resource estimates have not been validated for real astronaut use.
- The coordinates use an approximate local Mars conversion.
  Verified IAU Mars 2000 georeferencing is not implemented yet.
- Live position tracking, drift correction, rover telemetry and
  synchronization between devices are not implemented.
- Choosing a destination by clicking still needs testing across
  different installations.
- This version runs through a local browser interface.
  It is not a standalone EXE.

The app should not be used for real navigation or decisions where
someone’s safety depends on the result.

## Reference

A.R.E.S. is a part of the NASA 2026 sapce apps. This is a refined version, NOT the final version we sent in the 15.11.2026. This version is from 09.12.2026!
Data is from NASA:

- `https://astrogeology.usgs.gov/search/map/mars-2020-jezero-crater-landing-site-products`
- `https://trek.nasa.gov/mars/#v=0.1&x=77.44469515289282&y=18.468089904727517&z=12&p=urn%3Aogc%3Adef%3Acrs%3AEPSG%3A%3A104905&d=&l=JEZ_ctx_B_soc_008_orthoMosaic_6m_Eqc_latTs0_lon0%2Ctrue%2C1&locale=&b=mars&e=77.2249685944915%2C18.35608085835497%2C77.66442171129414%2C18.580098951100062&sfz=&w=`
- `https://science.nasa.gov/mission/mars-2020-perseverance/science/`
- `https://marsoweb.nas.nasa.gov/hirise/`
- `https://asc-pds-services.s3.us-west-2.amazonaws.com/mosaic/mars2020_trn/HiRISE/index.html`
- `https://astrogeology.usgs.gov/search/map/mars_viking_global_color_mosaic_925m`
- `https://pubmed.ncbi.nlm.nih.gov/17277604/`
- `https://usgs.maps.arcgis.com/apps/webappviewer/index.html?id=a0ae4b521f7a4a6ca2cf0f0c551d5293`
- `https://astrogeology-usgs.hub.arcgis.com/pages/interactive-maps-mars`
- `https://www-mars.lmd.jussieu.fr/mcd_python/cgi-bin/mcdcgi.py?var1=t&var2=none&var3=none&var4=none&datekeyhtml=1&ls=22.1&localtime=0.&year=2026&month=11&day=15&hours=8&minutes=43&seconds=55&julian=2461359.8638310186&martianyear=39&sol=45&latitude=all&longitude=all&altitude=10.&zkey=3&spacecraft=none&isfixedlt=off&dust=1&hrkey=1&averaging=off&animation=off&animframes=12&dpi=80&islog=off&colorm=jet&minval=&maxval=&proj=cyl&palt=&plon=&plat=&trans=&iswind=off&istherepoint=on&latpoint=18.43&lonpoint=77.40`
- `https://www-mars.lmd.jussieu.fr/mcd_python/txt/69618802c7fb03497e3a69c82d38c0e3.txt`
- `https://www.esa.int/media/new-topographic-map-of-jezero-crater-mars-2020-s-future-home`
- `https://asc-pds-services.s3.us-west-2.amazonaws.com/mosaic/mars2020_trn/HiRISE/index.html`
- `Hart, P. E., Nilsson, N. J., & Raphael, B. (1968).
*A Formal Basis for the Heuristic Determination of Minimum Cost Paths.*
IEEE Transactions on Systems Science and Cybernetics, 4(2), 100–107.
https://doi.org/10.1109/TSSC.1968.300136`


