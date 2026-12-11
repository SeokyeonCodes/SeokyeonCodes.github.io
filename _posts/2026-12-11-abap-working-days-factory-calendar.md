---
title: "ABAP: Count and Add Working Days with the Factory Calendar (SCAL)"
date: 2026-12-11 20:10:00 +0900
categories: [Development, ABAP Snippets]
tags: [factory-calendar, scal, date, abap]
mermaid: true
lang: en
---

## Summary

To calculate due dates or lead times in working days, use the **factory calendar** maintained in transaction `SCAL`:

- `DATE_CONVERT_TO_FACTORYDATE` turns a calendar date into a *factory date* (a running number that only counts working days) and tells you whether the date is a working day.
- `FACTORYDATE_CONVERT_TO_DATE` turns a factory date back into a calendar date.

With these two, "add N working days" and "count working days between two dates" become simple arithmetic.

## Background

A factory calendar defines which days are working days (weekdays, public holidays from a holiday calendar, special rules). It is maintained in `SCAL` (authorization objects `S_TCODE` and `S_CALENDAR`). In TM it is also used in selection profiles and locations, so using the same calendar in custom code keeps dates consistent.

```mermaid
flowchart LR
  D1[Calendar date] -->|DATE_CONVERT_TO_FACTORYDATE| F1[Factory date number]
  F1 -->|+ N working days| F2[Factory date number]
  F2 -->|FACTORYDATE_CONVERT_TO_DATE| D2[Calendar date]
```

## Step-by-step

### 1. Check the calendar

In `SCAL`, open your factory calendar ID and check its validity range. Dates outside the range raise `DATE_AFTER_RANGE` / `DATE_BEFORE_RANGE`.

### 2. Add N working days

```abap
DATA: lv_factdate TYPE scal-facdate,
      lv_result   TYPE sy-datum.

CALL FUNCTION 'DATE_CONVERT_TO_FACTORYDATE'
  EXPORTING
    correct_option      = '+'          " non-working day → next working day
    date                = lv_start
    factory_calendar_id = lv_calid     " your factory calendar ID
  IMPORTING
    factorydate         = lv_factdate
  EXCEPTIONS
    OTHERS              = 1.
IF sy-subrc <> 0.
  RETURN.
ENDIF.

lv_factdate = lv_factdate + lv_working_days.

CALL FUNCTION 'FACTORYDATE_CONVERT_TO_DATE'
  EXPORTING
    factorydate         = lv_factdate
    factory_calendar_id = lv_calid
  IMPORTING
    date                = lv_result
  EXCEPTIONS
    OTHERS              = 1.
```

### 3. Count working days between two dates

```abap
DATA: lv_fd_from TYPE scal-facdate,
      lv_fd_to   TYPE scal-facdate.

CALL FUNCTION 'DATE_CONVERT_TO_FACTORYDATE'
  EXPORTING correct_option = '+' date = lv_from factory_calendar_id = lv_calid
  IMPORTING factorydate    = lv_fd_from
  EXCEPTIONS OTHERS = 1.

CALL FUNCTION 'DATE_CONVERT_TO_FACTORYDATE'
  EXPORTING correct_option = '-' date = lv_to factory_calendar_id = lv_calid
  IMPORTING factorydate    = lv_fd_to
  EXCEPTIONS OTHERS = 1.

DATA(lv_working_days) = lv_fd_to - lv_fd_from.   " working days from LV_FROM to LV_TO
```

Whether the start and end day count is a business decision. Adjust with `correct_option` and +1/−1 to match your rule.

### 4. Alternative: day-by-day loop

The original version of this note walked from the start date one day at a time, used `WORKINGDAY_INDICATOR` from `DATE_CONVERT_TO_FACTORYDATE` to detect working days, and moved forward with `RP_CALC_DATE_IN_INTERVAL`. That works, but it calls the function module once per day; the factory-date arithmetic above needs only two calls regardless of the range.

## Pitfalls

- **Calendar validity.** Factory calendars have a "valid from/to year". Extend them every year, or date calculations in the new year fail.
- **Which calendar?** Use the calendar of the relevant location or plant, not a hard-coded ID.
- **Time zones.** Factory dates are dates without time. Convert TM timestamps to the location's local date first.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| `DATE_CONVERT_TO_FACTORYDATE` / `FACTORYDATE_CONVERT_TO_DATE` | Level B (estimate) | Classic, widely used function modules. |
| ABAP Cloud: `CL_FHC_CALENDAR_RUNTIME` (`create_factorycalendar_runtime`, `add_workingdays_to_date`) | Level A | Released API used in [SAP's ABAP environment tutorial](https://developers.sap.com/tutorials/abap-environment-use-factory-calendar.html). Check availability on-premise in your release (verification needed). |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).
