---
product: campaign
title: Adobe Campaign Classic 정보
description: 주요 기능, 사용자 인터페이스 및 글로벌 지침을 살펴보십시오.
feature: Overview
role: User
level: Beginner
exl-id: 8febceb0-9694-4045-a630-a7ff2fd18943
TQID: 'https://experienceleague.adobe.com/qngVGmYzQ0Qrr1erTTlSEO7FX6djL-mfax-N4ypchy8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
  - id: e8d937ec-9046-41b5-834b-d22a624e0d37
    internal-label: Campaign overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: d00e9f03-e50b-4162-b143-0c0817c937c2
    internal-label: Customer journeys
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '241'
ht-degree: 56%
---
# Campaign Classic 시작{#about-adobe-campaign-classic}

높은 수준의 고객 참여도와 훌륭한 경험을 제공하려면 브랜드는 모든 접점에서 일관된 고객 여정을 만들어야 합니다. 마케터는 이제 마케팅 투자에 대한 높은 수익을 제공하고 충성도를 높일 수 있는 크로스 채널 마케팅 캠페인을 효율적으로 디자인, 계획, 실행, 관리 및 최적화할 수 있습니다.

Adobe Campaign을 사용하면 대화형 마케팅 캠페인 만들기를 조정할 수 있습니다. Adobe Campaign에는 마케팅 및 고객 커뮤니케이션 프로세스를 모델, 간소화 및 자동화하는 혁신적인 기능이 있습니다.


>[!BEGINTABS]

>[!TAB Campaign으로 시작]

Adobe Campaign 클라이언트 콘솔 및 해당 사용자 인터페이스를 시작하는 방법에 대해 알아보려면 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/campaign-ui){target=_blank}를 참조하세요.

