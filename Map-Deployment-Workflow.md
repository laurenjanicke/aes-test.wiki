This page documents the process for how to get from a spreadsheet of companies to a new map, deployed to the site.

# Table of Contents

* The spreadsheet
* Python scripts
* Github pages

# The spreadsheet

At this point, we assume you have a list of POIs in a spreadsheet, and it's been exported to a csv. The csv MUST contain the following columns, in any order:

```
idx company city tax1 tax2 tax3 website lat lng notes
```

where `idx` is a unique positive integer index, `tax` means "taxonomy", and `lat/lng` are latitude and longitude. The csv CAN contain other columns; they will be discarded during finalization. If `lat/lng` are not present at this point, you'll need to go through the process of geocoding, which requires an address.

