Goal: running the backend on your computer for testing and development purposes.

1. Grab a country extract from the [OSM QA](https://osmlab.github.io/osm-qa-tiles/) site.
2. Get user experience stats `./experiences.sh mexico.mbtiles`.
3. Crunch stats from buildings `./crunch.sh mexico.mbtiles buildings`. Check generated vector-tiles with `mbview buildings.mbtiles`.
4. Get HOT projects `./hotprojects.sh`.
5. Install server dependencies `cd server; npm install`.
6. Run server `node serve.js`.

Run the frontend server

1. `cd osm-analytics/`
2. `npm start`.
3. open http://localhost:3000/

