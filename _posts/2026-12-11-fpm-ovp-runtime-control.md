---
title: "FPM OVP at Runtime: Change the Title, Hide UIBBs, and Preselect a Toolbar Button Choice"
date: 2026-12-11 19:30:00 +0900
categories: [UI, FPM]
tags: [fpm, ovp, uibb, toolbar, abap]
mermaid: true
lang: en
---

## Summary

Three small recipes for changing an FPM **Overview Page (OVP)** while it runs:

| Goal | Where | Key API |
| --- | --- | --- |
| Change the page title | Anywhere in the app (feeder, controller) | `IF_FPM_CNR_OVP→CHANGE_CONTENT_AREA_RESTRICTED` |
| Show/hide UIBBs dynamically | Application controller, `IF_FPM_OVP_CONF_EXIT~OVERRIDE_EVENT_OVP` | `IO_OVP→GET_UIBBS` / `CHANGE_UIBB` |
| Preselect an item of a toolbar button choice | Application controller (OVP exit) | `GET_TOOLBAR_BUTTON_CHOICE` / `CHANGE_TOOLBAR_BUTTON_CHOICE` |

## Background

An OVP is built from configuration: content areas, sections and UIBBs (the building blocks such as forms and lists), plus a global toolbar. Most changes should be done in configuration. When the change depends on data or user input, FPM offers runtime APIs, and the cleanest place to call them is an **application controller** that implements `IF_FPM_OVP_CONF_EXIT`.

```mermaid
flowchart TD
  E[FPM event loop] --> X[App controller<br/>IF_FPM_OVP_CONF_EXIT~OVERRIDE_EVENT_OVP]
  X --> U["io_ovp→get_uibbs / change_uibb<br/>hide or show UIBBs"]
  X --> B["io_ovp→get/change_toolbar_button_choice<br/>preselect item"]
  F[Feeder or controller] --> T[CNR_OVP service<br/>change_content_area_restricted<br/>title]
```

## Recipe 1: change the title at runtime

```abap
DATA lo_cnr_ovp TYPE REF TO if_fpm_cnr_ovp.

lo_cnr_ovp ?= cl_fpm_factory=>get_instance( )->get_service(
                if_fpm_constants=>gc_service_key-cnr_ovp ).
TRY.
    lo_cnr_ovp->change_content_area_restricted(
      iv_content_area_id = 'PAGE_1'                     " content area ID from the configuration
      iv_title           = 'Create Collective Invoice' ).
  CATCH cx_fpm_floorplan.
    " content area not found
ENDTRY.
```

Source idea: [SAP Q&A – changing the title of FPM OVP at runtime](https://answers.sap.com/questions/9296514/changing-title-fpm-ovp-at-runtime.html).

## Recipe 2: hide UIBBs dynamically

### Step 1. Create the application controller

1. Create a class that implements `IF_FPM_APP_CONTROLLER` and `IF_FPM_OVP_CONF_EXIT`.
2. Register it as the application controller in the OVP's component configuration (*Global settings → Application-Specific Parameters*).

### Step 2. Implement `IF_FPM_OVP_CONF_EXIT~OVERRIDE_EVENT_OVP`

Keep two UIBBs visible and hide the rest of the content area:

```abap
METHOD if_fpm_ovp_conf_exit~override_event_ovp.

  TRY.
      io_ovp->get_uibbs( IMPORTING et_uibb = DATA(lt_uibb) ).
    CATCH cx_fpm_floorplan.
      RETURN.
  ENDTRY.

  LOOP AT lt_uibb ASSIGNING FIELD-SYMBOL(<ls_uibb>).
    <ls_uibb>-hidden = COND #( WHEN <ls_uibb>-config_id = 'ZMY_FORM_UIBB'
                                 OR <ls_uibb>-config_id = 'ZMY_LIST_UIBB'
                               THEN ''
                               ELSE 'T' ).            " 'T' = hidden
    TRY.
        io_ovp->change_uibb( is_uibb = <ls_uibb> ).
      CATCH cx_fpm_floorplan.
    ENDTRY.
  ENDLOOP.

ENDMETHOD.
```

Use `GET_UIBBS` with `IV_CONTENT_AREA` / `IV_SECTION` if you only want to touch one area. The original version used a macro (`DEFINE`) for this loop; a normal method or the `COND` above is easier to debug.

## Recipe 3: preselect an item of a toolbar button choice

A **button choice** is a toolbar button with a dropdown of actions. First create it in the component configuration (global toolbar), then set the default item at runtime:

```abap
TRY.
    lo_fpm_ovp->get_toolbar_element(
      EXPORTING iv_toolbar_element_id = 'DOC_TYPE'
      IMPORTING es_toolbar_element    = DATA(ls_element) ).

    lo_fpm_ovp->if_fpm_ovp~get_toolbar_button_choice(
      EXPORTING iv_toolbar_element_id         = ls_element-element_id
      IMPORTING es_toolbar_button_choice      = DATA(ls_choice)
                et_toolbar_button_choice_item = DATA(lt_items) ).

    IF ls_choice-selected_action_item IS INITIAL.
      READ TABLE lt_items INTO DATA(ls_item) WITH KEY text = 'DC'.
      IF sy-subrc = 0.
        ls_choice-selected_action_item = ls_item-action_id.
      ENDIF.

      lo_fpm_ovp->if_fpm_ovp~change_toolbar_button_choice(
        is_toolbar_button_choice      = ls_choice
        it_toolbar_button_choice_item = lt_items ).
    ENDIF.

  CATCH cx_fpm_floorplan INTO DATA(lx_fpm).
    DATA(lv_msg) = lx_fpm->get_text( ).
ENDTRY.
```

## Pitfalls

- **Raising the item's event right away fails.** Creating the item's event with `io_ovp->get_event( )->create_by_id( ... )` and `set_event( )` in the same roundtrip ended in *"No valid target content area found"*. The cause was not found (verification needed). Preselecting the item, as above, works.
- **Hidden flag values.** `HIDDEN = 'T'` hides the UIBB; check the domain values of the `HIDDEN` field in your release for other options (verification needed).
- **IDs come from configuration.** Content area IDs (`PAGE_1`), UIBB `CONFIG_ID`s and toolbar element IDs must match the component configuration exactly.

## Clean Core view

| Approach | Clean Core level | Note |
| --- | --- | --- |
| Application controller + FPM runtime APIs in a custom FPM app | Level B (estimate) | Classic FPM framework, documented interfaces. |
| Same logic inside an SAP standard FPM app (via enhancement) | Level C/D | Depends on how you hook in; implicit enhancements are Level D. |

Levels follow SAP's A–D clean core model ([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)).

## References

- [Changing title of FPM OVP at runtime (SAP Q&A)](https://answers.sap.com/questions/9296514/changing-title-fpm-ovp-at-runtime.html)
- [Guideline – BOPF & FBI (SAP Help)](https://help.sap.com/docs/SAP_BS_Foundation/69204b1f7ed84d40989e2368811f052d/d5f4a367c06d4065b53d5366d6e66c93.html)
