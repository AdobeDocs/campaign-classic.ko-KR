---
product: campaign
title: 사용자 정의 수신자 테이블 정보
description: 사용자 정의 수신자 테이블 정보
feature: Configuration, Custom Resources
role: User, Developer
exl-id: d8cea496-b3f3-420a-bf6e-b7cbb321b30d
TQID: 'https://experienceleague.adobe.com/Okjz7RRmzZCTCBNbBqR1nHDq7ML8WjrJrs1XR0aDZSE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: b82389f8-9b5e-4083-8e3b-3cef299fb8b9
    internal-label: Schemas
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: cfc95e9b-b035-4403-a6a9-b27a8a053a37
    internal-label: PI
  - id: a14877cc-63b1-41d9-bf0b-5f97cadd0417
    internal-label: Configuration guidelines
  - id: a2002dba-5e37-4dff-8e04-1cc3ec73558c
    internal-label: Custom resources
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: fbec0d30371fa85a6a3097c79dc25eff5652fd1c
workflow-type: tm+mt
source-wordcount: '374'
ht-degree: 3%
---

# 사용자 정의 수신자 테이블 사용{#about-custom-recipient-table}

Adobe Campaign은 기본 제공 함수 및 프로세스가 연결된 기본 제공 수신자 테이블을 제공합니다. 이 테이블이 데이터 모델에 맞지 않으면 사용자 지정(또는 외부) 수신자 테이블을 사용하여 Campaign에서 외부 데이터베이스의 데이터를 게재용 프로필 세트로 처리할 수 있습니다.

>[!NOTE]
>
>Campaign v7에서 v8로 전환하는 과정의 일부로 Campaign Classic 설명서 세트가 간소화 및 재구성되었습니다. 이제 일반적인 기능은 Campaign v8 설명서 세트에서만 사용할 수 있습니다. 이 페이지에는 사용자 지정 수신자 테이블을 사용하는 방법을 설명하는 페이지가 나열됩니다.
>
>[![이미지](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/custom-recipient){target="_blank"}

## Campaign v8 설명서에서 사용자 지정 수신자 테이블 사용 {#v8-documentation}

* [사용자 지정 수신자 테이블 사용](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/custom-recipient){target="_blank"}(Campaign v8 설명서): 원칙, 이점, 권장 사항 및 제한 사항.
* [스키마 특성](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/schema-characteristics){target="_blank"}(Campaign v8 설명서): 사용자 지정 수신자 테이블에 필요한 스키마.
* [대상 매핑](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/target-mapping){target="_blank"}(Campaign v8 설명서): 사용자 지정 테이블 및 대상 매핑에 연결된 스키마를 만듭니다.
* [인터페이스 구성](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/configuring-the-interface){target="_blank"}(Campaign v8 설명서): 사용자 지정 테이블에서 작동하도록 콘솔을 구성합니다.
* [시드 주소](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/seed-addresses){target="_blank"}(Campaign v8 설명서): 사용자 지정 테이블에 시드 주소를 사용합니다.
* [필터 만들기](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/creating-filters){target="_blank"}(Campaign v8 설명서): 사용자 지정 테이블에 대해 미리 정의된 필터를 만듭니다.
* [워크플로우를 사용하여 프로필 목록 만들기](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/creating-a-profile-list-with-a-workflow){target="_blank"}(Campaign v8 설명서): 타깃팅 워크플로우를 사용하여 목록을 만듭니다.
* [워크플로 관리](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/managing-workflows){target="_blank"}(Campaign v8 설명서): 사용자 지정 표에 워크플로를 기본으로 합니다.
* [보고서 관리](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/developer/schemas-forms/managing-reports){target="_blank"}(Campaign v8 설명서): 기본 수신자 표에 의존하는 보고서를 조정하십시오.
