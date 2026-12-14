---
product: campaign
title: 데이터 업데이트 중
description: 데이터 업데이트 중
feature: Data Management
audience: platform
content-type: reference
topic-tags: profile-management
exl-id: f7dfbc22-4ac3-4b61-927f-34ecc4e35154
TQID: 'https://experienceleague.adobe.com/Ao7kTRz1lHY0sDhOLoWIZNkHEXnL2wIv-0BU0e-2cOs'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: afa4204e-6d08-4e29-bc35-26aafb656d48
    internal-label: Profiles and audiences
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: f529d0bd-1401-4c88-9833-43228cc1d40f
    internal-label: Profiles
  - id: d6330382-c886-4f7a-a4f7-74e3f36c0d9c
    internal-label: Audiences
  - id: f5293531-9312-4099-bfa3-9e67df6a8750
    internal-label: Query Editor
  - id: efa38731-2723-4334-8d8b-a778af834835
    internal-label: Access management
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '778'
ht-degree: 3%
---
# 데이터 업데이트{#updating-data}

>[!NOTE]
>
>이 페이지는 기본 인증을 사용하여 Campaign에 연결하는 운영자에만 적용됩니다.

수신자의 프로필에 연결된 데이터는 수동 또는 자동으로 업데이트할 수 있습니다.

## 자동 업데이트 설정 {#setting-up-an-automatic-update}

워크플로우를 통해 자동 업데이트를 구성할 수 있습니다. 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/docs/campaign/automation/workflows/wf-activities/targeting-activities/update-data.html?lang=ko){target="_blank"}를 참조하십시오.

## 대량 업데이트 수행 {#performing-a-mass-update}

수동 업데이트를 수행하려면 선택한 받는 사람을 마우스 오른쪽 단추로 클릭하여 **[!UICONTROL Actions]** 바로 가기 메뉴를 사용하거나 **[!UICONTROL Actions]** 아이콘을 사용하십시오.

![](assets/s_ncs_user_action_icon.png)

업데이트에는 수신자 집합에 대한 대량 업데이트와 두 프로필 간의 데이터 병합의 두 가지 유형이 있습니다. 각 작업에 대해 도우미를 사용하여 업데이트를 구성할 수 있습니다.

### 대량 업데이트 {#mass-update}

대량 업데이트를 수행하려면 **[!UICONTROL Action > Mass update of selected lines...]**&#x200B;을(를) 사용하십시오. 도우미는 업데이트를 구성하고 실행하는 데 도움이 됩니다.

도우미의 첫 번째 단계는 업데이트할 필드를 지정하는 것입니다.

도우미의 왼쪽 섹션에 사용 가능한 필드 목록이 표시됩니다. **[!UICONTROL Find]** 필드를 사용하여 해당 필드 검색을 실행하십시오. 목록을 탐색하려면 **Enter** 키를 누르십시오. 항목과 일치하는 필드 이름은 아래와 같이 굵게 표시됩니다.

업데이트할 필드를 도우미의 오른쪽 섹션에 표시하려면 두 번 클릭합니다.

![](assets/s_ncs_user_update_wizard01_1.png)

오류가 발생한 경우 **[!UICONTROL Delete]** 단추를 사용하여 업데이트할 필드 목록에서 필드를 삭제하십시오.

업데이트할 프로필에 적용할 값을 선택하거나 입력합니다.

![](assets/s_ncs_user_update_wizard01_12.png)

**[!UICONTROL Distribution of values]**&#x200B;을(를) 클릭하여 현재 폴더에 있는 받는 사람(업데이트의 영향을 받는 받는 받는 사람뿐만 아니라)에 대해 선택한 필드의 값 분포를 표시할 수 있습니다.

![](assets/s_ncs_user_update_wizard01_2.png)

필터를 정의하여 이 창의 값 분포를 표시하거나 현재 폴더를 수정하여 다른 폴더의 값 분포를 표시할 수 있습니다. 이는 읽기 전용 작업이며 정의 중인 업데이트 구성에는 영향을 주지 않습니다.

![](assets/s_ncs_user_update_wizard01_3.png)

이 창을 닫고 **[!UICONTROL Next]**&#x200B;을(를) 클릭하여 두 번째 업데이트 도우미 단계를 표시합니다. 이 단계에서는 **[!UICONTROL Start]**&#x200B;을(를) 클릭하여 업데이트를 시작할 수 있습니다.

![](assets/s_ncs_user_update_wizard01_4.png)

업데이트 실행에 관한 정보가 어시스턴트의 상단 섹션에 표시됩니다.

