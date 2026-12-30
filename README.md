# Weather Station Data Engine

**Java | Statistical Aggregation | Batch Data Processing | AssertJ**

A Java data-processing engine that converts daily rainfall observations into station-level monthly statistics. It ingests individual records or a batch, updates running totals and observation counts, and identifies the station or month with the lowest mean daily rainfall. The implementation deliberately stores aggregates instead of retaining every raw observation.

## Features

- Parse two whitespace-delimited daily weather record formats: a compact month/day format and an extended date-based format.
- Group observations by station identifier using a `HashMap`.
- Ignore missing rainfall records marked `-9999` while counting valid zero-rainfall observations.
- Compute monthly observation counts and mean daily rainfall.
- Find the lowest-mean month within a station and the lowest-mean station for a particular month or across all observed months.

## Architecture

```text
Daily rainfall records
         |
         v
WeatherBureau (parse, filter, group)
         |
         v
HashMap<station ID, WeatherStation>
         |
         v
12 monthly totals + 12 monthly counts
         |
         v
Monthly means and minimum queries
```

For each station and month, mean daily rainfall = cumulative rainfall / number of valid daily observations. The system keeps only two fixed-size arrays per station; an observation updates a single month in constant time after parsing and hash lookup. Ingesting N records takes expected O(N) time and O(S) aggregate storage for S stations, assuming bounded record length. A cross-station minimum query takes O(S) time (there are 12 month slots per station).

## Repository layout

| File | Purpose |
| --- | --- |
| [`WeatherBureau.java`](WeatherBureau.java) | Record parsing, missing-data filtering, station lookup and cross-station comparisons |
| [`WeatherStation.java`](WeatherStation.java) | Monthly statistics and station-level minimum query |
| [`WeatherBureauTest.java`](WeatherBureauTest.java) | 21 conventionally named tests of ingestion and bureau queries |
| [`WeatherStationTest.java`](WeatherStationTest.java) | 16 conventionally named tests of station statistics |
| [`package.bluej`](package.bluej) | BlueJ project metadata |

The original small BlueJ project uses a flat directory and default Java package. The layout is retained to preserve its class and test associations.

## Example

The engine accepts compact records in the form `station_id month day rainfall`, and extended records such as `Station1 100 0.0 0.0 20230907 4.2 0 0 0` (the date token supplies the month and the next token supplies rainfall).

Given this synthetic compact-format input:

```text
North 1 1 0.0
North 1 2 4.0
North 1 3 -9999
South 1 1 1.0
South 2 1 3.0
```

Expected output from the documented aggregation logic:

| Station | Month | Valid records | Mean daily rainfall |
| --- | --- | ---: | ---: |
| North | January | 2 | 2.0 |
| South | January | 1 | 1.0 |
| South | February | 1 | 3.0 |

The lowest-mean January station is `South`. North's zero-rainfall observation is counted, but the missing-value record is discarded.

## Run the engine

The production classes depend only on the Java standard library. Clone this repository and compile them using a JDK with `javac`:

```bash
git clone https://github.com/Sami-Amtout/Weather-Station-Data-Engine.git
cd Weather-Station-Data-Engine
javac WeatherBureau.java WeatherStation.java
```

The project is a library rather than a standalone command-line application. Instantiate `WeatherBureau`, pass a `Scanner` of records to `recordDailySummaries`, and use `getStation` and `lowestStation` to query the resulting aggregates. You can also open the root directory as a BlueJ project.

## Validation

The two original test classes contain 37 conventionally named test methods, including tests of single and batch ingestion, the extended format, invalid months, missing records, zero rainfall, empty data and tied averages. Tests use Virginia Tech's `student.micro.TestCase` and AssertJ; those test libraries are not bundled in the repository. Use the original BlueJ course-library setup with both dependencies available to run the suite. The test count describes methods present in the source, not a measured pass rate or coverage result.

## Scope and limitations

- The engine assumes well-formed whitespace-delimited records; it is not a general CSV parser.
- Counts and means aggregate across years by month number, not separate year-month series.
- A missing or invalid month mean is represented by `-1`; `getLowestMonth()` defaults to January when no data exist. Check counts before interpreting it.
- Within a station, ties retain the earlier month; ties between stations are not guaranteed to have a deterministic ordering because the map is unordered.
- This project performs descriptive statistics and minimum queries, not forecasting, maximum queries, or live weather ingestion.
