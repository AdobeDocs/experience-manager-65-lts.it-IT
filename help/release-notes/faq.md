---
title: Domande frequenti (FAQ)
description: Domande frequenti su AEM 6.5 LTS.
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: d18c9dc3-fdcc-4558-b9b6-ecf1ce61048a
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 82ce00b2fc8e8cb0acef68aa1485e91e2936f018
workflow-type: tm+mt
source-wordcount: '547'
ht-degree: 60%
---
# Domande frequenti (FAQ) su AEM 6.5 LTS {#faq}

Questa pagina risponde ad alcune domande frequenti su AEM 6.5 LTS.

## Qual è lo scopo della versione AEM 6.5 LTS?

Adobe si impegna a garantire la sicurezza e la stabilità delle applicazioni che fornisce. Il supporto a lungo termine (LTS, Long-term Support) di AEM 6.5 costituisce la base per gli aggiornamenti futuri di AEM 6.5. In particolare, AEM 6.5 LTS include il supporto per Oracle Java 17 e Java 21 ed è il ramo AEM che riceve nuove funzionalità e innovazioni di AEM.

## Sono un cliente on-premise, cosa succede se non eseguo l’aggiornamento ad AEM 6.5 LTS?

AEM 6.5 LTS include importanti aggiornamenti di sicurezza e stabilità, tra cui il supporto per Oracle Java 17 e Java 21. È consigliabile che le organizzazioni pianifichino un aggiornamento a 6.5 LTS. Adobe continua a supportare AEM 6.5 fino al 28 febbraio 2027. Per ulteriori dettagli, consulta la [roadmap](https://experienceleague.adobe.com/it/docs/experience-manager-release-information/aem-release-updates/update-releases-roadmap#aem65).

## Se eseguo l’aggiornamento ad AEM 6.5 LTS, le mie personalizzazioni e integrazioni esistenti vengono influenzate?

Mentre AEM 6.5 LTS mira a mantenere la compatibilità con le versioni precedenti, alcune funzioni e artefatti precedenti sono stati rimossi.
È essenziale rivedere le [note sulla versione](/help/release-notes/release-notes.md#deprecated-and-removed-features) e utilizzare lo strumento [AEM Analyzer](/help/sites-deploying/aem-analyzer.md) per valutare l’impatto sulle personalizzazioni e sulle integrazioni.

## Come posso garantire una transizione corretta ad AEM 6.5 LTS?

Per garantire una transizione corretta, si consiglia di effettuare le seguenti operazioni:

* rivedere le [note sulla versione](/help/release-notes/release-notes.md) e la documentazione accuratamente.
* Utilizzare lo strumento [AEM Analyzer](/help/sites-deploying/aem-analyzer.md) per valutare la complessità dell’aggiornamento.
* Pianificare e assegnare tempo e risorse sufficienti per il processo di aggiornamento.
* Partecipare alle sessioni di supporto e abilitazione di Adobe per ottenere assistenza e guida.

## Cosa sono i Service Pack di AEM 6.5 LTS?

I Service Pack di AEM 6.5 LTS sono un aggiornamento cumulativo che include tutte le correzioni e i miglioramenti apportati a AEM 6.5 LTS dalla sua versione iniziale. Si consiglia di applicare il service pack più recente per garantire che l’istanza di AEM sia aggiornata con le funzioni e le patch di sicurezza più recenti.

## Al momento uso AEM 6.5, posso effettuare direttamente l’aggiornamento ai Service Pack di AEM 6.5 LTS senza effettuare l’aggiornamento alla versione GA di AEM 6.5 LTS?

Sì, puoi eseguire direttamente l’aggiornamento da AEM 6.5 a qualsiasi Service Pack di AEM 6.5 LTS. È consigliabile rivedere le [note sulla versione](/help/release-notes/release-notes.md) e la sezione [Aggiornamento a AEM 6.5 LTS](/help/sites-deploying/upgrade.md).

## Al momento uso AEM 6.5 LTS GA, devo apportare modifiche al codice per eseguire l’aggiornamento ai Service Pack di AEM 6.5 LTS?

No, non è necessario apportare alcuna modifica al codice per eseguire l’aggiornamento da AEM 6.5 LTS ai Service Pack di AEM 6.5 LTS. Tuttavia, è sempre consigliabile rivedere le [note sulla versione](/help/release-notes/release-notes.md) e testare le personalizzazioni e le integrazioni in un ambiente di staging prima di applicare il Service Pack all’istanza di produzione.

## Per creare una nuova configurazione di AEM 6.5 LTS, è possibile iniziare direttamente con AEM 6.5 LTS Service Pack?

Sì, è possibile impostare direttamente un nuovo Service Pack AEM 6.5 LTS senza configurare la build AEM 6.5 LTS GA. Per ulteriori informazioni, è consigliabile rivedere le [note sulla versione](/help/release-notes/release-notes.md) e la sezione [Installazione personalizzata indipendente](/help/sites-deploying/custom-standalone-install.md).