**[!UICONTROL Stop]**&#x200B;을(를) 통해 업데이트를 취소할 수 있지만 특정 레코드가 업데이트되었을 수 있으며 프로세스를 중지해도 이러한 업데이트가 취소되지 않습니다. 진행률 표시줄에는 작업이 얼마나 진행되었는지 표시됩니다.

### 데이터 병합 {#merge-data}

**[!UICONTROL Merge selected lines...]**&#x200B;을(를) 선택하여 두 받는 사람 프로필의 병합을 시작합니다. 옵션을 선택하기 전에 병합할 프로필을 선택해야 합니다. 병합은 도우미를 사용하여 구성 및 시작됩니다.

이 도우미는 하나 이상의 소스 프로필에서 완료된 각 필드에 대해 검색할 값을 표시합니다. 병합할 프로필에 있는 하나 이상의 필드에 다른 값이 있으면 **[!UICONTROL List of conflicts]** 섹션에 표시됩니다. 그런 다음 다음 다음 예와 같이 목록 아래의 라디오 단추를 사용하여 기본 프로파일을 선택할 수 있습니다.

![](assets/s_ncs_user_merge_wizard01_1.png)

**[!UICONTROL Compute]**&#x200B;을(를) 클릭하여 선택한 결과를 표시합니다.

![](assets/s_ncs_user_merge_wizard01_2.png)

창의 두 섹션에서 **[!UICONTROL Result]** 열을 확인하고 **[!UICONTROL Finish]**&#x200B;을(를) 클릭하여 병합을 실행합니다.

## 데이터 내보내기 {#exporting-data}

목록의 콘텐츠를 내보낼 수 있습니다. 내보내기를 구성하고 실행하려면 다음 작업을 수행하십시오.

1. 내보낼 레코드를 선택합니다.
1. 마우스 오른쪽 단추를 클릭하고 **[!UICONTROL Export...]**&#x200B;을(를) 선택합니다.

   ![](assets/s_ncs_user_export_list.png)

1. 그런 다음 추출할 데이터를 선택합니다. 기본적으로 표시되는 모든 열이 출력 열에 추가됩니다.

   ![](assets/s_ncs_user_export_list_start.png)

   내보내기 도우미를 구성하는 방법에 대한 자세한 내용은 [이 섹션](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/data/import-export/import){target="_blank"}(Campaign v8 설명서)을 참조하십시오.

## 서비스 구독 {#subscribing-to-a-service}

대부분의 경우 수신자는 [이 섹션](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}에 설명된 대로 전용 랜딩 페이지를 통해 뉴스레터를 구독합니다. 단, 필터링된 수신자의 프로필은 서비스(뉴스레터 또는 바이럴 서비스)에 수동으로 가입할 수 있습니다. 방법은 다음과 같습니다.

1. 구독할 수신자를 선택하고 마우스 오른쪽 단추를 클릭합니다.
1. **[!UICONTROL Actions > Subscribe selection to a service]**&#x200B;을(를) 선택합니다.

   ![](assets/s_ncs_user_selection_subscribe_service.png)

1. 원하는 서비스를 선택하고 **[!UICONTROL Next]**:

   ![](assets/s_ncs_user_selection_subscribe_service_2.png)

   >[!NOTE]
   >
   >이 편집기를 사용하면 새 서비스를 만들 수 있습니다. **[!UICONTROL Create]** 단추를 클릭하세요.

1. 받는 사람에게 **[!UICONTROL Send a confirmation message]**&#x200B;할 수 있습니다. 이 메시지의 내용은 선택한 서비스에 연결된 구독 시나리오에서 구성할 수 있습니다.
1. **[!UICONTROL Start]** 단추를 클릭하여 구독 프로세스를 실행하십시오.

   ![](assets/s_ncs_user_selection_subscribe_service_3.png)

창의 위쪽 섹션에서 실행 프로세스를 모니터링할 수 있습니다. **[!UICONTROL Stop]** 단추를 사용하여 프로세스를 중지할 수 있습니다. 그러나 이미 처리된 수신자는 구독됩니다.

**[!UICONTROL Do not keep a trace of this job in the database]** 옵션의 선택을 취소하면 이 프로세스에 대한 정보가 저장될 실행 폴더를 선택하거나 만들 수 있습니다.

프로세스를 확인하려면 이 작업과 관련된 받는 사람의 프로필의 **[!UICONTROL Subscriptions]** 탭이나 **[!UICONTROL Profiles and Targets > Services and Subscriptions]** 노드를 통해 액세스되는 **[!UICONTROL Subscriptions]** 탭으로 이동합니다.

![](assets/s_ncs_user_selection_subscribe_service_4.png)

>[!NOTE]
>
>정보 서비스 만들기 및 구성에 대한 자세한 내용은 [이 페이지](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"}를 참조하세요.
