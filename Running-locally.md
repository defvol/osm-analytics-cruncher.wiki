Goal: running the backend on your computer for testing and development purposes.

1. Install dependencies `npm install`.
2. Grab a country extract from the [OSM QA](https://osmlab.github.io/osm-qa-tiles/) site.
3. Get user experience stats `./experiences.sh mexico.mbtiles`.
4. Crunch stats from buildings `./crunch.sh mexico.mbtiles buildings`. Check generated vector-tiles with `mbview buildings.mbtiles`.
5. Get HOT projects `./hotprojects.sh s3://<bucket>/<path>`.
6. Install server dependencies `cd server; npm install`.
7. Run server `node serve.js` (from the server dir).

Run the frontend server

1. `git clone https://github.com/hotosm/osm-analytics`
2. `cd osm-analytics/`
3. `npm start`.
4. open http://localhost:3000/
