---
title: "Fiori Launchpad 빠른 해결: 캐시 삭제, 그룹 숨기기 활성화, 이관 후 타일 미표시"
date: 2026-12-11 19:50:00 +0900
categories: [UI, Fiori]
tags: [fiori, launchpad, cache, transport, troubleshooting]
mermaid: true
lang: ko
---

## 요약

TM 프로젝트마다 거의 빠지지 않고 나오는 Fiori Launchpad(FLP) 문제 세 가지와 가장 빠른 해결법입니다.

| 문제 | 해결 |
| --- | --- |
| 타일, 카탈로그, 앱을 바꿨는데 반영이 안 됨 | `/UI2/INVALIDATE_CLIENT_CACHES`, `/UI2/INVALIDATE_GLOBAL_CACHES` 실행 |
| 사용자가 그룹을 숨길 수 없음 ("Reset"만 보임) | `/UI2/FLP_CUS_CONF`에서 FLP Property `HOMEPAGE_PERSONALIZATION_HIDEGROUPS = true` 설정 |
| QAS로 이관은 성공했는데 타일이 안 보임 | QAS에서 `/$sync` 입력 후 이관 재실행 |

## 배경

Launchpad는 서버(카탈로그, Target Mapping, OData 메타데이터)와 브라우저 양쪽에 캐시를 많이 둡니다. 그래서 변경이 맞게 되어도 처음에는 안 보이는 경우가 많습니다. Launchpad 콘텐츠 이관도 버퍼가 갱신되지 않으면 "성공"했는데 대상 시스템에서 쓸 수 없는 상태가 될 수 있습니다.

```mermaid
flowchart TD
  A[FLP에 변경이 안 보임] --> B{어디서 바꿨나?}
  B -->|같은 시스템에서<br/>타일·카탈로그·앱 변경| C["Client + Global 캐시 삭제"]
  B -->|DEV에서 이관| D["대상 시스템에서 /$sync<br/>후 이관 재실행"]
  B -->|개인화 옵션 없음| E["/UI2/FLP_CUS_CONF<br/>FLP Property 설정"]
  C --> F[브라우저 강력 새로고침]
  D --> F
  E --> F
```

## 해결 1: Launchpad 캐시 삭제

1. **`/UI2/INVALIDATE_CLIENT_CACHES`**를 실행해 전체(또는 특정) 사용자의 브라우저 측 캐시를 무효화합니다.
2. **`/UI2/INVALIDATE_GLOBAL_CACHES`**를 실행해 서버 측 캐시를 무효화합니다(릴리스에 따라 *Execute in update mode* 선택).
3. 브라우저에서 강력 새로고침(Ctrl+F5)하거나 브라우저 캐시를 지웁니다.

OData 서비스 변경(메타데이터)이 원인이라면 Gateway 캐시도 정리하세요. [Cache cleanup in SAP NetWeaver Gateway (SAP Community)](https://community.sap.com/t5/technology-blog-posts-by-members/cache-cleanup-in-sap-netweaver-gateway/ba-p/13362971), [Fiori cache refresh (SAP Technical Guru)](https://www.saptechnicalguru.com/fiori-cache-refresh/)를 참고하세요.

> `/UI2/INVALIDATE_GLOBAL_CACHES`는 시스템의 모든 사용자에게 영향을 줍니다. 운영 시스템에서는 사용이 적은 시간에 실행하세요. 실행 직후 첫 Launchpad 실행은 느려집니다.
{: .prompt-warning }

## 해결 2: "그룹 숨기기" 활성화

**증상:** *Edit Home Page*에서 그룹에 **Reset** 버튼만 있고 **Hide** 버튼이 없습니다. SAP KBA [2774854 – Hide Groups option is not available in Fiori Launchpad](https://me.sap.com/notes/0002774854)(S/4HANA 1809 이상)에 설명된 현상입니다.

**원인:** Hide 옵션이 설정되어 있지 않습니다.

**설정 순서:**

1. 트랜잭션 **`/UI2/FLP_CUS_CONF`**를 실행합니다.
2. *FLP Configuration*을 선택하고 수정 모드로 바꾼 뒤 *New Entries*를 누릅니다.
3. FLP Property ID **`HOMEPAGE_PERSONALIZATION_HIDEGROUPS`**를 추가합니다.
4. Property Value를 **`true`**로 지정하고 저장합니다(Customizing Transport 필요).
5. 캐시를 지우고(해결 1) Launchpad를 다시 엽니다. *Edit Home Page*에서 각 그룹의 **Reset** 옆에 **Hide**가 생깁니다.

클라이언트별 Customizing이 아니라 시스템 전체 기본값으로 두려면 `/UI2/FLP_SYS_CONF`를 쓸 수 있습니다(릴리스별 검증 필요).

## 해결 3: 이관 성공 후 QAS에 타일이 안 보일 때

**증상:** DEV에서 타일(카탈로그, Target Mapping)을 만들어 QAS로 이관했고 Import도 오류 없이 끝났는데, QAS에서 타일이 보이지 않습니다.

**해결:**

1. QAS의 SAP GUI 명령 필드에 **`/$sync`**를 입력합니다. 애플리케이션 서버의 테이블·프로그램 버퍼를 초기화합니다.
2. 같은 Transport를 다시 Import합니다.
3. Launchpad 캐시를 지우고(해결 1) 다시 확인합니다.

## 주의점

- **`/$sync`는 애플리케이션 서버 전체 버퍼를 초기화합니다.** 운영 시스템 업무 시간에는 피하고 Basis와 먼저 상의하세요.
- **개인화와 설정.** 사용자가 홈 화면을 개인화했다면 그룹 순서나 숨긴 그룹은 사용자가 둔 그대로 남을 수 있습니다.
- **Spaces와 Pages.** 최신 Launchpad는 그룹 대신 *Spaces and Pages*를 씁니다. "그룹 숨기기" 설정은 그룹 기반 Classic 홈 화면에만 해당합니다.

## 참고자료

- [Fiori cache refresh (SAP Technical Guru)](https://www.saptechnicalguru.com/fiori-cache-refresh/)
- [Cache cleanup in SAP NetWeaver Gateway (SAP Community)](https://community.sap.com/t5/technology-blog-posts-by-members/cache-cleanup-in-sap-netweaver-gateway/ba-p/13362971)
- [SAP KBA 2774854 – Hide Groups option is not available in Fiori Launchpad](https://me.sap.com/notes/0002774854) (S-user 필요)
- [Fiori Launchpad 타일·그룹 생성 (블로그)](https://mohading.tistory.com/25)
