---
title: "Welcome to SAP TM Archive"
date: 2026-12-09 15:00:00 +0900
categories: [Blog]
tags: [intro]
mermaid: true
pin: true
lang: en
---

This is where I collect the configuration, development and extension know-how I have built up on SAP TM projects. Posts are written in English and Korean (switch with the EN | 한국어 toggle in the sidebar), and some are polished for SAP Community as well.

## What I'll cover

| Area | Topics |
| --- | --- |
| SAP TM functions | Order Management, Freight Order, Planning, Charge Management, Freight Settlement |
| Development | ABAP, BOPF, RAP, BAdIs and enhancements |
| Clean Core | Comparing extension tiers 1/2/3, migration strategies |
| Career | Lessons from working as an SAP consultant |

## A preview of the format

Posts lean on diagrams and ABAP code.

```mermaid
flowchart LR
  FU[Freight Unit] --> P{Planning}
  P --> FO[Freight Order]
  FO --> CC[Charge Calculation]
  CC --> FSD[Freight Settlement Document]
```

```abap
" Read Freight Order ROOT with the BOPF service manager
DATA(lo_srv_mgr) = /bobf/cl_tra_serv_mgr_factory=>get_service_manager(
                     /scmtms/if_tor_c=>sc_bo_key ).

DATA lt_root TYPE /scmtms/t_tor_root_k.

lo_srv_mgr->retrieve(
  EXPORTING
    iv_node_key = /scmtms/if_tor_c=>sc_node-root
    it_key      = lt_tor_key
  IMPORTING
    et_data     = lt_root ).
```

> No client-specific information is covered here. All examples are generalized.
{: .prompt-info }
