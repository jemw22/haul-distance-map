# Haul distance map

Draws the area you can reach within a set number of driving miles of a point, lists the
counties inside it, and prints the result on one landscape Letter page. Built for the
southeastern United States.

The whole app is `index.html`. It needs no build step or server.

## Roads

| Choice | Service | Key |
|---|---|---|
| Paved roads only (default) | [Valhalla, hosted by FOSSGIS](https://valhalla1.openstreetmap.de) | None |
| Include gravel roads | [OpenRouteService](https://openrouteservice.org) | A free key, entered by each user and saved only in their browser |

Never put a key in this repository.

## Limits

- Roads with no recorded surface in OpenStreetMap count as paved.
- The outline is approximate between roads. Use "Check miles to a spot" where it matters.
- Distances follow the shortest route for the chosen vehicle.
- The county list covers starting points in AL, AR, FL, GA, KY, LA, MS, NC, SC, TN and VA.
- Opened as a file instead of a web page, address search and the street map do not work.

## Credits

Road data and street map: © OpenStreetMap contributors. Topographic map: USGS. Address
search: Nominatim. County boundaries: U.S. Census Bureau, 1:500,000, 2019, simplified.
Built-in libraries: Leaflet (BSD-2-Clause), topojson-client (ISC), polygon-clipping (MIT).
