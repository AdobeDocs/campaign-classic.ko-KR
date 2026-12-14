---
product: campaign
title: SMS 메시지 기본 정보
description: Campaign Classic v7의 SMS 메시지에 대해 알아보고 Campaign v7 및 v8에 공통되는 페이지를 찾습니다
feature: SMS
role: User
exl-id: 17c41870-f88a-45a8-8384-fe7c1caab5fa
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 42177a5a7f07ed7b20667a89fddaa734ffb150ac
workflow-type: tm+mt
source-wordcount: '505'
ht-degree: 5%
---
# SMS 메시지 기본 정보{#about-sms-channel}

Adobe Campaign을 사용하여 SMS 게재를 만들어 개인화된 텍스트 메시지를 대상자에게 보냅니다.

>[!NOTE]
>
>Campaign v7에서 v8로 전환하는 과정의 일부로 Campaign Classic 설명서 세트가 간소화 및 재구성되었습니다. 이제 일반적인 기능은 Campaign v8 설명서 세트에서만 사용할 수 있습니다.

>[!BEGINTABS]

>[!TAB SMS 채널 설명서]

SMS 채널에 대한 자세한 내용은 [Campaign v8 설명서](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/send/sms/sms){target=_blank}를 참조하세요.


[![이미지](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/send/sms/sms){target="_blank"}


>[!TAB SMS 게재 만들기]

Campaign v8 설명서에서 SMS 게재를 만들고 보내는 주요 단계 **을(를) 배웁니다**.

* [SMS 게재 만들기](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/create-sms){target="_blank"}: SMS 게재를 만드는 방법을 알아봅니다.
* [콘텐츠 정의](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-content){target="_blank"}: SMS 게재의 콘텐츠를 정의하고 개인화하는 방법을 알아봅니다.
* [대상 선택](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-audience){target="_blank"}: SMS 게재 대상을 설정하는 방법을 알아봅니다.
* [SMS 증명 보내기](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-proofs){target="_blank"}: SMS 게재의 증명을 보내는 방법을 알아봅니다.
* [대상자에게 보내기](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/sms-send){target="_blank"}: 대상자에게 SMS 게재를 보내는 방법을 알아봅니다.


>[!TAB SMS 채널 구성]

Campaign v8 설명서&#x200B;**에서 SMS 채널**&#x200B;을(를) 구성하는 방법을 알아보려면 다음 페이지를 참조하십시오.

* [SMS 게재 설정](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/sms-delivery-settings){target="_blank"}: SMS 게재를 설정하는 방법을 알아봅니다.
* [SMPP 외부 계정 설정](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-external-account){target="_blank"}: SMPP 외부 계정을 구성하는 방법을 알아봅니다.
* [SMPP 연결 확인](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connection){target="_blank"}: SMPP 연결의 유효성을 검사하는 방법을 알아봅니다.
* [중간 소싱 인프라](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/sms-mid-sourcing){target="_blank"}: 중간 소싱 인프라에서 SMS 게재를 구성하는 방법을 알아봅니다.
* [SMPP 커넥터 설명](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/sms/config-sms/smpp-connector-delivery){target="_blank"}: 게재에서 SMPP 커넥터 설정에 대해 알아봅니다.


>[!ENDTABS]

## Campaign Classic 관련 구성 {#v7-specificities}

다음 페이지에서는 Campaign Classic v7과 관련된 SMS 채널 구성 및 작업에 대해 설명합니다.

* [독립 실행형 인스턴스에서 SMS 구성](sms-set-up.md): SMPP 외부 계정을 만들고 문자 음역, 텍스트 인코딩 및 자동 회신을 설정합니다.
* [중간 소싱 인프라에서 SMS 구성](sms-set-up-mid.md): 중간 소싱 및 마케팅 서버에서 SMS 연산자와 외부 계정을 만듭니다.
* [SMS 커넥터 프로토콜 및 설정](sms-protocol.md): SMPP 프로토콜, PDU 및 커넥터 설정.
* [추가 구성](sms-send.md): 고급 전송 매개 변수, 인바운드 메시지, inSMS 스키마 및 자동 회신.
* [SMS 문제 해결](troubleshooting-sms.md): 외부 계정, 공급자 및 메시지 전송에서 가장 일반적인 문제를 진단합니다.
