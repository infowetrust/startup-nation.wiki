This tutorial explains how to create a Mapbox tileset from point data.

# Introduction
Point tilesets (learn about tilesets [here](https://docs.mapbox.com/help/glossary/tileset/)) are used to plot data-driven circles at a specific geographic position. Point tilesets can be be created from CSVs with a tidy structure of one row for each point that contains latitude, longitude, and various associated attributes such as quantity of observations and quality metrics. These associated data attributes can be used to drive the color and size of the circles.

# Workflow
Command line tools are used to transform CSV data to a tileset. A **.CSV** paired with a **.VRT** is used first to produce a **.GeoJSON** file, which is then used to produce a **.mbtiles** file. That .mbtiles file is finally loaded to **Mapbox studio**, from where it can be referenced by the map.

### CSV & VRT
To make sure that the data type (e.g. integer or string) is correctly recognized it is necessary to store a .VRT file in the original location of the .CSV with the same filename as the CSV, e.g. ky_city.csv and ky_city.vrt. Learn more about VRT [here](https://www.gdal.org/drv_csv.html). See an example of a VRT file used with Startup Cartography map here.

### CSV to GeoJSON
GeoJSON is an open standard format designed for representing simple geographical features, along with their non-spatial attributes. Command line tool **ogr2ogr** is one way to produce a .GeoJSON file. Learn about this command line tool [here](https://www.gdal.org/ogr2ogr.html). The ogr2ogr command used on 1/29/2019 is `ogr2ogr -f GeoJSON ky_city.geojson ky_city.vrt` The **-f** defines the output file format name, which is GeoJSON for us. Note that it references the VRT file directly, not the CSV. Many more options, which we do not require, are available at the previous link.

### GeoJSON to mbtiles
Command line tool **tippecanoe** is used to produce a .mbtiles file. Learn about this command line tool [here](https://www.mapbox.com/help/large-data-tippecanoe/#convert-geojson-to-vector-tiles). Note that the program is a "tiler" because it makes tiles. Its name is a pun on the "Tippecanoe and Tyler Too" campaign slogan of William Henry Harrison and John Tyler. The tippecanoe command used on 1/29/2019 is `tippecanoe -o ky_city.mbtiles -z12 -Z3 -pi -r 0 --drop-densest-as-needed ky_city.geojson`and uses the following commands:
-o
-z12
-Z3
-pi
-r 0
--drop-densest-as-needed

