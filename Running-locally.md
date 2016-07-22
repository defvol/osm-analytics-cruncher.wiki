Goal: running the backend on your computer for testing and development purposes.

1. Grab a country extract from the [OSM QA](https://osmlab.github.io/osm-qa-tiles/) site.
2. Get user experience stats `./experiences.sh mexico.mbtiles`.
3. Crunch stats from buildings `./crunch.sh mexico.mbtiles buildings`. Check generated vector-tiles with `mbview buildings.mbtiles`.
