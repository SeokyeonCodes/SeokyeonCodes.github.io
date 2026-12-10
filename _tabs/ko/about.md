---
# the default layout is 'page'
icon: fas fa-info-circle
order: 4
mermaid: true
lang: ko
---

## 안녕하세요, 홍석연입니다 👋

**SAP TM 컨설턴트 & ABAP 개발자** · TM & Logistics Consultant

S/4HANA 기반 SAP Transportation Management(TM)를 구축하고 확장합니다. Fit-to-Standard 워크숍부터 BOPF/FPM 개선, 시스템 연계까지 다룹니다. 이 블로그 **SAP TM Archive**는 프로젝트에서 배운 것을 TM 실무자들이 따라 할 수 있도록 Step-by-Step으로 정리하는 곳입니다.

> **요약**
> - SAP TM 7년 이상 (SAP SD 포함), 기능 설계와 개발 양쪽 경험
> - Fit-to-Standard / Fit-Gap, LE-TM·EWM-TM 연계, 운임·정산, 출력물과 인터페이스
> - TM 개발 도구 실무 경험: BOPF, FPM, POWL, CDS, AMDP, Adobe Forms
> - TM 개발 입문자 교육과 팀 개발 가이드 수립을 즐깁니다

---

## 🧭 하는 일

| 영역 | 내용 |
| --- | --- |
| **기능 설계** | Fit-to-Standard PI, SAP Best Practice 시연, Fit/Gap 분석, TO-BE 프로세스 설계 |
| **연계** | Decentralized ERP-TM, LE-TM(오더·실행 결과), SOAMANAGER 기반 EWM-TM TU 연계, 통관 인터페이스, RFC/OData |
| **TM 오브젝트** | Forwarding Order, Freight Order/Booking, Charge Management, Freight Settlement, Transportation Cockpit |
| **개발** | BOPF Enhancement, 커스텀 FPM UIBB, POWL, CDS/AMDP, ALV 리포트, Adobe Forms(HBL, HAWB, 적하목록) |
| **데이터 이관** | SAP TM → Non-SAP 이관: 데이터 분석, AWS S3 일괄 추출(SigV4), 대상 스키마·SQL 매핑 설계 |
| **교육·지원** | 현업 대상 워크숍, TM 개발자 온보딩과 멘토링 |

## 🛠️ 기술 스택

`SAP TM` `SAP S/4HANA` `SAP SD` `ABAP (new syntax)` `BOPF` `FPM` `POWL` `CDS` `AMDP` `OData` `RFC/BAPI` `ALV` `Adobe Forms` `SOAMANAGER`

## 📌 주요 프로젝트

### KPMG · TM & Logistics Consultant (2025.05 – 현재)

- **LG전자 물류 SingleX 플랫폼 구축 및 해외 Roll-In** (2026.06 – 현재) · *SAP TM 컨설턴트, 수출 통관 설계*
  수출 모듈의 통관 영역 설계(외부 통관 시스템과의 통관 요청·취소·통관 결과 수신 I/F), SOAMANAGER 기반 ERP–Standalone TM Decentralized Integration 설정, ERP 판매오더 → TM Freight Unit 생성 인터페이스 구현.
- **현대글로비스 SAP TM → Non-SAP 데이터 이관** (2025.11 – 2026.06) · *SAP TM 컨설턴트, 데이터 이관*
  As-Is TM 프로세스·데이터를 분석해 To-Be 설계자에게 공유, SigV4 인증으로 TM 테이블 데이터를 AWS S3에 일괄 이관, 대상 테이블 구조와 SQL 매핑 쿼리 설계.
- **KT Next ERP PI – TM** (2025.10 – 2025.11) · *TM PI 컨설턴트*
  Fit-to-Standard 방법론의 PI 단계에서 TM 영역 담당: SAP Best Practice TM 시나리오 시연, 표준 프로세스 대비 Fit/Gap 도출.
