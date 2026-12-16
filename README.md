# BoM website API (unofficial)

Reference material for `https://api.bom.gov.au/apikey/v1`, the API behind the Bureau of Meteorology website. It is **not published or supported by the Bureau**, and it may be incomplete, wrong or change without notice.

## Files

| Output | What it is |
| --- | --- |
| `bom-api-openapi.yaml` | OpenAPI 3.0.3 description of 14 `GET` endpoints |
| `bom-api-browser.html` | Single-page browser for the same endpoints ([published copy](https://claude.ai/artifact/6UMQAPmnvBs6W3d4j1kefn), private unless shared) |

## Using the spec

Import `bom-api-openapi.yaml` into Swagger Editor, Postman or Bruno. It has not been run through an OpenAPI validator.

## Using the browser

Open the HTML file or the published copy. Filter the list, expand an endpoint, edit its parameters and copy the URL. It shows response fields where known, but does not send requests.

The page holds its own copy of the spec, so editing the YAML does not update it.

## Endpoints

| Group | Path | Key from |
| --- | --- | --- |
| Locations | `/locations/places/autocomplete` | Place name |
| Locations | `/locations/places/details/place/{place_id}` | Place search |
| Forecasts | `/forecasts/daily/{x}/{y}` | Place grid cell |
| Forecasts | `/forecasts/1hourly/{x}/{y}` | Place grid cell |
| Forecasts | `/forecasts/3hourly/{x}/{y}` | Place grid cell |
| Forecasts | `/forecasts/astro/{lon}/{lat}` | Coordinates |
| Forecasts | `/forecasts/texts` | Area code (`aac`) |
| Forecasts | `/forecasts/tidal/{aac}` | Tidal area code |
| Observations | `/observations/latest/{station_id}/atm/surf_air` | Station ID |
| Observations | `/observations/recent/{station_id}/atm/surf_air` | Station ID |
| Observations | `/observations/extremes/latest/atm/surf_air` | Station ID |
| Observations | `/observations/latest-list/atm/surf_air` | Station IDs |
| Warnings | `/warnings/list` | Coordinates (`lon,lat`) |
| Warnings | `/warnings/warning/{product_id}` | Warning product ID |

## Sources and confidence

- Most endpoints come from [community documentation](https://github.com/flcdrg/bureau_of_meteorology/blob/f94ca40153a43d2cbdaa20967f490e9ee2720e5a/api%20doc/NewAPI.md) with trimmed samples. Apart from the live checks listed here, they were not tested for this work.
- Place details fields were checked against three live calls without query parameters (Darwin City, Lobethal and Mount Buller, 14 December 2026).
- Latest observation fields were checked against live calls (stations 83024 Mount Buller and 14015 Darwin Airport, 15 December 2026).
- Recent observations (station 14015) and the observation list item shape were checked against live calls on 15 December 2026. A two-station list (14015 and 14318) was checked from a response captured separately.
- Tide prediction fields were checked against one live call (SA_TP017, 15 December 2026).
- Place autocomplete fields were checked against one live call (Darwin City NT, 14 December 2026).
- The warning detail schema comes from one live response (`IDN21035`, Severe Thunderstorm Warning, 14 December 2026).
- Which query parameters are required is partly assumed.

## Known gaps

- Item fields for `/warnings/list`.
- Warning detail for flood, marine and other warning types.
- Response fields for 3-hourly forecasts and observation extremes. Some other schemas are placeholders.

## Parsing notes

- Any observation reading can be `null`, and this varies by station.
- Match `obs_list` entries on station number, not position.
- Forecast and observation wind speeds marked `mps` are metres per second.
- Many warning text fields contain HTML. Sanitise before display.
- `is_hazard` is a string, not a boolean.
- `expires_datetime_utc` and `valid_end_datetime_utc` can differ.

## Terms of use

Check the Bureau's [copyright](http://www.bom.gov.au/other/copyright.shtml) and [disclaimer](http://www.bom.gov.au/other/disclaimer.shtml) pages before using the data. For production or commercial use, see the Bureau's [data services](https://www.bom.gov.au/resources/data-services). Don't rely on this unofficial API alone for safety warnings.
