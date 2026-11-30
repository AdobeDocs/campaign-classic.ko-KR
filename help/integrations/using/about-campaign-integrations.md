---
product: campaign
title: Campaign 통합 정보
description: 다른 Adobe 솔루션을 사용하여 다양한 기능을 Campaign과 결합할 수 있습니다
feature: Overview
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: ceb584da-bc97-4b71-9499-59df5e6d10c3
TQID: 'https://experienceleague.adobe.com/PUFoWjnwax8oHM3dH-FJDH7b26p4qNBMaJfm2qWGNz0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: cbcf4d90-26be-46e2-b16a-aebc529dc41e
    internal-label: Analytics integration
  - id: df0d6518-6f49-46e2-b46e-3bcc513f553f
    internal-label: Experience Manager integration
  - id: eb007b6d-6e57-46ab-9485-3f24d6102304
    internal-label: Experience Platform integration
  - id: b1fd1501-3105-4d6b-b4d4-9af53126df75
    internal-label: Target integration
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 503b0c03759c7ca69626252699555a1c7724c324
workflow-type: tm+mt
source-wordcount: '921'
ht-degree: 4%
---
# Adobe Campaign 통합 시작 {#about-campaign-integrations}

[!DNL Adobe CX Enterprise]은(는) 강력한 솔루션과 앱의 공통 세트를 사용하여 공통 데이터 플랫폼에 구축된 포괄적인 최고급 통합 솔루션 세트입니다.

