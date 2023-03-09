This page documents the process for how to get from a spreadsheet of companies to a new map, deployed to the site.

# Table of Contents

* [The spreadsheet](https://github.com/laurenjanicke/aes-test/wiki/Map-Deployment-Workflow#the-spreadsheet)
* [Python scripts](https://github.com/laurenjanicke/aes-test/wiki/Map-Deployment-Workflow#python-scripts)
* [Github pages](https://github.com/laurenjanicke/aes-test/wiki/Map-Deployment-Workflow#github-pages)

# The spreadsheet

At this point, we assume you have a list of POIs in a spreadsheet, and it's been exported to a csv. The csv MUST contain the following columns, in any order:

```
idx company city tax1 tax2 tax3 website lat lng notes
```

where `idx` is a unique positive integer index, `tax` means "taxonomy", and `lat/lng` are latitude and longitude. The csv CAN contain other columns; they will be discarded during finalization. If `lat/lng` are not present at this point, you'll need to go through the process of geocoding, which requires an address.

# Python scripts

The pipeline consist of several distinct "flows", steps which together take the data from initial spreadsheet to final form. They should be run in order. Geocoding and lat/lng correction are optional.

All the scripts for the pipeline are in the pipeline.

## Geocoding (optional)

If you need to obtain lat/lng from address, there are a few options. You can:

* Go to the U.S. Census Bureau's Geocoder, which does batch geocoding via CSV file upload, or programmatic REST access. For these maps, batch is probably good. They offer a sample CSV that shows what format is needed in order to get valid results.
* Use the geocoding script in this repo to geocode the data using the Google Geocoding API. In order to use it, you'll need to paste your API key into the script. (It should be obvious where.) Prerequisite: A valid API key. N.B.: Google's geocoding API is not free! There are plenty of resources elsewhere online about how to set up an API key/account. Usage:

```
python geocode_w_google.py <input_csv> <output_csv>
```

This script requires Python 3.8 or later.

## Lat/lng correction (optional)

If you've attached `lat/lng` to all the data by hand, it's possible you won't need this step. If you used a geocoding service, however, then there's a good chance that several entities will have ended up at exactly the same location, and will end up stacked on top of one another in the map.

To resolve this, we want to spread out the entities that get clustered. Usage:

```
python adjust_location.py <input_csv> <output_csv>
```

## Normalization

It's possible there are alternate names floating around for categories, e.g. "Buildings" vs. "Built Environment". And was it "IoT/IIoT" or "IIoT/IoT"? For us homo sapiens, we don't care, but the code can't handle it. Run

```
python normalize.py <csv_input> <csv_output>
```

to fix these things. 

## Validation


Now we want to check that the data is valid. This consists of several checks:

* all listed categories are valid members of the official taxonomy
* no duplicate entities
* no missing values in critical fields (e.g. lat/lng, company name, primary category)
* no misspelled cities (detected by low-frequency entries similar to others)

Validate the data using the validation script by running

```
python validate.py <source_of_truth_csv>
```

If validation fails, there are issues that need to be corrected in the data before going on to the last step.

If validation passes, we can move on!

## Configuration

If you're updating an existing map, you can skip this section. If you're adding a new one, stay right here!

To configure the new map, we need the following pieces of information:

* A short, unique identifier for the location. By convention, this should be all lowercase, with no spaces, with the only special character allowed being a hyphen ("`-`"). This will be used as the internal identifier for the location, and will show up in the location bar after the `#` character (e.g. `#chicago`).
* `title`: The title to be displayed on the map when your location is selected, e.g. "Silicon Valley Energy Ecosystem".
* `shortName`: The short name of the location, e.g. "Silicon Valley". This value will appear in the location selector dropdown.
* `center`: `[lng, lat]`, the initial position of the map while the data loads for your location.
* `flyTo`: `[lng, lat]`, the position the map will fly to when the data loads for your location. For best visual impact, this should be slightly different from center, so as to create a small amount of motion.

You can see an example of these properties in the config json in the src folder.

## Finalization

Once the data has been validated, and the configuration prepared, we can finalize the data, i.e. convert it into the form in which it will be served in the app. To do this, run the finalization script with

```
python finalize.py <source_of_truth_csv> <location_id>
```

where `location_id` is the ID of the particular map you're working on, as defined in the config, e.g. `silicon-valley` or `chicago`.

If the data is invalid, the operation will fail and you'll have to go back to the validation step.

If the data is valid, the operation will succeed and create a JSON in the appropriate location (`public/data/<location_id>.json`).

Stage any new files using git add, then git commit the result. Finally, push to GitHub. This change is ready for submission and testing!

# Github pages

Ensure that the `package.json` (in repo) and `deploy.yml` (in Actions) file has the correct homepage link. If the Github page site has not been created yet, run `yarn deploy`. If the page has been created, run `yarn build` or commit your changes.