# Digital Equity Map

Research prototype for exploring public computer centers, Connected Communities locations, and Digital Investment Districts in New York City.

## Open the map

The GitHub Pages address for this repository is <https://boryanata.github.io/equity-map-public/>. Changes to this working copy appear there after they are pushed.

The repository root is the static website. To preview this repository locally, run this from its root folder:

```sh
python3 -m http.server 8766 --bind 127.0.0.1
```

Then open <http://127.0.0.1:8766/>. The source CSVs and build scripts live outside this Git repository, in the local project folder.

## Data shown

- 511 fixed public computer centers in the 2026 records of [NYC Open Data's Citywide Public Computer Centers dataset](https://data.cityofnewyork.us/Social-Services/Citywide-Public-Computer-Centers/sejx-2gn3): 467 currently open and 44 temporarily closed. The map shows open centers by default. Four mobile public-data listings have no permanent map points. The 2026 file leaves its Wi-Fi speed and digital literacy columns blank, so those filters are unavailable. Resource and accessibility fields have not been independently checked for this map.
- 106 Connected Communities locations from a project-supplied list, each linked to a 2026 public computer center record. The list also has five mobile service listings without permanent map points. The Connected Communities list has not been updated for 2026; inclusion should not be read as a current funding verification.
- 79 high- or very-high-need Digital Investment District [2020 Neighborhood Tabulation Areas](https://www.nyc.gov/content/planning/pages/resources/datasets/neighborhood-tabulation), identified in a project-supplied list. The list does not contain numeric need scores or the underlying indicators.

The generated `centers.json`, `connected_extra.json`, and `nta.geojson` files contain the project-supplied Connected Communities and district classifications. This repository is public, so those generated classifications are publicly readable. The raw project CSVs and local matching review files are not included. One public record for Shirley Chisholm Recreation Center lists a different address from the project list and current NYC Parks information; the map flags that discrepancy. One public center has conflicting NTA code and point geometry, so it is excluded from district counts pending review.
