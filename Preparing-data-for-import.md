(Draft method to be updated)

**Step 1. Review the availability of geo-location information in the document.**

- Review the document if it’s associated with a geo-coordination, allowing for mapping capabilities (e.g. Unique Property Reference Number (UPRN), Latitude-Longitude or X-Y).
- If not, please consider using an open geocoding method (address-based, if the document includes) such as OpenStreetMap’s (OSM) Nominatim plugin to generate coordinates (however, some address data may be insufficient for accurate matching by location.). * Note: Check the usage licence of the address data in the document.
- Center points method to be updated

**Step 2. Data cleansing and processing**

- Review the open or official documents and select the relevant columns and information for your target analysis.
- Average the selected information per building polygon (e.g. per UPRN/building reference number/address) and retain a single row per building where applicable, following the database structure used on the platform.
- Recommend matching both the column names and content format with the platform’s database and key legend.

* Note: Please ensure the use of only free and open-source programmes and plugins. Proprietary tools such as ArcGIS, Google Maps, or Google APIs are not permitted.

**Step 3. Merge with open building footprints**

- When you locate your datasets with geospatial information into the building footprint, check for common identifiers between your data and building footprint (e.g. building ID or UPRN).
- Use the Join function to merge datasets using the common identifiers, or Spatial Join by location — for example, using Qgis for efficient processing on both methods.
- Upload the point-level dataset, including geo-coordinates, in an appropriate format such as CSV, SHP, or GeoJSON.

* Note: The platform already includes building footprint data, so polygon-level duplicates may not be required.Please check with the Colouring Britain software engineer if you're unsure.


(Memo)

Draft contenCheck data for problems

Check license of data

Document format

Blockers for geo-locating data

Linking focus between data and building footprint
- OS and inspire merge
- OpenStreetMap & Overture
- Ebucco 
- Other open building footprint
