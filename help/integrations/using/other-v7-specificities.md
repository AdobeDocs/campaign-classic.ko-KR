---
product: campaign
title: 기타 v7 통합 특성
description: Campaign v8에서도 사용할 수 있는 통합을 위한 Campaign v7 온-프레미스 및 하이브리드 배포에 대해서만 적용되는 사항을 알아봅니다
feature: Integrations
audience: integrations
content-type: reference
level: Intermediate, Experienced
topic-tags: campaign-integrations
exl-id: 187621a5-98a5-4137-b448-3a17c1934003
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
source-git-commit: 130c4ff598cebc007b35158b6f85310c3fc54609
workflow-type: tm+mt
source-wordcount: '984'
ht-degree: 1%
---
# 기타 v7 통합 특성 {#other-v7-specificities}

다음 통합은 Campaign v7 및 v8에서 일반적으로 사용됩니다. 이러한 문서는 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/integration){target="_blank"}에 설명되어 있습니다. 이 페이지에서는 온-프레미스 및 하이브리드 배포에 대해서만 적용되는 사항을 설명합니다.

## Experience Cloud 트리거 {#triggers}

이 기능을 사용하는 방법에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/ac-triggers){target="_blank"}를 참조하세요.

온-프레미스 및 하이브리드 배포에 대한 특성은 다음과 같습니다.

* Experience Cloud 트리거를 구현하려면 구성 파일 **config-&lt;instance-name>.xml**&#x200B;에서 Developer Console 프로젝트에 인증 유형을 업데이트한 다음 `config -reload`을(를) 실행하고 파이프라인된 프로세스를 다시 시작하십시오.

  ```
  <pipelined ... authType="imsJwtToken"  ... />
  ```

* 파이프라인 옵션을 구성한 후 파이프라인 프로세스를 다시 시작하여 변경 사항을 적용합니다.

  ```
  nlserver restart pipelined@instance
  ```

* &quot;마스크에 해당하는 작업이 없습니다 pipelined@instance&quot; 오류와 함께 파이프라인이 실패하면 사용 중인 Adobe Campaign 버전은 파이프라인을 지원하지 않습니다. 구성 파일에 파이프라인된 요소가 있는지 확인합니다. 그렇지 않은 경우 Campaign 20.3 / Gold Standard 11 이상으로 업그레이드하십시오.
* &quot;주체가 올바른 조직 또는 클라이언트여야 합니다.&quot;라는 오류와 함께 파이프라인이 실패한 경우 조직 ID(ImsOrgId)가 **serverConf.xml** 파일에 설정되어 있는지 확인하십시오. 또한 인스턴스 구성 파일의 빈 조직 ID가 기본 ID를 무시하는지 확인하십시오. 그렇다면 빼십시오.

## Adobe Experience Manager {#aem}

이 기능을 사용하는 방법에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/ac-aem){target="_blank"}를 참조하세요.

온-프레미스 및 하이브리드 배포에 대한 특성은 다음과 같습니다.

AEM 전용 보안 영역을 만드는 것이 좋습니다. 자세한 내용은 [설치 가이드](../../installation/using/security-zones.md)를 참조하세요. Adobe Experience Manager에서 로그인 및 암호를 통해 Adobe Campaign에 연결할 수 있도록 하려면 **serverConf.xml** 구성 파일을 열고 선택한 보안 영역의 **allowUserPassword** 특성에 액세스하여 **true**(으)로 설정하십시오.

## 자산 {#assets}

이 기능을 사용하는 방법에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}를 참조하세요.

온-프레미스 및 하이브리드 배포에 대한 특성은 다음과 같습니다.

Adobe Campaign 온-프레미스 환경의 컨텍스트에서는 AEM Assets도 온프레미스가 아닌 경우 Assets과의 통합을 사용할 수 없습니다.

Adobe Experience Cloud에서 공유한 Assets을 다음과 같이 이메일 및 랜딩 페이지에서 사용할 수 있습니다.