[이 페이지](https://experienceleague.adobe.com/ko/docs/core-services/interface/administration/integrations){_blank}에서 Adobe Campaign과 [!DNL CX Enterprise] 솔루션 간에 사용할 수 있는 기능 통합에 대해 자세히 알아보세요.

Adobe Campaign과 통합할 수 있는 Adobe 솔루션 및 앱 서비스와 관련 문서의 전체 목록은 [이 섹션](#experience-cloud-integrations)에서 확인할 수 있습니다.

>[!NOTE]
>
>Campaign v7에서 v8로 전환하는 과정의 일부로 Campaign Classic 설명서 세트가 간소화 및 재구성되었습니다. 이제 일반적인 기능은 Campaign v8 설명서 세트에서만 사용할 수 있습니다. 솔루션과 Campaign 연결에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/integration){target=_blank}를 참조하세요.
>
>[![이미지](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/integration){target="_blank"}

>[!CAUTION]
>
>이러한 통합을 사용하려면 Adobe IMS(Identity Management System)를 구현하고 Adobe ID을 통해 로그인해야 합니다. [이 페이지에서 자세히 알아보십시오](../../integrations/using/about-adobe-id.md).
>

## 솔루션 연결 {#working-with-experience-cloud-solutions}

여러 솔루션을 [!DNL CX Enterprise]에 연결할 수 있습니다. **조직**&#x200B;은(는) 관리자가 그룹과 사용자를 구성하고 [!DNL CX Enterprise]에서 SSO(Single Sign-On)를 제어할 수 있도록 하는 고객 엔터티입니다. 조직은 모든 [!DNL CX Enterprise] 제품 및 솔루션을 포괄하는 로그인 회사와 같은 역할을 합니다. 대부분의 경우 조직은 회사의 이름입니다. 하지만 회사는 여러 조직을 가질 수 있습니다.

[!DNL CX Enterprise] 계정에 대한 조직 관리 및 연결은 [Adobe Experience Cloud 도움말 포털](https://experienceleague.adobe.com/ko/docs/core-services/interface/administration/organizations){_blank}에 자세히 설명되어 있습니다.

## ID 및 쿠키 관리 {#id-and-cookies}

Adobe Campaign을 설치하거나 기존 설치를 [!DNL CX Enterprise]과(와) 통합할 때 [Adobe Experience Cloud ID 서비스](https://experienceleague.adobe.com/ko/docs/id-service/using/home){_blank}가 활성화됩니다. 이 서비스는 추적 기능으로 Adobe Campaign이 가장 먼저 사용하는 영구 쿠키를 대체합니다.

Adobe Experience Cloud ID 서비스(ID 서비스)는 [!DNL CX Enterprise]의 모든 솔루션에서 방문자를 식별하는 범용 영구 ID를 제공합니다.

추적 로그를 생성하는 수신자에게 고유 방문자 ID가 할당됩니다. 이 ID는 **[!UICONTROL nms:trackingLogRcp]** 테이블의 **[!UICONTROL Requester UUID (@sourceID)]** 필드에 저장됩니다. **방문자 ID 서비스가 구현되기 전에 있었던 수신자의 추적 데이터를 더 이상 사용할 수 없습니다**.

그러면 ID는 동일한 CNAME을 가진 다른 [!DNL CX Enterprise] 솔루션에서 인식됩니다. [자세히 알아보기](https://experienceleague.adobe.com/ko/docs/id-service/using/reference/analytics-reference/cname){_blank}.

## [!DNL CX Enterprise] 통합 {#experience-cloud-integrations}

다음 표는 사용 가능한 [!DNL CX Enterprise] 통합 문서에 대한 액세스를 제공합니다.

### v7 및 v8에 공통되는 통합 {#v8-documentation}

이러한 통합은 Campaign v7 및 v8에서 일반적으로 사용됩니다. 이러한 문서는 Campaign v8 설명서에만 설명되어 있습니다. 온-프레미스 및 하이브리드 배포에만 적용되는 정보는 표에 연결된 페이지에서 사용할 수 있습니다.

<table> 
 <thead> 
  <tr> 
   <th> 솔루션 및 앱<br /> </th> 
   <th> 사용 사례<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe Experience Manager</strong><br /> </td> 
   <td> <strong>Adobe Experience Manager</strong>에서 직접 Adobe Campaign 데이터베이스에 매핑된 전자 메일 콘텐츠 또는 양식을 만들려면 이 통합을 구성하십시오.<br /> <p>Adobe Campaign - Adobe Experience Manager 통합에 대해 <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/ac-aem" target="_blank">자세히 알아보기</a>. <a href="other-v7-specificities.md#aem">온-프레미스 및 하이브리드 세부 정보</a>도 참조하세요.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Target</strong><br /> </td> 
   <td> Adobe Campaign에서 만들고 보낸 전자 메일을 열 때 <strong>Adobe Target</strong>에서 동적으로 계산된 이미지를 삽입하도록 이 통합을 구성하십시오.<br /> <p>Adobe Campaign - Adobe Target 통합에 대해 <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/ac-at" target="_blank">자세히 알아보기</a>. <a href="other-v7-specificities.md#target">온-프레미스 및 하이브리드 세부 정보</a>도 참조하세요.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Audience Manager</strong><br /> </td> 
   <td> 사용하는 CX Enterprise 솔루션과 앱 간에 대상자를 공유하도록 이 통합을 구성하십시오.<br /> <p>Adobe Campaign - Adobe Audience Manager 통합에 대해 <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences" target="_blank">자세히 알아보기</a>. <a href="other-v7-specificities.md#audience-sharing">온-프레미스 및 하이브리드 세부 정보</a>도 참조하세요.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Assets</strong><br /> </td> 
   <td> CX Enterprise 라이브러리의 자산을 Adobe Campaign에서 만든 전자 메일 및 랜딩 페이지에 삽입하도록 이 통합을 구성합니다.<br /> <p>Adobe Campaign - Assets 통합에 대해 <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">자세히 알아보기</a>. <a href="other-v7-specificities.md#assets">온-프레미스 및 하이브리드 세부 정보</a>도 참조하세요.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>AEM Assets</strong><br /> </td> 
   <td> <strong>AEM Assets</strong> 라이브러리의 자산을 Adobe Campaign에서 만든 전자 메일 및 랜딩 페이지에 삽입하도록 이 통합을 구성하십시오.<br /> <p>Adobe Campaign - AEM Assets 통합에 대해 <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets" target="_blank">자세히 알아보기</a>. <a href="other-v7-specificities.md#assets">온-프레미스 및 하이브리드 세부 정보</a>도 참조하세요.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Experience Cloud 트리거</strong><br /> </td> 
   <td> <strong>Adobe Experience Cloud 트리거</strong>와(과) Adobe Campaign 간의 통합을 구성하여 Adobe Analytics이 웹 사이트에서 추적한 특정 행동에 반응하여 고객에게 개인화된 이메일을 보냅니다.<br /> <p>Adobe Campaign - Experience Cloud 트리거 통합에 대해 <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/ac-triggers" target="_blank">자세히 알아보기</a>. <a href="other-v7-specificities.md#triggers">온-프레미스 및 하이브리드 세부 정보</a>도 참조하세요.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>

### V7 통합 {#v7-documentation}

<table> 
 <thead> 
  <tr> 
   <th> 솔루션 및 앱<br /> </th> 
   <th> 사용 사례<br /> </th> 
  </tr> 
 </thead> 
 <tbody> 
  <tr> 
   <td> <strong>Adobe 실시간 고객 데이터 플랫폼(RTCDP)</strong><br /> </td> 
   <td> Adobe Campaign과 Adobe Real-time Customer Data Platform(RTCDP) 간의 통합을 구성하여 세그먼트 데이터를 공유하고 대상을 Adobe Campaign으로 가져옵니다.<br /> <p>Campaign - Adobe 실시간 고객 데이터 플랫폼 통합에 대해 <a href="../../integrations/using/get-started-sources-destinations.md">자세히 알아보기</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe IMS(Identity Management System) - Adobe ID</strong><br /> </td> 
   <td> 다른 CX Enterprise 솔루션과 동일한 Adobe ID을 사용하여 Adobe Campaign에 연결하도록 Adobe IMS를 구성합니다.<br /> CX Enterprise 통합에 연결된 특정 기능을 사용하려면 Adobe ID을 사용하여 로그인해야 합니다.<br /> <p>Adobe Campaign을 사용한 Adobe ID 구현에 대해 <a href="../../integrations/using/about-adobe-id.md">자세히 알아보세요</a>.</p><br /> </td> 
  </tr> 
  <tr> 
   <td> <strong>Adobe Analytics 커넥터</strong><br /> </td> 
   <td> Adobe Campaign 및 Adobe Analytics이 이메일 캠페인 후 사용자 행동에 대한 세그먼트를 통해 상호 작용할 수 있도록 이 통합을 구성합니다. 반대로 Adobe Campaign에서 게재한 이메일 캠페인의 지표와 특성을 Adobe Analytics으로 보냅니다.<br /> <p>Campaign - Analytics 커넥터 통합에 대해 <a href="../../integrations/using/gs-aa.md">자세히 알아보기</a>.</p><br /> </td> 
  </tr> 
 </tbody> 
</table>
