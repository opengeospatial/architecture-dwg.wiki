## OGC API - Features

| OGC API - Features 1.0.1 | WFS 2.0  |
|---|---|
|Modular, part 1 are the capabilities that almost everyone sharing a geospatial feature dataset will need|One standard for everything|
|Consistent with Web architecture|RPC with HTTP as a tunnel, HTTPS not officially supported|
|Reuse web standards where possible (mainly IETF, OAI)|OGC-specific capabilities, exception codes, etc.|
|Read-only (GET), transactional capabilities added by part 4 |Transactions: an optional conformance class|
|WGS84 only (longitude, latitude, optional elevation), additional CRS's supported in part 2|Any CRS|
|Very simple filtering, more advanced capabilities added by part 3 and future extensions|Support for Filter Encoding|
|No URI has a mandatory query parameter (sensible defaults)|Knowledge about query parameters essential to create a valid request|
|Schemaless, schema support added in part 3, 4 and future extensions|GML application schemas are mandatory|
|Features can be organized into collections as needed for the intended use of the API|Features are organized by feature type|
|No encoding is mandatory, but recommended encodings for all resources that can change with time (currently JSON and HTML)|XML mandatory|
|One landing page per dataset|Dataset is not a concept discussed in WFS|
|One API can provide other resources from the dataset, e.g. tiles, maps|Separate WMTS/WMS endpoints needed, with unspecified relationship|




## OGC API - Environmental Data Retrieval

| OGC API - EDR 1.1.0 | WCS 2.0  |
|---|---|
|Single standard for all EDR conformance classes|Modular|
|Consistent with Web architecture|RPC with HTTP as a tunnel, HTTPS not officially supported|
|Reuse web standards where possible (mainly IETF, OAI)|OGC-specific capabilities, exception codes, etc.|
|JSON as primary encoding|XML as primary encoding|
|Constrained to specific geometry query types|Any CRS|


Further OGC API - EDR comparison at https://docs.ogc.org/is/19-086r6/19-086r6.html#_2f862fbe-360f-4cfe-9784-a684f7a4027b


## OGC API - Tiles

| OGC API - Tiles 1.0.0 | WMTS 1.0.0  |
|---|---|
|Modular|One standard for everything|
|Consistent with Web architecture|RPC with HTTP as a tunnel, HTTPS not officially supported|
|Reuse web standards where possible (mainly IETF, OAI)|OGC-specific capabilities, exception codes, etc.|
|JSON as primary encoding|XML as primary encoding|
|Supports map tiles, tiled vector data (e.g. Mapbox Vector Tiles), and tiled coverage data|Only supports map tiles|
|FeatureInfo capability not available in Part 1|Supports FeatureInfo capability|

