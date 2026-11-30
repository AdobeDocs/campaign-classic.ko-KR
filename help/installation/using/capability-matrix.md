---
product: campaign
title: Campaign On-Premise, 하이브리드 및 호스팅 기능 매트릭스
description: 호스팅 배포와 온-프레미스 배포 간의 주요 차이점 알아보기
feature: Installation, Architecture
exl-id: a2c425a8-9bde-4259-9140-5ada5397ed5f
TQID: 'https://experienceleague.adobe.com/kHWVPyk02eyH47xBzGgik3fq6BSHGKpDXPMrEuVaYM8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: fd6e6e36-54e4-4f1a-96fc-1a750e400d50
    internal-label: Campaign Classic v7
feature_v2:
  - id: bae31391-3416-5fbd-bc4b-2cdcae2922db
    internal-label: Architecture
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e656c701-3899-4db3-989c-de0980ddfffa
    internal-label: Installation
source-git-commit: 62ea0fc1f8ee3e06d1edb6b6f5fc412e6120a4fc
workflow-type: tm+mt
source-wordcount: '337'
ht-degree: 37%
---
# 모델별 기능 매트릭스{#capability-matrix-per-model}



Adobe Campaign Classic에는 모듈 및 옵션 세트가 포함되어 있습니다. 이러한 모듈의 사용 가능 여부 및 사용은 설치 배포 유형에 따라 달라질 수 있습니다. 이 문서에서는 완전 호스팅(Managed Services)과 온프레미스 배포 간의 특정 기능에 대한 주요 차이점에 대한 몇 가지 세부 정보를 공유합니다.

이 페이지에는 호스팅(Managed Services)과 온프레미스 배포 간의 주요 차이점이 표시됩니다. 하이브리드 배포 특성은 Adobe에서 호스팅하고 사용자 프레미스에서 호스팅하는 요소에 따라 다릅니다.

다른 호스팅 모델은 [이 섹션](../../installation/using/hosting-models.md)에 도입되었습니다.

## 배포 모델별 가용성 {#capability-matrix}

| 기능 | 호스트됨 | 하이브리드 | 온프레미스 | 세부 정보 |
|-----------------------------------------------|------------------|-----------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Campaign 서버 구성 | 온디맨드 | 사용 가능 | 사용 가능 | [자세히 알아보기](../../installation/using/the-server-configuration-file.md) |
| 이메일 BCC | 온디맨드 | 온디맨드 | 사용 가능 | [자세히 알아보기](../../installation/using/email-archiving.md) |
| 메시지 센터 실행 인스턴스 관리 | 온디맨드 | 온디맨드 | 사용 가능 | [자세히 알아보기](../../message-center/using/about-transactional-messaging.md) |
| 중간 소싱 플랫폼 관리 | 온디맨드 | 온디맨드 | 사용 가능 | [자세히 알아보기](../../installation/using/mid-sourcing-server.md) |
| Litmus를 통한 받은 편지함 렌더링 | 온디맨드 | 온디맨드 | 사용 가능 | [자세히 알아보기](../../delivery/using/inbox-rendering.md) |
| IMS와 통합(Adobe ID) | 온디맨드 | 온디맨드 | 온디맨드 | [자세히 알아보기](../../integrations/using/about-adobe-id.md) |
| 파일 전송을 위한 데이터 암호화/복호화 | 온디맨드 | 사용 가능 | 사용 가능 | [자세히 알아보기](../../platform/using/import-and-export-data.md) |
| 파일 압축/압축 해제 | 온디맨드 | 사용 가능 | 사용 가능 | [자세히 알아보기](../../platform/using/import-and-export-data.md) |
| 도메인 이름 위임 | 온디맨드 | 온디맨드 | 사용 불가 | [자세히 알아보기](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/setting-up-new-subdomain.html?lang=ko) |
| SpamAssassin 설치 | 온디맨드 | 사용 가능 | 사용 가능 | [자세히 보기](https://experienceleague.adobe.com/ko/docs/campaign/campaign-v8/send/deliverability-management/spamassassin){target="_blank"}(Campaign v8 설명서) |
| 게재 가능성 보고서 액세스 | 사용 가능 | 온디맨드 | 사용 가능 | [자세히 알아보기](../../delivery/using/about-delivery-monitoring.md#deliverability-monitoring) |
| LDAP 인증 구성 | 사용할 수 없음 | 사용 가능 | 사용 가능 | [자세히 알아보기](../../installation/using/connecting-through-ldap.md) |


## FDA(Federated Data Access){#fda}

Adobe Campaign은 하나 이상의 외부 데이터베이스에 저장된 정보를 처리하기 위해 **FDA(Federated Data Access**) 옵션을 제공합니다. Adobe Campaign 데이터의 구조를 변경하지 않고 외부 데이터에 액세스할 수 있습니다. [자세히 알아보기](../../installation/using/about-fda.md)

>[!CAUTION]
>
>호환되는 외부 데이터베이스 시스템은 호스팅 모델에 따라 다릅니다. 자세한 내용은 [Campaign 호환성 매트릭스](../../rn/using/compatibility-matrix.md)를 참조하세요.
>

**참조 항목**

* [호환성 매트릭스](../../rn/using/compatibility-matrix.md)
* [릴리스 정보](../../rn/using/latest-release.md)
* [Campaign Classic 업그레이드](../../rn/using/rn-overview.md)
* [사용되지 않거나 제거된 기능](../../rn/using/deprecated-features.md)
* [[!DNL Gold Standard] 릴리스](../../rn/using/rn-overview.md)
