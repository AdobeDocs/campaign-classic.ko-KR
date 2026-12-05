---
product: campaign
title: 보고 시작
description: Campaign Classic v7의 보고에 대해 알아보고 Campaign v7 및 v8에 공통되는 페이지를 찾아봅니다
feature: Reporting, Monitoring
exl-id: 5c0f1a52-3d4e-4b7a-9a59-6f1b2c8d7e41
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: c309ee4e-82e4-4f7e-b608-ef345678c34e
    internal-label: Dynamic reporting
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: b3a4149f-2b3a-44d1-894e-e3ac4c77fb47
    internal-label: Reporting interface
  - id: cfda811a-e413-43a4-adf0-7370888f5cfc
    internal-label: Customize reports
  - id: afe938ea-bc18-44a4-a3fb-03e1031466cb
    internal-label: Cubes and multidimensional analysis
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
source-git-commit: 64e07f44352a5e0f6463e61cd3352c2193e553f3
workflow-type: tm+mt
source-wordcount: '616'
ht-degree: 6%
---
# 보고 시작 {#reporting-overview}

>[!NOTE]
>
>Campaign v7에서 v8로 전환하는 과정의 일부로 Campaign Classic 설명서 세트가 간소화 및 재구성되었습니다. 이제 일반적인 기능은 Campaign v8 설명서 세트에서만 사용할 수 있습니다. 보고에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target=_blank}를 참조하세요.
>
>[![이미지](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}

Adobe Campaign을 사용하면 기본 제공 보고서, 설명 분석, 사용자 지정 보고서 및 큐브로 데이터베이스 데이터에 대한 통계를 생성할 수 있습니다. 이러한 기능 중 대부분은 Campaign v7 및 v8에서 흔히 사용할 수 있으며 Campaign v8 설명서에 설명되어 있습니다. 이 페이지에는 이러한 세그먼트가 나열됩니다. 또한 Campaign Classic v7에만 해당하는 내용도 제공합니다.

## Campaign v7 및 v8에서 보고 {#v8-documentation}

* [보고서 시작](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"}: 보고 도구 및 기본 제공 보고서.
* [기본 제공 보고서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports){target="_blank"}: 액세스 방법, [글로벌 보고서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/ac-reports/global-reports){target="_blank"} 및 [게재 보고서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"}.
* [보고 모범 사례](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/best-practices){target="_blank"}: 요구 사항을 분석하고 보고서 디자인을 최적화합니다.
* [모집단 분석](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"}: 도우미를 사용하여 설명 분석 보고서를 만들고, 관리하고, 사용 사례를 관리합니다.
* [새 보고서 만들기](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/custom-reports){target="_blank"}: 사용자 지정 보고서를 만드는 주요 단계, [새 보고서 만들기](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/creating-new-reports/creating-a-new-report){target="_blank"}, 데이터, 테이블, 차트, 레이아웃, 조건부 콘텐츠, 고급 기능, 속성, 액세스 및 작업 수집.
* [큐브로 시작](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/cubes/gs-cubes){target="_blank"}: 큐브와 표시기를 만들고 피벗 테이블을 사용하여 데이터를 탐색합니다.

## Campaign v7의 보고 세부 사항 {#v7-specificities}

### 볼륨 {#volumes}

* Marketing Analytics 모듈을 사용할 때 보고 데이터는 1,000만 줄을 초과할 수 없습니다.
* 큐브를 기반으로 한 보고서는 5백만 팩트 라인 미만의 데이터 볼륨에 대한 표준으로만 사용할 수 있습니다.

>[!CAUTION]
>
>**마케팅 분석**&#x200B;은(는) Adobe Campaign 모듈입니다. 큐브와 피벗 테이블을 사용하려면 인스턴스에 설치해야 합니다.

### 이메일 게재 비율 {#delivery-rates}

Campaign v7에서 이메일 게재의 **성공** 비율은 다음과 같이 발전합니다.

* 메시지가 MTA로 릴레이되면 요금이 100%로 시작되고 로그는 **전송됨**&#x200B;입니다.
* 하드 바운스가 보고되면 비율이 감소하고 로그는 **실패**&#x200B;됩니다.
* 임시 바운스가 보고되면 속도가 즉시 변경되지 않고 로그는 **전송됨**&#x200B;입니다.
* 임시 바운스 재시도가 성공하면 속도는 변경되지 않고 로그는 **전송됨**&#x200B;입니다.
* 다시 시도에 실패하면 비율이 감소하고 로그는 **실패**&#x200B;입니다.

Campaign v8에서 전자 메일 피드백을 EFS(전자 메일 피드백 서비스)에서 처리하는 경우 계산이 다릅니다. [데이터 새로 고침 및 전자 메일 게재율](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/ac-reports/built-in-reports#data-freshness){target="_blank"}에서 자세히 알아보세요.

### 데이터 새로 고침 {#data-freshness}

Campaign v7에서는 게재가 마케팅 인스턴스에서 실행되어 MTA 피드백을 더 빨리 반환할 수 있습니다. Campaign v8에서 게재 로그는 매시간 중간 소싱 인스턴스에서 마케팅 인스턴스로 복사되며 카운터는 10분마다 업데이트됩니다.
