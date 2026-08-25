# Electricity Reliability & Outage Intelligence — Methodology

## 1. Purpose

This document describes the methodology used to transform raw electricity and fault data into the Electricity Reliability & Outage Intelligence Power BI dashboard.

The project focuses on understanding electricity reliability through multiple indicators rather than relying on a single measure.

The analysis combines monthly electricity data with recorded fault/outage information to identify patterns in fault frequency, outage duration, and periods of elevated reliability risk.

---

## 2. Data Sources

### NBS Electricity Dataset

The NBS dataset covers:

* 2015–2025
* 12 monthly observations per year
* 132 monthly observations in total

The source data was inspected and transformed into a consistent monthly date structure.

### Mendeley Fault Dataset

The Mendeley dataset covers:

* 2017–2024
* 2,324 recorded fault events

The fault records contain reporting and restoration/clearance information used for outage analysis where valid datetime information was available.

---

## 3. Data Inspection

Before transformation, the datasets were inspected to understand:

* Available sheets
* Column names
* Data types
* Missing values
* Duplicate records
* Date ranges
* Monthly/yearly coverage
* Availability of fault and restoration information

This stage was used to establish the actual structure of the supplied datasets before creating analytical fields.

No synthetic records or invented feeder/location identifiers were introduced.

---

## 4. NBS Data Preparation

The NBS data was converted into a structured monthly format.

The date field was standardised so that each observation represented the corresponding month.

The resulting dataset was validated to confirm:

* 12 months were present for every year from 2015 to 2025.
* Dates followed a consistent monthly pattern.
* Duplicate records were checked.
* Missing values were identified before modelling.

The validated NBS dataset was then prepared for integration with the monthly fault/outage metrics.

---

## 5. Mendeley Fault Data Preparation

The Mendeley fault dataset required additional preparation because reporting and restoration information was stored across separate date/time fields.

The following fields were prepared:

* Reported date
* Reported time
* Cleared/restored date
* Restoration time

These fields were combined where usable to create:

* `Reported_DateTime`
* `Restored_DateTime`

The difference between these timestamps was then used to calculate outage duration.

---

## 6. Outage Duration Validation

Calculated outage durations were validated before being used in the analysis.

The validation included checking for:

* Missing reported datetime values
* Missing restored datetime values
* Missing calculated durations
* Negative outage durations
* Invalid datetime combinations

Records without sufficient datetime information were not artificially assigned an outage duration.

This was important because the analysis needed to preserve the distinction between:

**no recorded value** and **zero outage duration**.

---

## 7. Monthly Aggregation

The fault-level information was aggregated to the monthly level so it could be analysed alongside the NBS monthly dataset.

The resulting monthly analytical dataset contains:

| Metric                 | Purpose                           |
| ---------------------- | --------------------------------- |
| `NBS_Total_Value`      | Monthly NBS electricity value     |
| `Fault_Count`          | Number of recorded fault events   |
| `Total_Outage_Hours`   | Combined recorded outage duration |
| `Average_Outage_Hours` | Average recorded outage duration  |
| `Maximum_Outage_Hours` | Maximum recorded outage duration  |

The monthly structure allows the analysis to compare changes in electricity values and recorded reliability indicators over time.

---

## 8. Reliability Risk Analysis

A Reliability Risk Score was incorporated into the Power BI analysis to provide a comparative indicator of periods requiring greater attention.

The score is used as an analytical construct within this project.

It is **not presented as an official electricity utility reliability standard or regulatory reliability index**.

The purpose of the score is to make relative risk easier to identify within the dashboard and to support dynamic analysis.

---

## 9. Data Model

The Power BI model uses a dedicated date table alongside the electricity reliability dataset.

The date table provides the time dimension required for:

* Year filtering
* Monthly analysis
* Time-based visualisation
* Dynamic calculations
* Cross-page filtering

The model was designed so that time-based filtering could be applied consistently across the report.

---

## 10. Power BI Measures

DAX measures were created to support the analytical layer of the dashboard.

These measures include calculations for:

* Fault frequency
* Total outage hours
* Average outage duration
* Maximum outage duration
* Reliability risk
* Worst reliability period
* Dynamic key reliability findings

The dynamic finding was designed to respond to the selected year rather than displaying a fixed statement.

For example, changing the year filter changes the identified highest-risk period and its associated reliability metrics.

---

## 11. Dashboard Design

The final dashboard was deliberately separated into five analytical pages.

### Page 1 — Executive Overview

Provides the high-level reliability picture.

### Page 2 — Reliability & Outage Analysis

Examines reliability and outage behaviour over time.

### Page 3 — Power Reliability — Key Insights & Risk Analysis

Focuses on risk identification and dynamic analytical findings.

### Page 4 — Power Reliability — Executive Summary

Provides a concise executive-level view of the most important reliability indicators.

### Page 5 — Fault Details

Provides drill-through access to detailed fault-level information without overcrowding the main analytical pages.

---

## 12. Interactivity

The report incorporates:

* Year filtering
* Date filtering where applicable
* Cross-filtering
* Dynamic DAX measures
* Dynamic key findings
* Drill-through analysis

The drill-through design separates executive analysis from detailed investigation.

A user can therefore move from an identified reliability issue to supporting fault-level information without placing all underlying records on the executive pages.

---

## 13. Data Quality Principles

Several principles were followed throughout the project:

### No synthetic data

No artificial records were created to fill gaps.

### No invented identifiers

Feeder, location, or distribution identifiers were not created where they were not present in the supplied data.

### Missing is not zero

Missing outage information was not automatically converted into zero.

### Source structure first

The supplied datasets were inspected before analytical fields were created.

### Validation before modelling

Date coverage, duplicates, missing values and duration validity were checked before the final Power BI model was built.

---

## 14. Limitations

The NBS and Mendeley datasets represent different aspects of electricity performance.

They should therefore not be interpreted as if they were originally collected as one unified measurement system.

The analysis uses a common time-based structure to examine their relationship and patterns.

The Mendeley dataset also contains records where complete reporting/restoration datetime information is unavailable. Consequently, outage-duration metrics are dependent on the availability and quality of the underlying datetime information.

The Reliability Risk Score is an analytical indicator created for this project and should not be interpreted as an official industry reliability metric.

---

## 15. Analytical Workflow

The complete workflow can be summarised as:

```text
Raw NBS Data
      +
Raw Mendeley Fault Data
      ↓
Data Inspection
      ↓
Data Quality Validation
      ↓
Date Standardisation
      ↓
Fault Datetime Construction
      ↓
Outage Duration Calculation
      ↓
Fault-Level Validation
      ↓
Monthly Aggregation
      ↓
NBS + Fault/Outage Integration
      ↓
Reliability Metrics
      ↓
DAX Analytical Layer
      ↓
Power BI Data Model
      ↓
Interactive Reliability Dashboard
      ↓
Risk & Reliability Intelligence
```

---

## 16. Outcome

The methodology produced a structured analytical model capable of examining:

* Electricity values over time
* Fault frequency
* Total outage exposure
* Average outage duration
* Maximum outage duration
* Relative reliability risk
* High-risk periods
* Supporting fault-level records

The final Power BI report turns these measures into an interactive reliability intelligence system rather than a collection of standalone charts.
