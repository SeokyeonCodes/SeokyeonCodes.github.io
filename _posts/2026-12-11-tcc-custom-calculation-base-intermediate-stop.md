---
title: "Charge Calculation: Custom Calculation Base for an Intermediate Stop"
date: 2026-12-11 18:00:00 +0900
categories: [Charge Management, Enhancement]
tags: [charge-calculation, calculation-base, tcc, freight-order, abap, clean-core]
mermaid: true
lang: en
---

## Summary

Standard calculation bases let a rate table depend on the source or destination location, but not on a stop in the middle of the route. When you need "the location where stage 2 starts" as a tariff criterion, build a **custom calculation base**:

1. Define a new calculation base in SPRO.
2. Add a field for it to the communication structure `/SCMTMS/S_TCC_COMM_CALC_BASE`.
3. Write a helper class that implements `/SCMTMS/IF_TCC_CALC_BASE` and fills the value in `GET_CALC_BASE_VALUES`.
4. Assign the field and the helper class to the calculation base (data source binding).

The rate table (or scale) can then use the new base like any standard one.

## Background

In charge calculation, a **calculation base** is the value the engine looks up in a scale or rate table: weight, distance, source location, destination location, and so on. **Data source binding** tells the engine where each calculation base gets its value from: a field in the communication structure and, if needed, a helper class that computes it.

The requirement in this example: for inland freight purchasing, when a freight order or freight booking has two or more stages, the tariff must be chosen by the **intermediate stop**, not by the final destination.

| Stage | From | To |
| --- | --- | --- |
| 1 | Seoul | Busan |
| 2 | Busan | Ulsan |
| 3 | Ulsan | Pohang |

Standard logic would look up the rate for destination *Pohang*. The business wanted the rate for *Busan*, the source location of stage 2.

```mermaid
flowchart LR
  A["Charge calculation<br/>on FO / FB"] --> B[Data source binding<br/>for ZINTERMEDIATE_STOP]
  B --> C[Helper class<br/>GET_CALC_BASE_VALUES]
  C --> D["Read stages<br/>/SCMTMS/CL_TOR_HELPER_STAGE"]
  D --> E[Stage 2 source location]
  E --> F[Return location ID<br/>and UUID]
  F --> G["Scale / rate table lookup"]
```

## Step-by-step

### Step 1. Define the calculation base

SPRO: *Transportation Management → Basic Functions → Charge Calculation → Data Source Binding → Define Calculation Bases*

Create a new calculation base, for example `ZINTERMEDIATE_STOP`. Use the same settings (data type, unit handling) as the standard location-based bases so it behaves like them in scales.

### Step 2. Extend the communication structure

Add a custom field to `/SCMTMS/S_TCC_COMM_CALC_BASE` with an append structure. This is the field the engine reads for your calculation base.

### Step 3. Create the helper class

Create a class that implements `/SCMTMS/IF_TCC_CALC_BASE`. The only method you need to fill is `GET_CALC_BASE_VALUES`.

To see how SAP does it for standard location bases, read `/SCMTMS/CL_TCC_CB_LOCATION_ID`. It is the best template for a location-type calculation base.

### Step 4. Bind the data source

Go back to the calculation base in SPRO and assign:

- **Field**: the custom field from step 2
- **Helper class**: the class from step 3

### Step 5. Use it in a scale

Create (or change) a scale that uses `ZINTERMEDIATE_STOP` as its base, and maintain rates per location. Then recalculate charges on a test freight order with three stages.

## The helper class

The logic has three parts: read the stages of the document, take stage 2, return its source location.

```abap
METHOD /scmtms/if_tcc_calc_base~get_calc_base_values.

  DATA: lt_stage TYPE /scmtms/t_tor_stage,
        lt_key   TYPE /bobf/t_frw_key.

  " 1. Read the stages of the freight document (sorted by stage sequence)
  lt_key = CORRESPONDING #( it_requests MAPPING key = key ).

  /scmtms/cl_tor_helper_stage=>get_stage(
    EXPORTING it_root_key = lt_key
    IMPORTING et_stage    = lt_stage ).

  " 2. The intermediate stop is the source location of stage 2
  READ TABLE lt_stage ASSIGNING FIELD-SYMBOL(<ls_stage>) INDEX 2.
  IF sy-subrc <> 0.
    RETURN.   " single-stage document: no intermediate stop
  ENDIF.

  " 3. Return the location as the calculation base value
  LOOP AT it_calc_base_keys ASSIGNING FIELD-SYMBOL(<ls_calc_base_key>).
    READ TABLE ct_calc_base_values ASSIGNING FIELD-SYMBOL(<ls_value>)
         WITH TABLE KEY calc_base_key COMPONENTS calc_base_key = <ls_calc_base_key>.
    CHECK sy-subrc = 0.

    <ls_value>-qty_value_char = <ls_stage>-source_stop-log_locid.     " location ID
    <ls_value>-qty_value_raw  = <ls_stage>-source_stop-log_loc_uuid.  " location UUID
  ENDLOOP.

ENDMETHOD.
```

If you need more than the location ID (for example a location attribute), read the location master with the BOPF service manager of `/SCMTMS/IF_LOCATION_C=>SC_BO_KEY`, node `ROOT`, using `source_stop-log_loc_uuid` as the key.

## Result

| | Rate looked up by |
| --- | --- |
| Before | Destination location (Pohang) |
| After | Intermediate stop (Busan) |

## Pitfalls

- **Several documents in one call.** The engine may pass more than one document in `IT_REQUESTS`. The example reads the stages of all of them into one table and takes line 2, which is only correct for one document at a time. For mass calculation, group the stages by document (root key) and map each result to its own calculation base value (verification needed: check how `CT_CALC_BASE_VALUES` relates to each request in your release).
- **"Stage 2" is a business rule.** It works for the route pattern in this example. If routes can have pre-carriage stages or other patterns, decide which stop counts as the intermediate stop and code that rule explicitly.
- **Single-stage documents.** Without stage 2, no value is returned. Make sure the scale has a sensible default, or the charge line will fail.

## Clean Core view

| Part | Clean Core level | Note |
| --- | --- | --- |
| Calculation base + data source binding in SPRO | Configuration | The extension point SAP intends for this purpose. |
| Helper class implementing `/SCMTMS/IF_TCC_CALC_BASE` | Level C (estimate) | Uses a TM-internal interface and helper class (`/SCMTMS/CL_TOR_HELPER_STAGE`), not released APIs. Verification needed with ATC clean core checks. |
| Append to `/SCMTMS/S_TCC_COMM_CALC_BASE` | Level C (estimate) | Classic DDIC append to an SAP structure. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [SAP Transportation Management – SAP Help Portal](https://help.sap.com/docs/SAP_TRANSPORTATION_MANAGEMENT)
- Standard helper class to compare with: `/SCMTMS/CL_TCC_CB_LOCATION_ID`
