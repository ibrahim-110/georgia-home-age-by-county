# Age of homes in Georgia by county, 2020-2024 Census estimates

When homes were built in each of Georgia's 159 counties, grouped into three eras: before 1980, 1980 to 1999, and 2000 or later. Based on the Census Bureau's American Community Survey, 2020-2024 5-year estimates, with margins of error.

The middle group is useful to anyone who works on plumbing or water damage, because it covers most of the years polybutylene water pipe was installed (about 1978 to 1995).

Cherokee County and its cities, with notes on pipes by era: [Cherokee County home age and pipe era](https://waterdamagecantonga.com/research/cherokee-county-home-age-plumbing)

## Main figures

- Georgia has about 4.54 million housing units. The median was built in 1992, against 1980 for the country.
- 33.4% (±0.2) of Georgia homes, about 1.52 million, were built from 1980 to 1999. The national share is 25.3%.
- Fulton, Cobb, DeKalb and Gwinnett counties hold about a third (34%) of those homes.
- Eight counties have a median year of 2000 or later: Bryan (2005), Forsyth (2004), Jackson and Paulding (2002), and Barrow, Cherokee, Effingham and Henry (2001).
- The lowest medians are in Dougherty and Taliaferro counties (1975) and Chattooga County (1976). Taliaferro's margin of error is five years.

| Most homes built 1980 to 1999 | Homes | Share of the county's homes |
|---|---|---|
| Gwinnett County | 153,124 (±3,478) | 44.9% (±1.0) |
| Fulton County | 138,356 (±3,250) | 27.3% (±0.6) |
| Cobb County | 132,044 (±2,969) | 42.0% (±0.9) |
| DeKalb County | 96,041 (±2,489) | 29.0% (±0.8) |
| Cherokee County | 38,542 (±1,725) | 36.2% (±1.6) |

By share, Fayette County is highest at 49.4% (±2.3).

## Files

**data/georgia-county-home-age.csv** (161 rows: 159 counties, Georgia and the United States)

| Column | Meaning |
|---|---|
| county_fips | Census county code. Blank for Georgia and the United States |
| housing_units, median_year_built | ACS estimates |
| pct_before_1980, pct_1980_1999, pct_2000_or_later | Share of housing units built in each era |
| homes_1980_1999 | Number of housing units built from 1980 to 1999 |
| columns ending in _moe | 90% margin of error for the column before it. Percentage points for shares, years for medians |

**data/georgia-county-homes-by-decade.csv** (1,590 rows): the Census counts behind the table, by county and decade built, with margins of error.

## Method

Source tables are B25034 (Year Structure Built) and B25035 (Median Year Structure Built), ACS 2020-2024 5-year, retrieved through Census Reporter on December 26, 2026. Census decades were added into three eras. Margins of error for the groups and shares use the Census Bureau's approximation formulas; where several decades had an estimate of zero, only the largest of their margins was counted.

## Limits

- The survey asks when a building was built, not what its pipes are made of. Nothing here counts homes with polybutylene.
- Census decades do not line up with the polybutylene years: 1978 and 1979 fall in the group before 1980, and 1996 to 1999 fall in the 1980 to 1999 group.
- Small counties have wide margins of error. Do not rank counties whose margins overlap.
- Housing units include apartments, mobile homes and vacant homes.
- The Census Bureau has not reviewed this analysis.

## Sources

- US Census Bureau, American Community Survey 2020-2024 5-year estimates, [table B25034](https://data.census.gov/table/ACSDT5Y2024.B25034) and [table B25035](https://data.census.gov/table/ACSDT5Y2024.B25035)
- [Census Reporter](https://censusreporter.org/), used to retrieve the tables
- This Old House, [How to Replace Polybutylene Piping with PEX](https://www.thisoldhouse.com/plumbing/how-to-replace-polybutylene-piping-with-pex) (polybutylene installation years)

The files are also archived on Zenodo: [doi.org/10.5281/zenodo.25650786](https://doi.org/10.5281/zenodo.25650786)

## License and who made this

The tables are shared under CC BY 4.0. The underlying estimates are Census Bureau data; please credit the Census Bureau for them.

Compiled by Canton Water Damage Repair, waterdamagecantonga.com. It is a referral service that connects callers with independent local restoration companies and may be paid for calls. It is not a contractor or a government office.
