This page describes how to import data in automatic fashion.
This is distinct from regular manual crowdsourcing by editing data at platform.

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

Following code will need to be edited to work.

One should change 

- `base_url` assignment to point at your platform
- `input_file` should be modified to point to Python script
- return value from `data_column()` should be modified to point at column in data file where relevant data is (this is 0-indexed)
- return value from `data_field_name()` should match name of field (see initial section about structure)