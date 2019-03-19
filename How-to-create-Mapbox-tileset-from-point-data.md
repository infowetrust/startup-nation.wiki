This tutorial explains how to create a Mapbox tileset from point data.

## Introduction
Point tilesets (learn about tilesets [here](https://docs.mapbox.com/help/glossary/tileset/)) are used to plot data-driven circles at a specific geographic position, such as the center of a city, not the geographic area bounded by the borders of the city. Point tilesets can be be created from CSVs with a tidy structure of one row for each point that contains latitude, longitude, and various associated attributes such as quantity of observations and quality metrics. These associated data attributes can be used to drive the color and size of the circles.

## Workflow
Command line tools are used to transform CSV data to a tileset. A **.CSV** paired with a **.VRT** is used first to produce a **.GeoJSON** file, which is then used to produce a **.mbtiles** file. That .mbtiles file is finally loaded to **Mapbox studio**, from where it can be referenced by the code that generates the map.

### CSV & VRT
To make sure that the data type (e.g. integer or string) is correctly recognized it is necessary to store a .VRT file in the original location of the .CSV with the same filename as the CSV, e.g. ky_city.csv and ky_city.vrt. Learn more about VRT [here](https://www.gdal.org/drv_csv.html). See examples of VRT files used to display the Kentucky cities [here](https://github.com/infowetrust/startup-nation/blob/master/ky_city.vrt) and Kentucky addresses [here](https://github.com/infowetrust/startup-nation/blob/master/ky_address.vrt).

### CSV to GeoJSON
GeoJSON is an open standard format designed for representing simple geographical features, along with their non-spatial attributes. Command line tool **ogr2ogr** is one way to produce a .GeoJSON file. Learn about this command line tool [here](https://www.gdal.org/ogr2ogr.html). The ogr2ogr commands used on 1/29/2019 are 
* `ogr2ogr -f GeoJSON ky_city.geojson ky_city.vrt`
* `ogr2ogr -f GeoJSON ky_address.geojson ky_address.vrt`
 
Note that `-f` defines the output file format name, which is GeoJSON for us. Also note that it references the VRT file directly, not the CSV. Many more options, which we do not require, are available at the previous link.

### GeoJSON to mbtiles
Command line tool **Tippecanoe** is used to produce a .mbtiles file. Learn about this command line tool [here](https://www.mapbox.com/help/large-data-tippecanoe/#convert-geojson-to-vector-tiles). Note that the program is a "tiler" because it makes tiles. Its name is a pun on the "Tippecanoe and Tyler Too" campaign slogan of William Henry Harrison and John Tyler. The Tippecanoe commands used on 1/29/2019 are
* `tippecanoe -o ky_city.mbtiles -z12 -Z3 -pi -r 0 --drop-densest-as-needed ky_city.geojson`
* `tippecanoe -o ky_address.mbtiles -z15 -Z10 -r 0 --drop-densest-as-needed ky_address.geojson`
 
It uses the following commands:
* `-o` output file
* `-z12` max zoom level
* `-Z3` min zoom level
* `-pi` Preserve the original input order of features as the drawing order instead of ordering geographically. 
* `-r 0` Rate at which dots are dropped at zoom levels below basezoom (default 2.5).
* `--drop-densest-as-needed` some points are dropped in order to make all data fit into a tile
 
Many more Tippecanoe options, which are not required presently for the Startup Cartography Project, are available [here](https://github.com/mapbox/tippecanoe).

### mbtiles to Mapbox tileset
Upload .mbtiles file to Startup Cartography's [Mapbox Studio](https://studio.mapbox.com/tilesets/) account (username: `startupcarto`). Once upload is complete note the tileset's layer ID name (e.g. `ky_citygeojson`) and unique map ID (e.g. `startupcarto.90t7up0t`). This creates a tileset in the cloud that can be referenced by our web map using an access key, unique Map ID, and layer ID.

### Refresh web map with tileset
To load tileset, incorporate its unique map ID into web map's index.js file (e.g. line 107 in [Kentucky's index.js](https://github.com/infowetrust/startup-nation/blob/master/kentucky/index.js)):
 
`url: 'mapbox://startupcarto.90t7up0t,startupcarto.bbphij92,startupcarto.8r1dzrwh' //city, address, county`
 
Note that all reference tilesets are strung together. If replacing an existing tileset, delete and replace only the relevant unique map ID. The tileset is referenced in code with the `'source-layer':`, which should remain constant between tileset refresh.

