---
title: "ABAP으로 TM 드라이버(BP Role TM0001) 생성하기"
date: 2026-12-10 21:20:00 +0900
categories: [Master Data, Development]
tags: [business-partner, driver, bapi, abap, master-data, clean-core]
mermaid: true
lang: ko
---

## 요약

드라이버를 대량으로 만들어야 할 때(데이터 마이그레이션, HR 인터페이스 등)는 세 번의 호출이 필요합니다.

| 단계 | Function Module | 역할 |
| --- | --- | --- |
| 1 | `BAPI_BUPA_CREATE_FROM_DATA` | Business Partner 생성 (카테고리: 개인) |
| 2 | `BAPI_BUPA_ROLE_ADD_2` | BP Role `TM0001`(Driver) 추가 |
| 3 | `/SCMB/PRR_UPD` | **Driver 탭** 데이터(Home Location, 유효기간 등) 저장 |

1, 2단계는 표준 BP BAPI입니다. BP BAPI로는 Driver 탭을 채울 수 없어서 3단계가 필요합니다. [SAP Community](https://community.sap.com/t5/supply-chain-management-q-a/bapi-for-business-partner-driver-role-related-attributes/qaq-p/12074813)에서도 `/SCMB/PRR_UPD`로 해결했다는 사례가 있습니다.

## 배경: TM에서 드라이버란

S/4HANA TM의 드라이버는 카테고리가 *개인(Person)*이고 BP Role **TM0001(Driver)**를 가진 **Business Partner**입니다. 이 Role이 Home Location, Qualification, Shift Sequence, 유효기간, 부재 기간 같은 드라이버 전용 데이터를 추가합니다([SAP Learning](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/using-business-partner-for-transportation-management_f49ecf0b-ff7b-474c-ba5b-8cc8ad969ce8)). 이렇게 만든 드라이버를 Freight Order에 배정하거나 리소스 계획에 사용합니다.

수동으로는 트랜잭션 `BP`에서 개인 BP를 만들고, Role TM0001을 추가한 뒤 Driver 탭을 채웁니다. 아래 프로그램이 같은 일을 합니다.

```mermaid
flowchart TD
  A[입력: 드라이버 정보<br/>이름, 전화, 주소, Home Location] --> B[BAPI_BUPA_CREATE_FROM_DATA<br/>카테고리 1 = 개인]
  B -->|BP 번호| C[BAPI_BUPA_ROLE_ADD_2<br/>Role TM0001]
  C --> D{RETURN에 오류?}
  D -->|있음| R[BAPI_TRANSACTION_ROLLBACK<br/>오류 로그]
  D -->|없음| E[BAPI_TRANSACTION_COMMIT]
  E --> F["/SCMB/PRR_UPD<br/>Driver 탭 데이터"]
  F --> G[COMMIT WORK]
```

## 사전 준비

- 드라이버용 **BP Grouping**과 번호 범위 (SPRO: *Cross-Application Components → SAP Business Partner → Business Partner → Basic Settings → Number Ranges and Groupings*). 예제에서는 `Z001`을 예시 값으로 씁니다.
- 시스템에 BP Role `TM0001` 존재 (S/4HANA TM 표준).
- Home Location을 넣는다면 해당 Location이 미리 있어야 합니다.

## Step-by-Step

### 1. Business Partner 생성

```abap
DATA: lv_bpartner_ext   TYPE bapibus1006_head-bpartner,
      lv_bpartner       TYPE bapibus1006_head-bpartner,
      ls_central        TYPE bapibus1006_central,
      ls_central_person TYPE bapibus1006_central_person,
      ls_address        TYPE bapibus1006_address,
      lt_telefondata    TYPE STANDARD TABLE OF bapiadtel,
      lt_return         TYPE STANDARD TABLE OF bapiret2.

ls_central-searchterm1        = 'DRIVER'.
ls_central_person-firstname   = 'Jane'.
ls_central_person-lastname    = 'Doe'.
ls_central_person-correspondlanguage = sy-langu.

ls_address-country = 'KR'.
ls_address-city    = 'Seoul'.

APPEND VALUE #( telephone = '0101234567' r_3_user = '3' ) TO lt_telefondata.

CALL FUNCTION 'BAPI_BUPA_CREATE_FROM_DATA'
  EXPORTING
    businesspartnerextern = lv_bpartner_ext   " 내부 채번이면 비워 둠
    partnercategory       = '1'               " 1 = 개인
    partnergroup          = 'Z001'            " 드라이버용 Grouping
    centraldata           = ls_central
    centraldataperson     = ls_central_person
    addressdata           = ls_address
  IMPORTING
    businesspartner       = lv_bpartner
  TABLES
    telefondata           = lt_telefondata
    return                = lt_return.
```

`businesspartnerextern`은 Grouping이 외부 번호 범위를 쓸 때만 필요합니다(예: 레거시 시스템의 드라이버 ID를 그대로 옮길 때).

### 2. Driver Role 추가

```abap
IF NOT line_exists( lt_return[ type = 'E' ] ) AND
   NOT line_exists( lt_return[ type = 'A' ] ).

  CALL FUNCTION 'BAPI_BUPA_ROLE_ADD_2'
    EXPORTING
      businesspartner             = lv_bpartner
      businesspartnerrolecategory = 'TM0001'
      businesspartnerrole         = 'TM0001'
    TABLES
      return                      = lt_return.
ENDIF.
```

### 3. Commit 또는 Rollback

```abap
IF line_exists( lt_return[ type = 'E' ] ) OR
   line_exists( lt_return[ type = 'A' ] ).
  CALL FUNCTION 'BAPI_TRANSACTION_ROLLBACK'.
  " lt_return을 Application Log에 기록
  RETURN.
ENDIF.

CALL FUNCTION 'BAPI_TRANSACTION_COMMIT'
  EXPORTING
    wait = abap_true.
```

### 4. `/SCMB/PRR_UPD`로 Driver 탭 채우기

```abap
CALL FUNCTION '/SCMB/PRR_UPD'
  EXPORTING
    iv_no_change_log          = abap_false
    iv_force_write_change_log = abap_false
    iv_tcode                  = sy-tcode
    it_prr                    = lt_prr       " 드라이버 헤더 데이터
    it_prrloc                 = lt_prrloc    " Home Location
    it_prrprocs               = lt_prrprocs. " 기타 드라이버 속성
COMMIT WORK.
```

`IT_PRR`, `IT_PRRLOC`, `IT_PRRPROCS`의 테이블 타입은 `SE37`에서 확인하고 새 BP 번호로 채우세요. SAP 공식 문서가 없는 인터페이스입니다.

> `/SCMB/PRR_UPD`가 별도 `COMMIT WORK`를 필요로 하는지(위 예시처럼), BP 커밋 이후에 호출해야 하는지는 SAP 문서가 아니라 프로젝트 경험에 근거한 내용입니다(검증 필요). 드라이버 한 건으로 먼저 테스트하고 트랜잭션 `BP` → Role TM0001 → Driver 탭에서 결과를 확인하세요.
{: .prompt-warning }

## 주의점

- **호출마다 RETURN 확인.** BAPI는 예외를 던지지 않습니다. 오류를 놓치면 Driver Role 없는 BP가 남습니다.
- **다시 읽기 전에 커밋.** `wait = abap_true`로 커밋해야 다음 단계에서 새 BP를 읽을 수 있습니다.
- **개인정보.** 드라이버 데이터는 개인정보입니다. 테스트 데이터는 가상으로 만들고, 마이그레이션은 개인정보 규정(BP Blocking/Deletion 설정 등)을 지키세요.
- **번호 범위.** 드라이버 번호를 내부 채번으로 할지 외부 채번으로 할지 먼저 정하세요. 나중에 바꾸기 어렵습니다.

## Clean Core 관점

| 호출 | Clean Core 레벨 | 비고 |
| --- | --- | --- |
| `BAPI_BUPA_CREATE_FROM_DATA`, `BAPI_BUPA_ROLE_ADD_2` | Level B (Classic API, 추정) | Classic BAPI. 릴리스별 Cloudification Repository에서 상태 확인 필요(검증 필요). |
| `/SCMB/PRR_UPD` | Level C | Released API가 아닌 SAP 내부 FM. 교체하기 쉽게 Wrapper 클래스 하나로 감싸 두세요. |
| Released BP API (OData `API_BUSINESS_PARTNER` 또는 Released BP RAP 인터페이스) | Level A | BP·Role 생성에는 이쪽이 우선. TM Driver 탭까지 지원하는지는 릴리스별 확인 필요(검증 필요). |

레벨 구분은 SAP의 A~D Clean Core 모델([SAP News, 2025](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/))을 따랐습니다.

## 참고자료

- [Using Business Partner for Transportation Management (SAP Learning)](https://learning.sap.com/courses/business-processes-in-sap-s-4hana-transportation-management/using-business-partner-for-transportation-management_f49ecf0b-ff7b-474c-ba5b-8cc8ad969ce8)
- [BAPI for business partner driver role related attributes (SAP Community Q&A)](https://community.sap.com/t5/supply-chain-management-q-a/bapi-for-business-partner-driver-role-related-attributes/qaq-p/12074813)
- [Is there any BAPI to create driver BP in SAP TM? (SAP Community Q&A)](https://community.sap.com/t5/supply-chain-management-q-a/is-there-any-bapi-to-create-driver-bp-in-saptm/qaq-p/518962)
- [Extend SAP S/4HANA Cloud the right way (SAP News)](https://news.sap.com/2025/08/extend-sap-s4hana-cloud-right-way-clean-clear/)
