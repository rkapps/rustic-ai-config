# FRED series and geography reference files

Location: `rustic-ai-config/common/economic/data`

Reference data for the economic ("why") agent, shared by all clients. These files describe which FRED series apply at each geographic level and the geography they are keyed on. The populate pipeline loads them into the common MongoDB. The agent does not read the files at runtime.

## Files

### FRED series

| File | Level | Contents |
| --- | --- | --- |
| `general-fred-series.json` | National | 16 general economy series: prices, income, spending, sentiment, housing, mortgage rate |
| `furniture-fred-series.json` | National | 12 furniture-industry series: store sales, inventories, employment, PPI, production, spending |
| `furniture-state-fred-series.json` | State | 7 series as templates, expanded for each state |
| `furniture-county-fred-series.json` | County | 4 housing series as templates, expanded for each county |
| `furniture-metro-fred-series.json` | Metro (MSA) | Retail trade jobs (template) and unemployment (lookup) |

Older files kept for reference: `common-fred-series.json` (previous general list) and `common-state-fred-series.json` (its four series are also in the furniture state file).

### Geography

| File | Contents |
| --- | --- |
| `geo_states.json` | 51 states: `id`, `state_code`, `state_name`, `state_fips`, `geoid` |
| `geo_counties.json` | 3,143 counties: `id`, `county_fips`, `county_name`, `state_code`, `state_fips` |
| `geo_regions.json` | Census-style regions (northeast, midwest, south, west) and `national`, each with a `state_fips` list |

## Series templates

State, county and metro files hold templates with placeholders:

- `{state_fips}`, `{state_code}`, `{state_name}`
- `{county_fips_int}` (county FIPS with no leading zero, for example `4019` for Pima County, AZ), `{county_name}`
- `{cbsa_code}`, `{series_state_fips}`, `{metro_name}`

The metro `series_state_fips` is the state of the metro's principal city, not the state of the location (the Washington metro uses 11).

Some IDs cannot be built from a pattern and must be looked up:

- **County unemployment**, for example `AZPIMA9URN`.
- **Metro unemployment**, for example `TUCS004UR`. The format is a 4-letter abbreviation, 3 digits and `UR` (smoothed seasonally adjusted) or `URN` (not seasonally adjusted). The first digit is an arbitrary disambiguator, so the ID cannot be derived.

Both can be resolved from FRED's tag listing: `fred/tags/series?tag_names=unemployment;rate;msa;monthly`.

## Usage

1. The populate job reads the geography files and expands the templates for every state, county and metro into the common database (`series_catalog`).
2. It checks each series against the FRED API and records its latest observation. Series older than 6 months are marked `stale` and not used.
3. A client's own taxonomy supplies only geography keys for each location (`state_fips`, `county_fips`, `cbsa_code`, region). The agent finds the series in the catalog by those keys and the industry.
4. The agent sends series IDs and dates to the data tool. The tool needs no geography logic.

## Conventions

- Mongo keys are `id`, not `_id`.
- Use data no older than 6 months for outside economic data.
- Furniture-retailer employment is published at state level only. County and metro use housing, labor and total retail trade as proxies.
- State furniture employment is under a broader code for some states (Arizona): `SMU{state_fips}000004244900001` is the fallback for `SMU{state_fips}000004244910001`.

## Known gaps

- Metro retail trade IDs (`SMU{series_state_fips}{cbsa_code}4200000001`) are mostly unverified. Metros that BLS publishes as divisions use different area codes.
- The county-to-CBSA mapping is not in these files. Load the Census delineation file to cover all counties.
- Some series need a last-observation check against the 6-month rule, including quarterly ones.