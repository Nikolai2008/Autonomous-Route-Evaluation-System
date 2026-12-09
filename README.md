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

## Copyright and third-party material

Copyright © 2026 theONcompany.
All rights reserved in original material owned by the copyright holder.

The copyright notice is in `COPYRIGHT.txt`.
It does not give the project an open-source license.

Maps, datasets and software from other creators keep their own terms.
These are covered in `THIRD_PARTY_NOTICES.md`.

Before sharing the complete project publicly, the permissions for
redistributing the included maps and data need to be confirmed.