- **BSG TM Business Support** (2025.02 – 2025.10)
  Fit/Gap·TO-BE 설계, LE-TM 및 EWM-TM(TU 기반) 연계와 개선, Transportation Cockpit 설정, 도착·출발 이벤트 추적 공통 기능, BOPF 개선 가이드와 개발자 멘토링.
- **LG에너지솔루션 물류 플랫폼** (2024.06 – 2025.02)
  수출 모듈 기반 통관 프로세스 자동화: 수출신고·승인 로직, 선적 서류 자동 생성.

### Mobyus & Valuechain · SAP ABAPer (TM/SD) (2020.01 – 2024.02)

- **현대글로비스 Transformation (SAP TM)** (2023.06 – 2024.01)
  청구 확정 자동화, 실비 반영 지급 로직, 커스텀 FPM UIBB, 엑셀 기반 FWO/FO/FB 운임 업로드, 운송보험·통관 상태 RFC, 항공 서류(HAWB, Cargo Manifest).
- **롯데렌탈 차세대 (SAP SD)** (2022.11 – 2023.06)
  외부 WMS 입출고 요청 RFC, 납품오더 생성·삭제, 장비 상태 변경 RFC, 전자결재 양식.
- **현대글로비스 Transformation (SAP TM)** (2022.06 – 2022.11)
  CDS Table Function·AMDP 기반 KPI 앱 타일, OData 화물 추적 API, FPM 기반 MQC(Minimum Quantity Commitment) 프로세스, MAWB/HAWB 리포트.
- **현대글로비스 운영 (SAP TM)** (2021.07 – 2021.12)
  성능 튜닝, 현업 이슈 해결, 기존 프로그램 기능 추가.
- **현대글로비스 포워딩 통합 (SAP TM)** (2020.01 – 2021.06)
  인터페이스, 대량 데이터 처리 프로그램, BAPI 기반 BP 관리, Adobe Forms(HBL, HAWB, 선적요청서, 매출·매입 인보이스, 적하목록), 신규 개발자 대상 BOPF/POWL/FPM 교육.

### 교육 · 시작점 (2019)

- **SAP 혁신성장 청년인재 집중양성사업 2기** (2019.06 – 2019.11)
  국비지원 SAP 집중 교육 과정. SAP MM, SAP SD, 클라우드 ABAP, SAP Fiori, SAPUI5 이수.

```mermaid
gantt
    title 프로젝트 타임라인
    dateFormat YYYY-MM
    axisFormat %Y
    section 교육
    SAP 청년인재 양성사업 2기          :2019-06, 2019-11
    section Mobyus & Valuechain
    글로비스 포워딩 통합 (TM)           :2020-01, 2021-06
    글로비스 운영 (TM)                  :2021-07, 2021-12
    글로비스 Transformation (TM)        :2022-06, 2022-11
    롯데렌탈 차세대 (SD)                :2022-11, 2023-06
    글로비스 Transformation (TM)        :2023-06, 2024-01
    section KPMG
    LGES 물류 플랫폼                    :2024-06, 2025-02
    BSG TM Business Support             :2025-02, 2025-10
    KT Next ERP PI (TM)                 :2025-10, 2025-11
    글로비스 TM 데이터 이관             :2025-11, 2026-06
    LG전자 SingleX & 해외 Roll-In       :2026-06, 2026-12
```

## ✍️ 이 블로그에서 다루는 것

- **SAP TM How-to**: Order Management, Freight Order, Planning, Charge Management, Freight Settlement, 연계
- **개발**: ABAP, BOPF, RAP, BAdI·Enhancement, 바로 응용할 수 있는 코드 예시
- **Clean Core**: 확장 방식(Level A–D / Tier 1–3) 비교와 전환 전략
- **커리어**: SAP 컨설턴트로 일하며 배운 것

원칙: 고객사 고유 정보는 다루지 않으며(모든 예시는 일반화), 릴리스·로드맵 내용에는 작성 시점과 출처를 함께 적습니다.

## 📫 연락처

- LinkedIn: [seokyeon-hong](https://www.linkedin.com/in/seokyeon-hong-311845228/)
- GitHub: [@SeokyeonCodes](https://github.com/SeokyeonCodes)
