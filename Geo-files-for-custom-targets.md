To upload shape files, there are some undocumented requirements.

Upload with Chrome browser in ActionKit.

## Important requirements

* Aim for GeoJSON format, when possible
* The 'name' field must be a string -- not an integer
* SRS should be EPSG:4326 (SRS="Spatial Reference System")
* Geometry type should be MULTIPOLYGON (the issue is actually mixing types, but forcing this solves it)
* Target info should be properties in lowercase for 'first', 'last', and 'email'

## Tools for validation

* [GeoJSONLint.com](http://GeoJSONLint.com)
* [GeoJSON.io](http://GeoJSON.io)
* [mapshaper.org](http://mapshaper.org)
* [http://prj2epsg.org/search](http://prj2epsg.org/search)

## Tools for conversion

* ogr2ogr: a commandline tool to convert from different geometries, etc

Example:
```
  ogr2ogr -f GeoJSON -s_srs EPSG:3646 -t_srs EPSG:4326 -wrapdateline -fieldTypeToString Integer -nlt MULTIPOLYGON council.geojson council.shp
```
