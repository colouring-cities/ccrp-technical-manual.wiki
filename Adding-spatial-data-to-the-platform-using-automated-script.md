This page describes how to import data in automatic fashion.
This is distinct from regular manual crowdsourcing by editing data at platform.

To add building attributes we first need to have building footprints. See [documentation how to add them](https://github.com/colouring-cities/ccrp-technical-manual/wiki/Importing-Building-Footprints).

# API structure
This section explain structure of payload in API calls and how field names can be easily matched to field names.

## Looking at live API calls

When people are editing attributes manually platform is using API to perform edits.

This can be monitored via network panel in browsers (on Linux can be enabled with F12 key, and switching to Network tab). See https://developer.chrome.com/docs/devtools/network for details about this feature in Chrome, see https://firefox-source-docs.mozilla.org/devtools-user/network_monitor/ for details about this feature in Firefox.

POST query looks like this: https://cl-staging.uksouth.cloudapp.azure.com/api/buildings/2481763.json

Typical payload (see "Request" tab) looks like this:

```
{
  "attributes": {
    "typology_style_period": "2000-2025 (Early 21st Century)"
  },
  "user_attributes": {}
}
``` 

this example is result of editing "Which description best suits the building's historical period?" field.

Another edit making edit to Energy Performance & Systems had following payload, for POST https://cl-staging.uksouth.cloudapp.azure.com/api/buildings/2481763.json :

```
{
  "attributes": {
    "sust_breeam_rating": "Very good",
    "sust_breeam_rating_source_type": "Synthetic data",
    "sust_breeam_rating_source_link": "https://example.com"
  },
  "user_attributes": {}
}
```

When editing with Python script very similar queries would be made.

## Looking at source code

See https://github.com/colouring-cities/colouring-core/blob/master/app/src/api/config/dataFields.ts#L50 (or this source file in platform being used)

# Preparing data

See https://github.com/colouring-cities/ccrp-technical-manual/wiki/Preparing-data-for-import for more detailed info

Prepare data in a CSV file, file should include:

- latitude data
- longitude data
- fields to be imported

# Enabling API key

Use "Generate API key" on user profile page on Colouring platform

# Importing data

Following script can be used https://github.com/colouring-cities/api-script-example

`python upload_tool.py base_url api_key input_file_path data_field_name`

example command could look like

`python upload_tool.py https://cl-staging.uksouth.cloudapp.azure.com 27892782-8278-7827-2782-827827878278 translated.csv landcover`

`translated.csv` has content like

```
lon,lat,landcover
-1.12829566100509,52.6767005878716,Discontinuous urban fabric
-1.12814816244324,52.6756191338579,Discontinuous urban fabric
-1.12836652810615,52.6759641143232,Discontinuous urban fabric
-1.12813763929667,52.6756856329063,Discontinuous urban fabric
-1.12812620639616,52.6757512771241,Discontinuous urban fabric
-1.12834350040634,52.6764026246508,Discontinuous urban fabric
-1.1282312815673,52.6759621853167,Discontinuous urban fabric
-1.12823105106523,52.6764001303898,Discontinuous urban fabric
```

where `landcover` column has values exactly matching what would be send in API calls