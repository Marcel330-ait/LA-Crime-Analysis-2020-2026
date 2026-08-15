# Los Angeles Crime Analysis (2020鈥�2024)

A distributed data-analysis project examining reported crime patterns across Los Angeles using PySpark and Spark SQL in Databricks. The analysis covers crime categories, LAPD areas, temporal patterns, geographic filtering, and a status-based resolution proxy.

## Project Highlights

- Processed **1,004,894 reported crime records** covering January 2020 through December 2024.
- Analyzed **140 crime categories across 21 LAPD areas**.
- Identified vehicle theft as the most frequent category with **115,184 records**.
- Identified Central (**69,668**), 77th Street (**61,756**), and Pacific (**59,513**) as the three highest-volume LAPD areas.
- Parsed occurrence dates and engineered weekday, month, hour, and time-period features.
- Built a PySpark UDF to filter Saturday incidents within a defined Downtown Los Angeles latitude-longitude boundary.
- Compared a status-based resolution proxy across crime categories.

## Selected Findings

| Finding | Result |
| --- | ---: |
| Total records | 1,004,894 |
| Crime categories | 140 |
| LAPD areas | 21 |
| Most frequent category | Vehicle theft 鈥� 115,184 |
| Highest-volume area | Central 鈥� 69,668 |
| Identity-theft resolution proxy | 1.58% of 62,536 records |
| Vehicle-theft resolution proxy | 6.40% of 115,184 records |

The resolution measure is a **proxy**, calculated from records whose status was Adult Arrest, Adult Other, Juvenile Arrest, or Juvenile Other. It does not represent an official LAPD clearance rate.

## Workflow

1. Load the 301 MB CSV into a Spark DataFrame with inferred schema.
2. Register temporary views for distributed Spark SQL analysis.
3. Parse occurrence timestamps and engineer calendar features.
4. Aggregate crime volume by category, LAPD area, month, weekday, hour, and time segment.
5. Apply a PySpark UDF-based geographic filter for Downtown Los Angeles.
6. Examine high-volume area/category/hour combinations.
7. Calculate and interpret the status-based resolution proxy by category.

## Technologies

PySpark, Spark SQL, Python, Databricks, Databricks SQL, Unity Catalog Volumes

## Repository Contents

- [`LA Crime Analysis 2020-2026.ipynb`](./LA%20Crime%20Analysis%202020-2026.ipynb) 鈥� full Databricks analysis and saved SQL outputs

## How to Run in Databricks

1. Create or select a Databricks workspace with Spark enabled.
2. Upload the Los Angeles crime CSV to a Unity Catalog volume.
3. Update `data_path` and `crime_path` in the notebook to match the uploaded file.
4. Import the notebook and run the cells in order.

## Limitations

- The dataset contains reported incidents, not every crime that occurred.
- Geographic filtering uses a rectangular latitude-longitude boundary and is only an approximation of Downtown Los Angeles.
- The status-based resolution percentage is an analytical proxy, not an official case-clearance metric.
- The data covers 2020鈥�2024 even though the local source filename includes a 2026 extraction date.