1. 새 이메일 또는 새 랜딩 페이지를 만듭니다.

   Adobe Experience Manager 자산 라이브러리의 자산을 사용하는 경우 [통합을 구성](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets#integrating-with-aem-assets){target="_blank"}할 때 만든 게재 템플릿을 사용하십시오(Campaign v8 설명서).

   이 특정 템플릿이 없는 경우 게재 **속성**&#x200B;에서 **[!UICONTROL Content editing mode]**(**[!UICONTROL Advanced]** 탭)이 **DCE**(으)로 설정되어 있고 AEM Assets 리소스 라이브러리에 액세스하는 데 사용할 AEM 외부 계정이 제공되었는지 확인하십시오.

1. 편집 창에서 이미지를 추가할 옵션을 선택합니다.

   * [표준 편집 모드](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/emails/defining-the-email-content.html?lang=ko#adding-images){target="_blank"}를 사용하는 경우 **[!UICONTROL Image]** > **[!UICONTROL Select a shared asset]**&#x200B;을(를) 선택하십시오.

     ![](assets/dam_insert_image_standard.png)

   * [고급 편집 모드](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/content/editing-html-content/about-campaign-html-editor){target="_blank"}(Campaign v8 설명서)(DCE)를 사용하는 경우 이미지 블록으로 이동한 다음 상황별 메뉴를 통해 **[!UICONTROL Select a shared asset]**&#x200B;을(를) 선택합니다.

     ![](assets/dam_insert_image_dce.png)

     >[!NOTE]
     >
     >DCE를 사용할 때는 [웹 액세스](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/campaign-ui#ui-access){target="_blank"}(Campaign v8 설명서)에서 Adobe Campaign의 공유 이미지를 삽입할 수 없습니다.

1. 선택 창이 열리면 이미지를 선택한 다음 확인합니다.

   Adobe Campaign 인스턴스가 구성되는 방식에 따라 사용 가능한 이미지는 Adobe Experience Cloud 라이브러리 또는 AEM Assets 라이브러리에서 제공됩니다. [Assets에 대한 액세스 구성](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/connect/configuring-access-to-assets){target="_blank"}(Campaign v8 설명서) 섹션을 참조하십시오.

   ![](assets/dam_shared_image_selection.png)

>[!NOTE]
>
>Adobe Target과의 통합을 사용하는 경우 공유 이미지를 기본 이미지로 사용할 수 있습니다. [이 페이지](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}를 참조하세요(Campaign v8 설명서).

## Adobe Target {#target}

이 기능을 사용하는 방법에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/connect/ac-at){target="_blank"}를 참조하세요.

온-프레미스 및 하이브리드 배포에 대한 특성은 다음과 같습니다.

호스팅 또는 하이브리드 고객은 Adobe 담당자에게 연락하여 Adobe Target과의 통합을 구성합니다. 아래 단계는 온-프레미스 고객에게만 적용됩니다.

이 통합에는 다음이 필요합니다.

* [!DNL Adobe CX Enterprise] 및 Adobe Target 조직
* Adobe Campaign과의 연결을 설정하기 위해 지정된 Adobe Target rawbox

Adobe Campaign에서 이 통합을 구성하려면 아래 단계를 따르십시오.

1. **[!UICONTROL Integration with the Adobe Experience Cloud]** 기본 제공 패키지를 설치합니다. [자세히 알아보기](../../platform/using/working-with-data-packages.md#installing-a-standard-package)

   이 패키지를 사용하면 Digital Asset Manager를 통해 공유 에셋에 액세스할 수 있습니다.

1. IMS(Adobe ID 연결 서비스)를 통해 연결하여 Adobe Experience Cloud를 통해 공유한 이미지를 이메일에서 사용할 수 있습니다. [자세히 알아보기](../../integrations/using/about-adobe-id.md)
1. **[!UICONTROL Administration > Platform > Options]**(으)로 이동하여 Adobe Target에 대한 서버 및 조직(테넌트) 옵션을 구성합니다.

   ![](assets/tar_options.png)

   * **[!UICONTROL TNT_EdgeServer]**: 통합에 사용되는 Adobe Target 서버입니다. 이 옵션은 기본적으로 이미 선택되어 있습니다. 이 값은 **[!UICONTROL Domain Server]** Adobe Target 다음에 **/m2** 값이 옵니다. 예: **tt.omtrdc.net/m2**.
   * **[!UICONTROL TNT_TenantName]**: Adobe Target 조직 이름입니다. 이 값은 Adobe Target **[!UICONTROL Client]**&#x200B;의 이름에 해당합니다.

>[!CAUTION]
>
>하이브리드 및 호스팅 아키텍처의 경우 이러한 옵션은 [중간 소싱 서버](../../installation/using/mid-sourcing-server.md) 및 [실행 인스턴스](../../message-center/using/configuring-instances.md#execution-instance)를 포함한 모든 서버에서 설정해야 합니다.

## 대상자 공유 {#audience-sharing}

이 기능을 사용하는 방법에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/audience/create-audiences/shared-audiences){target="_blank"}를 참조하세요.

온-프레미스 및 하이브리드 배포에 대한 특성은 다음과 같습니다.

대상 공유 통합에 대한 요청을 Adobe에 제출하기 전에 Adobe IMS(Identity Management System)가 시스템에서 활성화되어 있는지 확인하십시오. [자세히 알아보기](../../integrations/using/about-adobe-id.md).
