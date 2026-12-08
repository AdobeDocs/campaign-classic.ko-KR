---
product: campaign
title: 최신 릴리스
description: 최신 Campaign Classic v7 릴리스 정보
feature: Release Notes
role: User
level: Beginner
exl-id: d65869ca-a785-4327-8e8d-791c28e4696c
TQID: 'https://experienceleague.adobe.com/Xq9y8r6xU-hypq1Eeo9ijaiGng7qqkWVqiCXW5fYx2c'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
subfeature_v2:
  - id: e5e477db-ebc7-4368-ab0f-4d8fc2aed405
    internal-label: Release notes
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 8d0251fca564105652db7015893d93c5429e0c43
workflow-type: tm+mt
source-wordcount: '1643'
ht-degree: 100%
---
# 최신 릴리스 {#latest-release}

이 페이지에서는 **최신 Campaign v7 릴리스**&#x200B;의 새로운 기능, 개선 사항 및 버그 해결 사항 목록을 확인할 수 있습니다. 모든 새 빌드는 색상으로 상태가 표시됩니다. [이 페이지](rn-overview.md)에서 Campaign Classic v7 빌드 상태에 대해 자세히 알아보십시오.

## 릴리스 7.4.5 {#release-7-4-5}

### 빌드 9421 {#build-9421}

[!BADGE 일반 가용성]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="일반 공급"}

_2026년 11월 18일_

#### 보안 개선 사항 {#security-7-4-5-9421}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다.

빌드를 로드하고 배포를 완료하려면 Adobe Campaign 서버(nlserver)를 다시 시작해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.

### 빌드 9420 {#build-9420}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 10월 15일_

#### 수정 사항 {#fixes-7-4-5}

* Analytics 외부 계정이 &quot;Gone&quot;(410) 오류로 실패할 수 있는 문제를 해결했습니다. (NEO-99019)
* 해당 메시지가 성공적으로 전송되었음에도 일부 게재가 개인화 보류 중 상태에 멈춰 있는 문제를 해결했습니다. (NEO-94471)
* 내부 잠금 메커니즘이 재시도 루프에 진입하여 서버에서 높은 CPU 사용량을 유발할 수 있는 문제를 해결했습니다. (NEO-94845)
* 데이터 모델 업데이트가 간헐적으로 실패할 수 있는 문제를 해결했습니다. (NEO-84347, NEO-84824)
* 게재를 만들거나 편집할 때 &quot;스팸 확인 실패&quot; 오류가 잘못 표시될 수 있는 문제를 해결했습니다. (NEO-53888)
* 소프트 바운스가 반복적으로 발생한 후 수신자가 예상대로 격리되지 않던 문제를 수정했습니다. (NEO-94422)

## 릴리스 7.4.4 {#release-7-4-4}

### 빌드 9404 {#build-9404}

[!BADGE 일반 가용성]{type=Positive url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="일반 공급"}

_2026년 11월 18일_

#### 보안 개선 사항 {#security-7-4-4-9404}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다.

빌드를 로드하고 배포를 완료하려면 Adobe Campaign 서버(nlserver)를 다시 시작해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.

### 빌드 9403 {#build-9403}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 10월 15일_

#### 보안 개선 사항 {#security-7-4-4-9403}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다. 자세한 내용은 [보안 공지](https://www.adobe.com/trust/security/products/campaign/apsb26-162.html){target="_blank"}에서 확인할 수 있습니다.

빌드를 로드하고 배포를 완료하려면 Adobe Campaign 서버(nlserver)를 다시 시작해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.


### 빌드 9402 {#build-9402}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 9월 11일_

#### 보안 개선 사항 {#security-7-4-4-9402}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다. 자세한 내용은 [보안 공지](https://helpx.adobe.com/kr/security/products/campaign/apsb26-142.html){target="_blank"}에서 확인할 수 있습니다.

빌드를 로드하고 배포를 완료하려면 Adobe Campaign 서버(nlserver)를 다시 시작해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.

### 빌드 9401 {#build-9401}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 8월 25일_

#### 보안 개선 사항 {#security-7-4-4-9401}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다. 자세한 내용은 [보안 공지](https://helpx.adobe.com/kr/security/products/campaign/apsb26-134.html){target="_blank"}에서 확인할 수 있습니다.

빌드를 로드하고 배포를 완료하려면 Adobe Campaign 서버(nlserver)를 다시 시작해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.

#### 외부 URL 허용 목록 업데이트 {#security-enhancement-url-validation-9401}

