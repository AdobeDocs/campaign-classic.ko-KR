---
product: campaign
title: 데이터 가져오기 및 내보내기
description: 가져오기 및 내보내기를 설명하는 Campaign v8 페이지와 온-프레미스 및 하이브리드 배포에 대한 정보를 찾습니다
feature: Monitoring
audience: platform
content-type: reference
topic-tags: importing-and-exporting-data
exl-id: 2cbf3f2b-515c-4aef-80c7-b26a76d7f434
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
  - id: e519a22f-a06a-42fc-9d09-d78a3ab2c434
    internal-label: Monitoring guidelines
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '688'
ht-degree: 5%
---

# 데이터 가져오기 및 내보내기 {#import-and-export-data}

Campaign을 사용하면 파일에서 데이터베이스로 데이터를 로드하고 데이터베이스에서 데이터를 추출할 수 있습니다. 가져오기 및 내보내기 도우미를 사용하여 일회성 작업을 실행하거나 워크플로우에서 자동화할 수 있습니다.

>[!NOTE]
>
>Campaign v7에서 v8로 전환하는 과정의 일부로 Campaign Classic 설명서 세트가 간소화 및 재구성되었습니다. 이제 일반적인 기능은 Campaign v8 설명서 세트에서만 사용할 수 있습니다. 이 페이지에서는 이러한 페이지를 나열하고 온-프레미스 및 하이브리드 배포에 대한 정보를 설명합니다.
>
>[![이미지](../../assets/do-not-localize/learn-more-button.svg)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}

## Campaign v8 설명서에서 가져오기 및 내보내기 {#v8-documentation}

* [데이터 가져오기 및 내보내기](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-and-export-data){target="_blank"}(Campaign v8 설명서): 모든 가져오기 및 내보내기 페이지에 대한 개요.
* [가져오기 및 내보내기 도우미 사용](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import){target="_blank"}(Campaign v8 설명서): 가져오기 또는 내보내기를 단계별로 구성하고, 필드를 매핑하고, 데이터를 조정하고, 오류를 처리합니다.
* [가져오기 예](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-operations-samples){target="_blank"}(Campaign v8 설명서): 수신자 목록을 가져오고, 새 레코드를 추가하고, 데이터를 업데이트하고, 삽입하고, 보강하는 일반적인 예입니다.
* [작업 실행 모니터링](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/monitoring-jobs-execution){target="_blank"}(Campaign v8 설명서): 가져오기 및 내보내기 작업을 추적하고, 해당 로그와 거부를 읽고, 해당 상태를 이해합니다.
* [파일 압축 및 암호화](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"}(Campaign v8 설명서): 내보낸 파일을 압축하고 암호화하며 가져온 파일의 압축을 풀고 암호를 해독합니다.
* [SFTP 서버 모범 사례](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"}(Campaign v8 설명서): SFTP 서버를 안전하게 사용하고 연결 문제를 해결합니다.
* [가져오기 및 내보내기 모범 사례](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/import-export-best-practices){target="_blank"}(Campaign v8 설명서): 데이터의 일관성을 유지하고 일반적인 오류를 방지합니다.

## 온-프레미스 및 하이브리드 배포용 {#on-premise-hybrid}

### 압축 및 암호화 유틸리티 설치 {#install-utilities}

Adobe Campaign 설치가 온프레미스에 있는 경우 사용할 유틸리티(예: GPG 또는 GZIP)와 애플리케이션 서버에 필요한 키(암호화 키)를 설치합니다. 그런 다음 [파일 압축 및 암호화](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/compress-encrypt-files){target="_blank"}에 설명된 단계를 따릅니다(Campaign v8 설명서).

### 전처리 명령 구성 {#preprocessing-commands}

하이브리드 배포로 작업하는 경우 서버 구성 파일(serverConf.xml)에서 직접 파일의 압축을 풀거나 암호를 해독하는 데 사용되는 전처리 명령을 구성할 수 있습니다. [서버 구성 파일에서 전처리 명령을 구성하는 방법에 대해 알아봅니다](../../installation/using/the-server-configuration-file.md#preprocesscommand).

### Campaign 컨트롤 패널 요구 사항 {#control-panel}

GPG 키를 관리하거나 Campaign 컨트롤 패널을 사용하여 SFTP 서버 저장소를 모니터링하려면 인스턴스를 [최신 GA 빌드](../../rn/using/rn-overview.md)(으)로 업그레이드해야 합니다. [이 섹션](../../platform/using/launching-adobe-campaign.md#getting-your-campaign-version)에서 사용 중인 버전을 확인하는 방법을 알아봅니다.

Campaign 컨트롤 패널에서 생성된 키가 있는 파일의 암호를 해독하려면 인스턴스가 AWS에서도 호스팅되어야 합니다. 인스턴스가 AWS에서 호스팅되는지 확인하려면 [이 페이지](https://experienceleague.adobe.com/docs/control-panel/using/faq.html?lang=ko){target="_blank"}에 설명된 단계를 수행합니다.

### &quot;호스트 이름을 확인할 수 없습니다&quot; 오류 문제 해결 {#resolve-host-name}

파일이 &quot;호스트 이름을 확인할 수 없습니다&quot; 오류와 함께 실패하면 세션 로그 및 허용 목록에 추가하다 전송 확인은 [SFTP 서버 모범 사례](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/data/import-export/sftp-server-usage){target="_blank"}에 설명되어 있습니다(Campaign v8 설명서). 또한 Adobe Campaign 서버에 액세스할 수 있는 경우 다음을 확인하십시오.

1. 서버 이름이 로컬 DNS 서버에 추가되었는지 확인합니다.
1. 그렇다면 Adobe Campaign 서버에서 다음 명령을 실행하여 IP 주소를 가져옵니다.

   `nslookup <server domain name>`

   FTP 서버가 작동하며 Adobe Campaign 애플리케이션 서버에서 연결할 수 있는지 확인합니다.

1. Adobe Campaign 서버에서 SFTP 서버로 tracert 및 telnet 명령을 실행하여 연결 문제가 있는지 확인합니다.
