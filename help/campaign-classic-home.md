---
keywords: Campaign Classic;home;popular topics
product: campaign
title: Adobe Campaign Classic v7 제품 설명서
exl-id: 6b3f1689-80de-49fd-b7ee-7a2a1931d157
TQID: 'https://experienceleague.adobe.com/Q6Oc24mo-1qDAxCWu2lGT4UvRLXB78Tr5X4sb2kHFw8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
  - id: b12f6872-9271-4369-85e5-86969a0b99a2
    internal-label: APIs
subfeature_v2:
  - id: d3b34fea-a110-482f-adb2-aae8d686bac8
    internal-label: Transactional messaging
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: ee16605c2f59a4be577a56bd6338ed07efc959f3
workflow-type: tm+mt
source-wordcount: '1058'
ht-degree: 89%
---
# Campaign Classic v7 설명서 {#campaign-classic-documentation}

이 설명서는 **온프레미스 및 하이브리드** 배포를 위한 Campaign Classic v7 설치, 구성, 업그레이드, 작업 및 v7에만 해당하는 기능 등을 설명합니다. 인스턴스가 Adobe(Managed Cloud Services)에서 호스팅되는 경우 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/campaign-home){target="_blank"}를 참조하세요. Campaign v8에서 동일한 방식으로 문서화하는 콘텐츠는 더 이상 여기에 중복하여 제공하지 않습니다. [v7에서 v8로](#from-v7-to-v8)를 참조하세요.

<!--![](platform/using/assets/do-not-localize/banner_acc_doc.jpg) -->

## 새로운 기능

Adobe Campaign Classic v7 제품 및 설명서의 최신 개선 사항을 살펴보십시오! 기능, 개선 사항, 수정 사항을 종합한 목록은 상세한 [릴리스 정보](rn/using/latest-release.md)에서 확인할 수 있습니다.

>[!BEGINTABS]


>[!TAB 2026년 10월 릴리스가 공개되었습니다!]

Campaign Classic v7.4.5 - 2026년 10월 빌드(빌드 9420)에서는 Analytics 외부 계정, 개인화 보류 중 상태에서 멈춘 전달, 서버 CPU 사용량, 간헐적인 데이터 모델 업데이트 오류, 전달 생성 시 스팸 검사 오류 및 반복적으로 발생하는 소프트 바운스의 격리와 관련된 문제를 해결합니다.

[![이미지](assets/do-not-localize/learn-more-button.svg)](rn/using/latest-release.md)

>[!TAB Adobe IMS로 이동]

보안 및 인증 프로세스를 강화하기 위해 Adobe Campaign은 최종 사용자 인증 모드를 로그인/암호 기본 인증에서 Adobe IMS(Identity Management System)로 마이그레이션할 것을 강력히 권장합니다.

[![이미지](assets/do-not-localize/learn-more-button.svg)](technotes/using/ac-ims.md)


>[!ENDTABS]

## 기본 사항으로 시작

<table style="table-layout:fixed">
  <tr style="border: 0;">
    <td>
    <a href="platform/using/launching-adobe-campaign.md"><img src="assets/do-not-localize/start-launch.png"></a></a>
    <div><strong>Adobe Campaign 시작</strong><br/>Campaign 클라이언트 콘솔을 실행하고 Campaign 애플리케이션 서버에 연결하는 방법에 대해 알아봅니다.</div>
    </td>
    <td>
    <a href="platform/using/about-profiles.md"><img src="assets/do-not-localize/start-profiles.png"></a>
    <div><strong>프로필 추가 및 관리</strong><br/>Adobe Campaign v7 데이터베이스의 프로필 관리를 쉽게 살펴볼 수 있습니다. 수동으로 또는 가져오기를 통해 프로필을 추가하여 고객 데이터를 세분화하고 캠페인을 손쉽게 사용자 지정할 수 있습니다.</div>
    </td>
    <td>
    <a href="https://experienceleague.adobe.com/ko/docs/campaign/automation/workflows/introduction/about-workflows" target="_blank"><img src="assets/do-not-localize/start-workflows.jpeg"></a>
    <div><strong>워크플로로 자동화</strong><br/>워크플로를 활용하여 세분화, 캠페인 실행, 파일 처리, 인원 참여 등의 프로세스를 디자인하는 방법을 알아봅니다.
    </div></td>
    <td>
    <a href="delivery/using/communication-channels.md"><img src="assets/do-not-localize/start-deliveries.jpeg"></a>
    <div><strong>게재 만들기</strong><br/>여러 채널(이메일, SMS, 푸시 알림 등)에서 메시지를 보내는 방법을 알아봅니다.</div>
    </td>
  </tr>
  <tr style="border: 0;">
    <td align="center"><a href="platform/using/launching-adobe-campaign.md"><img src="assets/do-not-localize/learn-more-button.svg"></a></td>
    <td align="center"><a href="platform/using/about-profiles.md"><img src="assets/do-not-localize/learn-more-button.svg"></a></td>
    <td align="center"><a href="https://experienceleague.adobe.com/ko/docs/campaign/automation/workflows/introduction/about-workflows" target="_blank"><img src="assets/do-not-localize/learn-more-button.svg"></a></td>
    <td align="center"><a href="delivery/using/communication-channels.md"><img src="assets/do-not-localize/learn-more-button.svg"></a></td>
    </tr>
</table>

## 설명서 살펴보기

<table style="table-layout:auto">
  <tr style="border: 0;">
    <td>
      <img src="assets/do-not-localize/icon-configure.svg" width="35px">
      <br/>
      <strong>관리자</strong><br/><a href="production/using/architecture-and-open-ports.md">아키텍처 원칙</a> - <a href="production/using/syslogd-port-and-security-zones.md">Campaign 구성</a> - <a href="platform/using/launching-adobe-campaign.md">Campaign에 연결</a> - <a href="installation/using/external-accounts.md">외부 시스템에 연결</a> - <a href="platform/using/access-management.md">권한</a> - <a href="platform/using/privacy-and-recommendations.md">개인 정보 및 동의</a> - <a href="production/using/build-upgrade.md">빌드 업그레이드 수행</a> - <a href="delivery/using/about-deliverability.md">전달성</a>
    </td>
    <td>
      <img src="assets/do-not-localize/icon-send.svg" width="35px">
      <br/>
      <strong>마케터</strong><br/><a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/campaign-ui" target="_blank">사용자 인터페이스</a> (Campaign v8 설명서) - <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/data/import-export/import" target="_blank">데이터 가져오기 및 내보내기</a> (Campaign v8 설명서) - <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/audience/create-audiences/create-audiences" target="_blank">목록 만들기</a> (Campaign v8 설명서) - <a href="delivery/using/about-services-and-subscriptions.md">서비스 및 구독</a> - <a href="delivery/using/communication-channels.md">커뮤니케이션 채널</a> - <a href="delivery/using/about-personalization.md">개인화</a> - <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/send/create-message" target="_blank">증명 보내기</a> (Campaign v8 설명서) - <a href="https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/a-b-testing/get-started-a-b-testing" target="_blank">A/B 테스트</a> - <a href="message-center/using/about-transactional-messaging.md">트랜잭션 메시지</a> - <a href="interaction/using/interaction-and-offer-management.md">상호 작용 및 오퍼 관리</a> - <a href="https://experienceleague.adobe.com/ko/docs/campaign/automation/workflows/introduction/about-workflows" target="_blank">워크플로로 자동화</a> (Campaign v8 설명서) - <a href="https://experienceleague.adobe.com/docs/campaign/automation/campaign-orchestration/set-up-campaigns.html?lang=ko" target="_blank">마케팅 캠페인</a> - <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/tracking/tracking" target="_blank">메시지 추적</a> (Campaign v8 설명서) - <a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/gs-reporting" target="_blank">보고</a> (Campaign v8 설명서)
    </td>
    <td>
      <img src="assets/do-not-localize/icon-dev.svg" width="35px">
      <br/>
      <strong>개발자</strong><br/><a href="https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/developer/datamodel" target="_blank">데이터 모델 설명</a> (Campaign v8 설명서) - <a href="configuration/using/about-schema-reference.md">스키마 구조</a> - <a href="configuration/using/editing-forms.md">입력 양식</a> - <a href="configuration/using/about-web-services.md">API</a> - <a href="https://experienceleague.adobe.com/ko/tools/campaign-api" target="_blank">JSAPI 참조 설명서</a> - <a href="configuration/using/about-custom-recipient-table.md">사용자 정의 수신자 테이블</a>
    </td>
  </tr>
</table>

## v7에서 v8로 {#from-v7-to-v8}

Campaign v8 설명서에 설명된 콘텐츠는 v7 설명서에서 제거되었습니다. 이 표에서 찾아보세요.

| 혹시 찾으시는 항목이... | Campaign v8 설명서로 이동 |
| --- | --- |
| 사용자 인터페이스 | [사용자 인터페이스 살펴보기](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/campaign-ui){target="_blank"} |
| 프로필, 목록, 가져오기 및 내보내기 | [프로필 및 데이터 가져오기](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/data/import-export/import){target="_blank"} |
| 워크플로 | [워크플로 정보](https://experienceleague.adobe.com/ko/docs/campaign/automation/workflows/introduction/about-workflows){target="_blank"} |
| 마케팅 캠페인 | [마케팅 캠페인 시작](https://experienceleague.adobe.com/ko/docs/campaign/automation/campaign-orchestration/set-up-campaigns){target="_blank"} |
| 게재 만들기 및 보내기 | [메시지 만들기](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/send/create-message){target="_blank"} |
| 보고서, 설명 분석 및 큐브 | [보고 시작](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/analytics/reports/gs-reporting){target="_blank"} |
| A/B 테스트 | [A/B 테스트 시작](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/a-b-testing/get-started-a-b-testing){target="_blank"} |
| 시드 주소 | [시드 주소](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/developer/schemas-forms/seed-addresses){target="_blank"} |
| 서비스 및 구독 | [구독 관리](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/subscriptions-and-referrals/managing-subscriptions){target="_blank"} |
| 콘텐츠 관리 모듈 | [콘텐츠 관리 정보](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/content-management/about-content-management){target="_blank"} |
| 권한 | [권한 시작](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/permissions/gs-permissions){target="_blank"} |
| 입력 양식 | [입력 양식 시작](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/developer/schemas-forms/forms){target="_blank"} |
| 스키마 및 데이터 모델 | [스키마 작업](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/developer/schemas-forms/schemas){target="_blank"} |
| 개인 정보 보호 및 동의 | [개인 정보 관리](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/privacy/security){target="_blank"} |

## 추가 리소스

[Adobe Campaign 제품 설명](https://helpx.adobe.com/kr/legal/product-descriptions/adobe-campaign-managed-cloud-services.html){target="_blank"} - [호환성 매트릭스](rn/using/compatibility-matrix.md) - [튜토리얼](https://experienceleague.adobe.com/docs/campaign-classic-learn/tutorials/overview.html?lang=ko){target="_blank"} - [Campaign용 컨트롤 패널](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/key-features.html?lang=ko){target="_blank"} - [이메일 추적 픽셀 및 CNIL 지침](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/new/cnil-pixel-tracking){target="_blank"}
