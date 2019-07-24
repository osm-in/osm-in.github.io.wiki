# Import OpenStreetMap data for India

**Setup**

1. Setup [postgres](https://www.postgresql.org) with postgis 
2. Setup [osm2pgsql](https://wiki.openstreetmap.org/wiki/Osm2pgsql) and download the default osm import schema [default.style](https://raw.githubusercontent.com/openstreetmap/osm2pgsql/master/default.style)
2. Create an empty postgis database called `gis` for the data as the user `postgres`
```
createdb -U postgres gis
psql -U postgres -d gis -c 'create extension postgis;'
psql -U postgres -d gis -c 'create extension hstore;'
```

**Import**

1. Download the latest India extract from [Geofabrik](http://download.geofabrik.de/asia/india.html): [india-latest.osm.pbf](http://download.geofabrik.de/asia/india-latest.osm.pbf)
2. Import the pbf into postgres database `gis` using [osm2pgsql](https://github.com/openstreetmap/osm2pgsql/blob/master/docs/usage.md)
```
osm2pgsql -U postgres -H localhost -P 5432 ~/Downloads/india-latest.osm.pbf --cache 6000 --hstore-column 'name:' --style ~/Downloads/default.style 
```