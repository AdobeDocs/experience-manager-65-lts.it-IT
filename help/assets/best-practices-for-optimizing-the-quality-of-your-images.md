---
title: Best practice per ottimizzare la qualità delle immagini in Dynamic Media
description: Scopri le best practice per ottimizzare la qualità delle immagini in Dynamic Media
contentOwner: Rick Brough
products: SG_EXPERIENCEMANAGER/6.5/ASSETS
topic-tags: dynamic-media
content-type: reference
feature: Asset Management
role: User, Admin
solution: Experience Manager, Experience Manager Assets
exl-id: 30038003-e307-46d1-b5f9-624d98a672a7
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
  - id: d09181b5-a36a-43de-ba01-36641440bc43
    internal-label: Experience Manager Assets
feature_v2:
  - id: 7d2b2ec8-499c-5434-9ffd-9218cd71f683
    internal-label: Asset Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 65d084d16fde8600a9561cd94c84c8a78d9b4258
workflow-type: tm+mt
source-wordcount: '1451'
ht-degree: 5%
---
# Best practice per ottimizzare la qualità delle immagini in Dynamic Media {#best-practices-for-optimizing-the-quality-of-your-images}

L&#39;ottimizzazione della qualità delle immagini può richiedere molto tempo, poiché molti fattori contribuiscono al rendering di risultati accettabili. Il risultato è in parte soggettivo perché gli individui percepiscono la qualità dell&#39;immagine in modo diverso. I test strutturati sono essenziali.

Adobe Experience Manager include più di 100 comandi di consegna delle immagini Dynamic Media per ottimizzare le immagini e i risultati del rendering. Le seguenti linee guida possono essere utili per semplificare il processo e ottenere rapidamente buoni risultati utilizzando alcuni comandi essenziali e best practice.

## Best practice per il formato immagine (`&fmt=`) {#best-practices-for-image-format-fmt}

* JPG o PNG sono la scelta migliore per fornire immagini di buona qualità e con dimensioni e peso gestibili.
* Se nell’URL non viene fornito alcun comando di formato, per impostazione predefinita la consegna delle immagini Dynamic Media viene impostata su JPG.
* JPG comprime in un rapporto di 10:1 e in genere produce file di immagine di dimensioni inferiori. Il PNG si comprime con un rapporto di circa 2:1, tranne che a volte quando le immagini hanno sfondi bianchi. In genere, tuttavia, le dimensioni dei file PNG sono maggiori di quelle di un JPEG.
* JPG utilizza la compressione con perdita di dati, il che significa che gli elementi dell&#39;immagine (pixel) vengono eliminati durante la compressione. Il PNG utilizza invece una compressione senza perdita di dati.
* JPG comprime spesso le immagini fotografiche con una maggiore fedeltà rispetto alle immagini sintetiche, con bordi nitidi e contrasto.
* Se le immagini contengono trasparenza, utilizzare PNG in quanto JPG non supporta tale funzionalità.

Come best practice per il formato immagine, iniziare con l&#39;impostazione più comune `&fmt=JPG`.

## Best practice per le dimensioni delle immagini {#best-practices-for-image-size}

La riduzione dinamica delle dimensioni delle immagini è una delle attività più comuni. Implica di specificare le dimensioni e, facoltativamente, la modalità di downsampling da utilizzare per ridimensionare l’immagine.

* Per ridimensionare l&#39;immagine, utilizzare `&wid=<value>` e `&hei=<value>`. Questi parametri impostano automaticamente la larghezza dell&#39;immagine in base alle proporzioni.
* Utilizzare `&resMode=<value>` per controllare l&#39;algoritmo utilizzato per il downsampling. Inizia con `&resMode=sharp2`. Questo valore offre la migliore qualità dell&#39;immagine. L&#39;utilizzo del downsampling `value=bilin` è più veloce, ma spesso genera artefatti di alias.

Come best practice per il dimensionamento delle immagini, utilizza `&wid=<value>&hei=<value>&resMode=sharp2`. `&hei=<value>&resMode=sharp2`

## Procedure consigliate per la nitidezza delle immagini {#best-practices-for-image-sharpening}

La nitidezza delle immagini è l’aspetto più complesso del controllo delle immagini sul sito web e in cui si verificano molti problemi. Per ulteriori informazioni sul funzionamento della nitidezza e della maschera di contrasto in Experience Manager, consulta le seguenti risorse utili:

White paper sulle best practice [Immagini più nitide in Adobe Dynamic Media Classic](/help/assets/assets/sharpening_images.pdf) applicabile anche ad Experience Manager.

