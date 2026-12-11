---
title: "POWL: Open a TM Worklist from ABAP with WDY_EXECUTE_IN_PLACE"
date: 2026-12-11 18:40:00 +0900
categories: [UI, POWL]
tags: [powl, web-dynpro, fpm, navigation, abap]
mermaid: true
lang: en
---

## Summary

To jump from your own screen (an FPM app, an ALV report, a button anywhere) into a TM worklist such as *Freight Orders*, call the standard POWL Web Dynpro application with function module `WDY_EXECUTE_IN_PLACE`:

- Application: `/SCMTMS/WDA_POWL_OVP`
- Mandatory URL parameter: `applid` = the POWL application ID (for example `SCMTMS_POWL_OM_FWO`)
- Optional: your own parameters, which your enhancements can read to control the worklist (default tab, view, etc.)

## Background

TM worklists (POWL, *Personal Object Worklist*) all run in one Web Dynpro/FPM application. Which worklist you see is decided by the **POWL application ID** (`applid`). Transaction `POWL_COCKPIT` lists the application IDs and their queries.

```mermaid
flowchart LR
  A[Your ABAP code] -->|application + parameters| B[WDY_EXECUTE_IN_PLACE]
  B --> C["/SCMTMS/WDA_POWL_OVP<br/>applid=SCMTMS_POWL_OM_FWO"]
  C --> D[Freight order worklist]
  C -.->|custom parameter| E[Your POWL enhancement<br/>reads it via FPM app parameters]
```

## Step-by-step

### 1. Find the application ID

Open `POWL_COCKPIT` and look up the worklist you want. Note its application ID.

### 2. Call the application

```abap
DATA: lt_parameters TYPE tihttpnvp,
      lv_out_url    TYPE string.

lt_parameters = VALUE #(
  ( name = `applid`   value = `SCMTMS_POWL_OM_FWO` )   " mandatory: which POWL
  ( name = `TEST_KEY` value = `TEST_VALUE` ) ).        " optional: your own parameter

CALL FUNCTION 'WDY_EXECUTE_IN_PLACE'
  EXPORTING
    application         = '/SCMTMS/WDA_POWL_OVP'   " standard POWL application
    parameters          = lt_parameters
  IMPORTING
    out_url             = lv_out_url
  EXCEPTIONS
    invalid_application = 1
    browser_not_started = 2
    action_cancelled    = 3
    OTHERS              = 4.
IF sy-subrc <> 0.
  MESSAGE 'Worklist could not be opened' TYPE 'S' DISPLAY LIKE 'E'.
ENDIF.
```

`lv_out_url` contains the generated URL. You can also use it as a link target (for example in a Fiori tile or an e-mail).

### 3. Read your own parameter (optional)

Inside a POWL enhancement, read the parameter from the FPM application parameters:

```abap
DATA lv_value TYPE string.
cl_fpm_factory=>get_instance( )->mo_app_parameter->get_value(
  EXPORTING iv_key   = 'TEST_KEY'
  IMPORTING ev_value = lv_value ).
```

The posts [Set the default query tab and view](/posts/powl-default-query-tab-and-view/) show how to use such a parameter.

## Pitfalls

- **`applid` is case-sensitive in the URL** and must exist in `POWL_COCKPIT`, otherwise the POWL shows an empty screen.
- **SAP GUI vs. browser.** In SAP GUI, the function opens the app in place or in the browser depending on GUI settings. Test in the client your users actually use.
- **Authorizations** for the POWL type still apply. A user without access sees no queries.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| `WDY_EXECUTE_IN_PLACE` from classic ABAP | Level B (estimate) | Classic, widely used Web Dynpro API. Verification needed in the Cloudification Repository. |
| Fiori launchpad intent-based navigation (semantic object/action) | Level A | Preferred when the source app is a Fiori app. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [POWL: how to configure a custom TM query as a functional consultant (SAP Community)](https://community.sap.com/t5/supply-chain-management-blog-posts-by-members/powl-how-to-configure-a-custom-tm-query-as-a-functional-consultant/ba-p/14268633)