[![이미지](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/campaign-ui){target="_blank"}

>[!TAB 캠페인 시작]

* [호환성 매트릭스](../../rn/using/compatibility-matrix.md#ClientConsoleoperatingsystems)에서 Adobe Campaign 클라이언트 콘솔과의 시스템 및 도구 호환성을 확인합니다.

* 이 페이지에서 [Adobe Campaign을 설치하고 로그온하는 방법에 대해 알아보려면](launching-adobe-campaign.md).

>[!TAB Campaign UI 찾아보기]

* 이 페이지에서 Adobe Campaign 사용자 인터페이스 [을(를) 살펴보세요](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/campaign-ui){target="_blank"}(Campaign v8 설명서).

* [Campaign 탐색기](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/campaign-ui#ac-explorer-ui){target="_blank"}를 사용하여 작업하는 방법을 알아봅니다(Campaign v8 설명서).

>[!ENDTABS]

<!--

## Key capabilities {#key-capabilities}

Adobe Campaign provides a platform for designing cross-channel customer experiences and provides an environment for visual campaign orchestration, real time interaction management and cross channel execution.

The marketing campaign cycle in Adobe Campaign illustrates the main areas of functionality of the product:

![](assets/d_ncs_user_emarketing.png)

### Integrated customer profile {#integrated-customer-profile}

Profiles (customers, prospects, newsletter subscribers, etc.) are centralized in the Adobe Campaign database. There are many possible mechanisms for acquiring profiles and building up this database: on-line collection via web forms, manual or automatic import of text files, replication with company databases or other information systems. With Adobe Campaign, you can incorporate marketing history, purchase information, preferences, CRM data, and any relevant PII data in a consolidated view to analyze and take action.

In Adobe Campaign, recipients are the default profiles targeted for sending deliveries (emails, SMS, etc.). Thanks to the recipient data that are stored in the database, you will be able to filter the target that will receive any given delivery and to add personalization data in your delivery contents. Other types of profiles exist in the database. They are designed for different uses. For example, seed profiles are made to test your deliveries before they are sent to the final target.

Profile management basics are explained in [About profiles](../../platform/using/about-profiles.md).

### Targeted segmentation {#targeted-segmentation}

Adobe Campaign has powerful, user-friendly segmentation and targeting features that let you create highly targeted, differentiated offers. The descriptive analysis functionality lets you analyze information upstream and downstream of your marketing campaigns, and the filter management and [graphical query editor](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/data/query/query-editor){target="_blank"} (Campaign v8 documentation) functionality lets you filter your subscriber population and sample or create target groups based on an unlimited number of criteria. The analysis and targeting features are described in [this page](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/analyzing-populations/about-descriptive-analysis){target="_blank"} and in the [Creating filters](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/audience/create-filters){target="_blank"} (Campaign v8 documentation) section.

The advanced Data Management functionality extends the data processing capabilities. It simplifies and optimizes the targeting process by including data not modeled in the datamart. This functionality is detailed in [this page](https://experienceleague.adobe.com/ko/docs/campaign/automation/workflows/introduction/wf-type/targeting-workflows){target="_blank"} (Campaign v8 documentation).

### Cross-channel campaign orchestration {#cross-channel-campaign-orchestration}

Adobe Campaign lets you design and orchestrate targeted and personalized campaigns on multiple channels: email, direct mail, SMS, push notification. A single interface provides you with all the functions required to schedule, orchestrate, configure, personalize, automate, execute, and measure all your campaigns and communications. For more on scheduling and executing campaigns, refer to [this page](https://experienceleague.adobe.com/ko/docs/campaign/automation/campaign-orchestration/marketing-campaign-create){target="_blank"} (Campaign v8 documentation).

### Personalization and real-time interaction {#personalization-and-real-time-interaction}

Attract your customers' attention and improve response rates thanks to the advanced personalization of message content and headers based on customer profiles and preferences. For more on message content management and personalization, refer to [this page](../../delivery/using/about-personalization.md). Collaborative management of content, notification and approval circuits are detailed in [this section](https://experienceleague.adobe.com/ko/docs/campaign/automation/mrm/about-marketing-resource-management){target="_blank"} (Campaign v8 documentation).

### Analysis and reporting {#analysis-and-reporting}

Adobe Campaign lets you monitor and interpret the behavior of your customers by gradually enriching their data and profiles. The reporting and analysis tools let you capitalize on each new campaign, target your marketing initiatives better, and optimize their impact and return on investment. Refer to [this page](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/ac-reports/delivery-reports){target="_blank"} for more information.

### [!DNL Adobe CX Enterprise] integrations {#adobe-experience-cloud-integrations}

You can combine the delivery functionalities and advanced campaign management functionalities of Adobe Campaign with a set of solutions created to help you personalize your users' experience: Adobe Experience Manager, Adobe Analytics, Adobe Target or Adobe Experience Cloud triggers for example. You can also integrate to Adobe IMS and login to Campaign with your Adobe ID. For more on cross-solution and authentication integrations, refer to [this section](../../integrations/using/about-adobe-id.md).

## Core capabilities and add-ons {#core-capabilities-and-add-ons}

Adobe Campaign offers a set of capabilities to help you implementing and optimizing the conversational marketing functionalities depending on your needs and your architecture. Some of them are core capabilities and some depend on the installation of a package and on your configuration. A detailed product description is available here: [Adobe Campaign product description](https://helpx.adobe.com/kr/legal/product-descriptions/adobe-campaign-managed-cloud-services.html){target="_blank"}.

The following capabilities are available. Depending on your license agreement, some of these capabilities can be available or not in your instance.

* [Channels](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/send/create-message){target="_blank"} (Campaign v8 documentation) - design and send deliveries on various channels: email, SMS, Line, mobile app, direct mail,
* [Campaign](https://experienceleague.adobe.com/ko/docs/campaign/automation/campaign-orchestration/set-up-campaigns){target="_blank"} (Campaign v8 documentation) - orchestrate cross-channel campaigns,
* [MRM](https://experienceleague.adobe.com/ko/docs/campaign/automation/mrm/about-marketing-resource-management){target="_blank"} (Campaign v8 documentation) - manage marketing resources and budgets,
* [Interaction](../../interaction/using/interaction-and-offer-management.md) - managing offers with Campaign,
* [Message Center](../../message-center/using/about-transactional-messaging.md) - send transactional messages by email, SMS or on mobile app,
* [Social Marketing](../../social/using/about-social-marketing.md) - communicate on social media: Facebook, X (formerly known as Twitter),
* [Workflow](https://experienceleague.adobe.com/ko/docs/campaign/automation/workflows/introduction/about-workflows){target="_blank"} (Campaign v8 documentation) / Data Management - automate processes and manage data with workflows,
* [Web applications](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/content/web-applications/about-web-applications){target="_blank"} (Campaign v8 documentation) - create web pages and forms,
* [Survey Manager](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/content/surveys/about-surveys){target="_blank"} (Campaign v8 documentation) - create online surveys and polls,
* [Content Manager](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/send/content-management/about-content-management){target="_blank"} - manage email content,
* [Distributed Marketing](https://experienceleague.adobe.com/ko/docs/campaign/automation/distributed-marketing/about-distributed-marketing){target="_blank"} (Campaign v8 documentation) - coordinate campaigns for central/local agencies,
* [Response Manager](https://experienceleague.adobe.com/ko/docs/campaign/automation/response-manager/about-response-manager){target="_blank"} (Campaign v8 documentation) - manage customer response,
* [Connectors](../../platform/using/about-connectors.md) - use connectors to communicate with external solutions and database engines,
* [Web Services](../../configuration/using/about-web-services.md) - use Campaign through APIs/Web Services,
* [Reporting](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"} - access built-in reports, analyze data and design your own reports.

-->

## 튜토리얼 비디오 {#video}

이 비디오에서는 Campaign Classic의 주요 기능 및 성능을 소개합니다.

>[!VIDEO](https://video.tv.adobe.com/v/39520?captions=kor&quality=12)

추가 Campaign Classic 방법 비디오는 [여기](https://experienceleague.adobe.com/docs/campaign-classic-learn/tutorials/overview.html?lang=ko)에서 시청할 수 있습니다.