이 릴리스에는 게재 콘텐츠 및 첨부 파일에 사용되는 외부 URL 허용 목록에 대한 업데이트가 포함되어 있습니다. 현재 참조하는 모든 도메인이 인스턴스의 승인된 허용 목록에 추가되어 있는지 확인하세요.

캠페인 관리자는 컨트롤 패널을 사용하여 현재 게재에 사용되는 외부 URL을 허용 목록에 추가하세요. 향후 모든 새 외부 URL에도 동일한 프로세스를 적용하세요. 영향을 받는 게재에 영향을 주지 않도록 2026년 9월 5일까지 이 활동을 완료하세요. 단계는 [URL 권한 추가](https://experienceleague.adobe.com/ko/docs/control-panel/using/instances-settings/url-permissions){target="_blank"}를 참조하세요.

### 빌드 9400 {#build-9400}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 8월 11일_

이 빌드에는 몇 가지 제품 개선 사항, 보안 수정 사항 및 Adobe Analytics 커넥터용 Adobe Analytics 2.0 API로의 업그레이드가 포함되어 있습니다.

#### 보안 개선 사항 {#security-7-4-4-9400}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다. 자세한 내용은 [보안 공지](https://helpx.adobe.com/kr/security/products/campaign/apsb26-123.html){target="_blank"}에서 확인할 수 있습니다.

빌드를 로드하고 배포를 완료하려면 Adobe Campaign 서버(nlserver)를 다시 시작해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.

#### Adobe Analytics 2.0 업그레이드 {#analytics-2-0-7-4-4}

Adobe Analytics 1.4 API가 서비스 종료를 앞두고 있습니다. Adobe Analytics 커넥터를 사용하는 경우 이 빌드로 업그레이드하고 배포 및 사용 사례에 따라 몇 가지 마이그레이션 단계를 완료해야 합니다. [Adobe Analytics 2.0 API로 마이그레이션하는 방법을 알아보세요](../../technotes/using/analytics-2-migration.md).

## 릴리스 7.4.3 {#release-7-4-3}

### 빌드 9399 {#build-9399}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 8월 3일_

#### 보안 개선 사항 {#security-7-4-3-9399}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다. 자세한 내용은 [보안 공지](https://helpx.adobe.com/kr/security/products/campaign/apsb26-120.html){target="_blank"}에서 확인할 수 있습니다.

빌드를 로드하고 배포를 완료하려면 [Adobe Campaign 서버(nlserver)를 다시 시작](../../production/using/usual-commands.md#restart-services)해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.

### 빌드 9398 {#build-9398}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 7월 29일_

#### 보안 개선 사항 {#security-7-4-3-9398}

Adobe는 심각한 취약점을 해결하는 Adobe Campaign Classic 보안 업데이트를 릴리스했습니다. 온프레미스 및 하이브리드 배포 모드의 고객은 업데이트를 가능한 한 빨리 설치하는 것이 좋습니다. Adobe 호스팅 인스턴스는 이미 수정되었으며 고객 조치가 필요하지 않습니다. 자세한 내용은 [보안 공지](https://helpx.adobe.com/kr/security/products/campaign/apsb26-114.html){target="_blank"}에서 확인할 수 있습니다.

빌드를 로드하고 배포를 완료하려면 [Adobe Campaign 서버(nlserver)를 다시 시작](../../production/using/usual-commands.md#restart-services)해야 합니다. 다시 시작하면 수정 사항이 기본적으로 활성화됩니다.

### 빌드 9397 {#build-9397}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 6월 30일_

#### 보안 개선 사항 {#security-7-4-3-9397}

이 빌드에는 보안 수정 사항이 포함되어 있으며 이전 Campaign Classic v7 빌드를 대체합니다. 이 빌드는 이제 온프레미스 및 하이브리드 배포에 더 이상 사용되지 않습니다. 이러한 배포 모드의 고객은 [빌드 9398](#build-9398) 이상으로 업그레이드하여 가능한 한 빨리 업데이트를 설치하는 것이 좋습니다.

#### 기타 변경 사항 {#changes-7-4-3-9397}

기본적으로 webForm.jsp는 이제 클라이언트가 제공한 `ctx` 매개 변수를 무시합니다. 이는 기본적으로 &quot;true&quot;로 설정된 `disableCtxInWebForm` 매개 변수에 의해 제어됩니다.

현재 webForm 요청에서 `ctx` 매개 변수를 전달하는 경우 이 동작을 일시적으로 다시 활성화하려면 config.xml 파일의 <web> 요소에 다음을<instance>추가하면 됩니다. 이 사용을 단계적으로 중단할 계획입니다.

```
<web>
  ...
  <jsp disableCtxInWebForm="false" />
  ...
</web>
```

### 빌드 9396 {#build-9396}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

_2026년 6월 9일_

이 빌드에는 보안 수정 사항이 포함되어 있습니다.

### 빌드 9394 {#build-9394}

[!BADGE 사용 중단됨]{type=negative url="https://experienceleague.adobe.com/docs/campaign-classic/using/release-notes/rn-overview.html?lang=ko#rn-statuses" tooltip="사용되지 않음"}

>[!CAUTION]
>
> 클라이언트 콘솔 업그레이드는 필수입니다.

_2026년 3월 31일_

#### 보안 개선 사항 {#security-7-4-3}

* 최적의 보안, 안정성, 규정 준수를 유지하기 위해 Debian은 버전 13으로, PostgreSQL은 버전 17로 업그레이드되었습니다. [호환성 매트릭스](compatibility-matrix.md)를 참조하십시오.

#### 해결 사항 {#fixes-7-4-3}

>[!NOTE]
>
> 아래 목록의 해결 사항은 연속되는 7.4.3 빌드에서 점진적으로 롤아웃되었습니다. **[!UICONTROL Help > About...]** [메뉴](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)로 이동하여 최신 9394@28aaec9 빌드가 설치되어 있는지 확인하십시오. 자세한 내용은 Adobe 담당자에게 문의하십시오.

* 바코드 구성 요소에서 제한 없는 높이 매개 변수를 허용하여 보안 취약성이 발생할 수 있는 문제를 해결했습니다. (NEO-89984)
* 워크플로를 통해 만든 목록의 열거형 필드에 임시 이름 속성이 누락되어 인터페이스에 잘못되거나 빈 열거형 레이블이 표시되는 문제를 해결했습니다. (NEO-91158)
* 중복 제거 활동이 있는 워크플로에서 targetData 필드를 사용할 때 개인화 오류로 게재 준비가 실패하는 문제를 해결했습니다. (NEO-87693)
* 유형 변환 요구 사항으로 인해 PostgreSQL 15에서 단일 문자 문자열 필드를 다른 문자열과 연결하지 못하는 문제를 해결했습니다. (NEO-88028)
* 상위 및 하위 게재 ID가 일치하지 않아 [분산 마케팅]의 공동 작업 캠페인에 대한 추적 로그가 데이터베이스에 기록되지 않는 문제를 해습니다. (NEO-86836)
* 메시지가 정상적으로 전송되었는데도 게재 로그에는 취소된 것으로 표시되며, 특히 일괄 처리 예약에 영향을 주던 문제를 해결했습니다. (NEO-78933)
* 데이터베이스 정리 워크플로가 성능에 영향을 줄 수 있는 데이터를 효율적으로 삭제하지 못하던 문제를 해결했습니다. (NEO-76439)

<!-- BUILD 7.0.9394.28aaec9 -->

* 일부 게재에 대해 게재 통계가 완전히 다시 계산되지 않고, 특히 성공 지표에 영향을 미치는 문제를 해결했습니다. (NEO-88106) <!-- moved from original 7.4.3 GA Fixes section -->
* 누락된 업스트림 타기팅 스키마를 참조하는 특정 워크플로를 열 때 클라이언트 콘솔이 충돌할 수 있는 문제를 해결했습니다. (NEO-28727)
* 설치 패키지에서 버전 파일이 누락되어 시작이 실패한 후 클라이언트 콘솔 버전을 식별할 수 없는 문제를 해결했습니다. (NEO-94798)

<!--
other fixes - ommitted from release notes

Internal/non-customer-facing:

* Fixed an internal DevOps build race condition when copying the `teradata_timezones.txt` file during build packaging. (NEO-66532) — internal only; the Jira description states "No impact for customers: either it builds (99.9% of the time) or it does not."
* Fixed an internal CI/CD issue where AWS CodeBuild jobs could fail randomly on EC2 Docker containers when copying files during build. (NEO-90823) — internal CI/CD infrastructure only

Customer-specific hotfixes:

* Fixed an issue where coupon assignment could fail during delivery message preparation due to a SQL syntax error when looking up coupon codes. (NEO-92857) — Verizon only
* Fixed an issue where the error count and status in the `nms:address` table were not consistently updated on the marketing server after recurring soft bounces, causing recipients to not be quarantined as expected even though they were correctly flagged on the mid-sourcing server. (NEO-94422) — Walgreens only
-->

