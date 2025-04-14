You must have access to building footprints to use the Colouring Cities platform. The user enters data into the system using these footprints to 'colour' the city.

* [Here](https://github.com/colouring-cities/manual/wiki/G2.-BUILDING-FOOTPRINTS-SOURCES) is a page where you can add information on your building footprint sources to help others.
* [Here is page about automated script upload](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Adding-spatial-data-to-the-platform-using-automated-script)

There are other methods for configuring these footprints, but these are the steps that have been used to initialise other Colouring Cities platforms and the steps that our engineers will follow if we set up your platform for you.

## Building Footprints

The best format for importing building footprints into the Colouring Cities platform is to export them in GEOJSON format. 

We prefer that building footprints are available under an open license. However, it is possible to use footprints on a more restrictive license with the platform. The footprints are kept behind a firewall and are only used to colour the maps on the platform, it is not possible to extract and download them from the platform.

## GeoJSON

The footprints should be exported using the [GeoJSON format](https://geojson.org/), a commonly used data format. The file should have shapes defined as Polygons and MultiPolygons; all other shapes (including points, lines, etc.) will be ignored.

## Generating the SQL Script

For convenience, we have written a [Python File](https://github.com/colouring-cities/colouring-core/blob/5c37503576dc4f8d663caef3b1b5b8d7effe5732/configuration/generate_footprint_import_sql.py) to generate an SQL script to set up the footprints in your Colouring Cities application's database. This script has been added to the Core platform in the `configuration/generate_footprint_import_sql.py`. 

_NOTE: We are working on updating this script to make it easier to use - please let us know if you have any problems using it!_

To run this Python code, you will need to edit the file to:
- specify the INPUT_DIRECTORY & INPUT_FILENAME parameters to specify the location of the `.geojson` file that contains the building footprints, 
- edit the `location_code()`  function to specify the location code of the footprints you want to import. 
  - For example, `lbx` is the location code for the area around Loughborough, `sgp` is the code for Singapore etc.

You may need to edit other parts of this code, depending on the format of the footprints. Contact Mateusz if you need help with this.

Once you have edited the Python file, run it and it will generate an SQL script (default `generate_footprints.sql`). 

## Executing the SQL Script

Next, you will need to connect to your database and then execute the SQL script. The footprints should then be ready to use and you should be able to interact with them on your version of the Colouring Cities platform.

## Final steps + Debugging

### Footprints not rendering

Make sure you have updated the 'bbox' in `app/src/cc-config.json` to a bounding box that includes the area you want to render. The best way to do this is to use a website like [bboxfinder.com](http://bboxfinder.com). For example, [this link](http://bboxfinder.com/#1.191931,103.566742,1.482302,104.118805) shows the bounding box that was used on the [Colouring Singapore](https://github.com/colouring-cities/colouring-singapore) platform. If the buildings are outside this bounding box, they will not be rendered by the application.

Note: use the "EPSG:3857 - WGS 84 / Pseudo-Mercator" tab at the bottom of the screen to get the coordinates in the correct format.

## Other data formats
### WKT (for example coming from Overture Data)

WKT can be converted to .geojson