<!--
To be reviewed and updated: Broken link.
See also [Sharpening an image with unsharp mask](https://helpx.adobe.com/photoshop/atv/cs6-tutorials/sharpening-an-image-with-unsharp-mask.html).
-->

Con Experience Manager, puoi rendere più nitide le immagini durante l’acquisizione, la distribuzione o entrambe. In genere, tuttavia, è consigliabile rendere più nitide le immagini utilizzando un solo metodo, non entrambi. In genere, la nitidezza delle immagini alla consegna tramite un URL fornisce i risultati migliori.

Esistono due metodi per la nitidezza delle immagini:

* Nitidezza semplice utilizzando `&op_sharpen`. Applica la nitidezza di base alla visualizzazione finale dell&#39;immagine dopo il ridimensionamento dinamico. Tuttavia, questo metodo non è configurabile dall’utente. Utilizzare &amp;op_sharpen solo se necessario.
* Maschera di contrasto con `&op_USM`. Applica la funzione Maschera definizione dettagli, un filtro per la nitidezza conforme agli standard di settore. Aumenta la nitidezza delle immagini con una maschera di contrasto seguendo le linee guida riportate di seguito. Il mascheramento di contrasto consente di controllare i tre parametri seguenti:

  * `&op_sharpen=amount,radius,threshold`

    * **[!UICONTROL *importo *]**(0-5, intensità dell&#39;effetto).
    * **[!UICONTROL *raggio *]**(0-250, larghezza delle &quot;linee di nitidezza&quot; disegnate attorno all&#39;oggetto nitidezza, misurata in pixel).

    I parametri `radius` e `amount` hanno effetti opposti. È possibile compensare la riduzione di `radius` aumentando `amount`. Raggio consente un controllo più preciso, poiché un valore inferiore agisce solo sui pixel del bordo, mentre un valore più elevato agisce su una banda di pixel più ampia.

    * **[!UICONTROL *soglia *]**(0-255, sensibilità dell&#39;effetto).

          Questo parametro determina la differenza tra i pixel da rendere più nitidi rispetto all’area circostante, prima che vengano considerati pixel del bordo e che il filtro li renda più nitidi. Il parametro **[!UICONTROL soglia]** consente di evitare l’eccessiva nitidezza delle aree con colori simili, ad esempio i toni della pelle. Ad esempio, con un valore di soglia pari a 12 vengono ignorate le variazioni lievi di luminosità nell’incarnato per evitare di aggiungere “disturbo”, mentre viene aumentato il contrasto lungo i bordi delle aree dove è più presente, ad esempio tra ciglia e pelle.
      
      Per ulteriori informazioni sull’impostazione di questi tre parametri, comprese le best practice da utilizzare con il filtro, consulta le risorse seguenti:

      Argomento della Guida di Experience Manager sulla nitidezza di un’immagine.

      White paper sulle best practice [Immagini più nitide in Adobe Dynamic Media Classic](/help/assets/assets/sharpening_images.pdf).

    * Experience Manager consente inoltre di controllare un quarto parametro: monocromatico (0,1). Questo parametro determina se la maschera di contrasto viene applicata separatamente a ogni componente di colore utilizzando il valore 0 oppure alla luminosità/intensità dell&#39;immagine utilizzando il valore 1.

Come best practice, inizia con il parametro del raggio della maschera di contrasto. Le impostazioni del raggio che potete iniziare sono le seguenti:

* **[!UICONTROL Sito Web]** - 0,2-0,3 pixel
* **[!UICONTROL Stampa fotografica (250-300 ppi)]** - 0,3-0,5 pixel
* **[!UICONTROL Stampa offset (266-300 ppi)]** - 0,7-1,0 pixel
* **[!UICONTROL Stampa su tela (150 ppi)]** - 1,5-2,0 pixel

Aumentare gradualmente l&#39;importo da 1,75 a 4. Se la nitidezza non è ancora il risultato desiderato, aumentate il raggio di un incremento decimale e impostate nuovamente la quantità da 1,75 a 4. Ripetere l&#39;operazione in base alle esigenze.

Lascia il parametro monocromatico impostato su 0.

### Best practice per la compressione JPEG (`&qlt=`) {#best-practices-for-jpeg-compression-qlt}

* Questo parametro controlla la qualità della codifica JPG. Un valore più alto indica un&#39;immagine di qualità superiore ma con dimensioni di file maggiori; in alternativa, un valore più basso indica un&#39;immagine di qualità inferiore ma con dimensioni di file inferiori. L&#39;intervallo per questo parametro è 0-100.
* Per ottimizzare la qualità, non impostate il valore del parametro su 100. La differenza tra un&#39;impostazione di 90 o 95 e 100 è quasi impercettibile, ma 100 aumenta inutilmente le dimensioni del file di immagine. Pertanto, per ottimizzare la qualità, ma evitare che i file di immagine diventino troppo grandi, impostare il valore `qlt=` su 90 o 95.
* Per ottimizzare un file immagine di dimensioni ridotte mantenendo tuttavia la qualità a un livello accettabile, impostare il valore `qlt=` su 80. Valori inferiori a 70-75 causano un significativo deterioramento della qualità dell&#39;immagine.
* Come best practice, impostare il valore `qlt=` su 85.
* Utilizzo del flag chroma con `qlt=`.

  * Per il parametro `qlt=` è disponibile una seconda impostazione che consente di attivare il downsampling della cromaticità di RGB utilizzando il valore `,1` o di disattivare utilizzando il valore `,0`.
  * Iniziare con il downsampling della cromaticità RGB disattivato (`,0`). Questa impostazione di solito produce una migliore qualità dell&#39;immagine, specialmente per le immagini sintetiche con molti bordi nitidi e contrasto.

Come best practice per la compressione di JPG, utilizza `&qlt=85,0`.

## Best practice per il dimensionamento di JPEG (`&jpegSize=`) {#best-practices-for-jpeg-sizing-jpegsize}

jpegSize è un parametro utile. Utilizzala per garantire che un’immagine non superi una determinata dimensione. Questo parametro è destinato alla consegna a dispositivi con memoria limitata.

* Questo parametro è impostato in kilobyte (`jpegSize=&lt;size_in_kilobytes&gt;`). Definisce la dimensione massima consentita per la consegna delle immagini.
* L&#39;utilizzo di `&jpegSize=` interagisce con il parametro di compressione di JPG `&qlt=`. Se la risposta di JPG con il parametro di compressione di JPG specificato (`&qlt=`) non supera il valore jpegSize, l&#39;immagine viene restituita con `&qlt=` come definito. In caso contrario, `&qlt=` viene gradualmente ridotto fino a quando l&#39;immagine non rientra nelle dimensioni massime consentite o fino a quando il sistema non determina che non può rientrare e restituisce un errore.

Come best practice, impostare `&jpegSize=` e aggiungere il parametro `&qlt=` se si consegnano immagini JPG a dispositivi con memoria limitata.

## Riepilogo delle best practice {#best-practices-summary}

Come best practice, per ottenere una qualità immagine elevata e dimensioni file ridotte, inizia con la seguente combinazione di parametri:

`fmt=jpg&qlt=85,0&resMode=sharp2&op_usm=1.75,0.3,2,0`

Nella maggior parte dei casi, questa combinazione di impostazioni produce risultati eccellenti.

Se l&#39;immagine richiede un&#39;ulteriore ottimizzazione, regolare gradualmente i parametri di nitidezza (maschera di contrasto) iniziando con un raggio impostato su 0.2 o 0.3. Quindi, aumenta gradualmente l’importo da 1,75 a un massimo di 4 (equivalente al 400% in Adobe Photoshop). Verificare che sia stato raggiunto il risultato desiderato.

Se i risultati della nitidezza non sono ancora soddisfacenti, aumentare il raggio con incrementi decimali. Per ogni incremento decimale, riavvia il valore a 1,75 e aumentalo gradualmente a 4. Ripetere questa procedura fino a ottenere il risultato desiderato. Anche se i valori di cui sopra sono un approccio convalidato da studi creativi, puoi iniziare con altri valori e seguire altri approcci. Se i risultati sono soddisfacenti o meno è una questione soggettiva; pertanto, è necessario un test strutturato.

Durante la sperimentazione, i seguenti suggerimenti generali possono essere utili per ottimizzare ulteriormente il flusso di lavoro:

* Testa diversi parametri in tempo reale, direttamente utilizzando un URL.
* Come best practice, ricorda che puoi raggruppare i comandi Dynamic Media Image Server in un predefinito per immagini. Un predefinito immagine è un set di macro di comandi URL con nomi di predefiniti personalizzati come `$thumb_low$` e `&product_high$`. Il nome del predefinito personalizzato in un percorso URL chiama questi predefiniti. Questa funzionalità consente di gestire i comandi e le impostazioni di qualità per diversi pattern di utilizzo delle immagini sul sito web e di ridurre la lunghezza complessiva degli URL.
* Experience Manager offre anche metodi più avanzati per regolare la qualità delle immagini, ad esempio applicare la nitidezza all’acquisizione. Per i casi d&#39;uso avanzati in cui sono disponibili opzioni per ottimizzare i risultati del rendering, [Adobe Professional Services](https://business.adobe.com/it/customers/consulting-services/main.html) può aiutarti con insight personalizzato e best practice.
