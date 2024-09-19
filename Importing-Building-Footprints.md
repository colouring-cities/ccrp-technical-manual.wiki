You must have access to building footprints to use the Colouring Cities platform. The user enters data into the system using these footprints to 'colour' the city.

There are other methods for configuring these footprints, but these are the steps that have been used to initialise other Colouring Cities platforms and the steps that our engineers will follow if we set up your platform for you.

## Building Footprints
The best format for importing building footprints into the Colouring Cities platform is to export them in GEOJSON format. 

We prefer that building footprints are available under an open license. However, it is possible to use footprints on a more restrictive license with the platform. The footprints are kept behind a firewall and are only used to colour the maps on the platform, it is not possible to extract and download them from the platform.

## GeoJSON
The footprints should be exported using the [GeoJSON format](https://geojson.org/), a commonly used data format. The file should have shapes defined as Polygons and MultiPolygons; all other shapes (including points, lines, etc.) will be ignored.

## Generating the SQL Script
The SQL script will be used to set up the footprints in your Colouring Cities application's database. For convenience, we have written a Python script that will generate the SQL script for you.

To do this...

## Executing the SQL Script
Next, you will need to connect to your database and then execute the SQL script.

## Final steps + Debugging

### Footprints not rendering
Make sure you have updated the 'bbox' in `app/src/cc-config.json` to a bounding box that includes the area you want to render. The best way to do this is to use a website like [bboxfinder.com](http://bboxfinder.com). For example, [this link](http://bboxfinder.com/#1.191931,103.566742,1.482302,104.118805) shows the bounding box that was used on the [Colouring Singapore](https://github.com/colouring-cities/colouring-singapore) platform. If the buildings are outside this bounding box, they will not be rendered by the application.

