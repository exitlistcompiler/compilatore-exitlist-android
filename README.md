# ExitList per Android

**[Scarica l’APK per Android](https://github.com/exitlistcompiler/compilatore-exitlist-android/releases/latest/download/CompilatoreExitList-Android.apk)** · [Versione e note](https://github.com/exitlistcompiler/compilatore-exitlist-android/releases/latest) · [SHA-256](https://github.com/exitlistcompiler/compilatore-exitlist-android/releases/latest/download/CompilatoreExitList-Android.apk.sha256)

ExitList crea, modifica e controlla i Lookbook sul telefono. I modelli OCR sono già nel pacchetto. Dopo il download puoi lavorare in modalità aereo, anche al primo avvio. Il PC può rimanere spento.

## Installazione

Il pacchetto richiede Android 7.0 o successivo e un componente Android System WebView aggiornato. Include le architetture ARM e x86 a 32 e 64 bit. I file Excel con molte foto possono richiedere molta memoria.

Apri il file APK sul dispositivo. Se hai già ExitList, scegli **Aggiorna** senza disinstallare. Sui telefoni gestiti dall’azienda l’installazione potrebbe richiedere l’intervento del reparto IT.

## Primo utilizzo

1. Con **Importa** scegli una lista Excel `.xlsx` già presente sul telefono. Per iniziare da zero puoi usare la lista vuota oppure crearne una dal menu in alto.
2. In **Catalogo** carica la Gestione linea o l’offerta in formato `.xlsx` o `.xlsm`. Per controllare una lista già compilata usa **Controlla codici della lista**.
3. Apri un look e tocca **Scatta/aggiungi codice**. Scegli **Scatta un codice** per la lettura immediata oppure **Scatta più codici** per fotografare un cartellino alla volta e inserire tutta la serie alla fine. Puoi anche selezionare più foto dalla galleria. Gli articoli della serie sono ordinati per categoria.
4. Con **Foto look** scegli l’immagine del look. Al primo scatto consenti l’accesso alla fotocamera. La galleria funziona anche senza questo permesso.
5. Tocca un articolo per vedere la foto e confrontare le letture. Se hai controllato il codice, usa **Codice verificato? Salva.** Per aggiungere un articolo a mano tocca **Aggiungi**, digita l’MPC e conferma con **Inserisci codice verificato**. Il codice apparirà in bianco con la nota di verifica manuale. Il catalogo resta invariato.
6. Scegli **Esporta → Esporta Excel** per salvare la copia da consegnare. I fogli INPUT_BOT e SETTINGS restano nella copia di lavoro. Puoi ricaricare il file esportato nel compilatore.

## Aggiornare le foto e rinominare i look

Nella galleria, sotto la ricerca, tocca **Aggiorna** per ricaricare le foto della lista aperta.

Tocca **Rinomina tutti** e conferma per assegnare i nomi `LOOK_1`, `LOOK_2`, `LOOK_3` e così via nell’ordine attuale. Il comando sostituisce anche i nomi personalizzati e include i look vuoti e quelli esclusi dalla ricerca. Le foto e gli articoli rimangono al loro posto. Con **Indietro** puoi ripristinare tutti i titoli precedenti in un solo passaggio.

## Più consegne della stessa linea

Carica i file con nomi diversi da **Catalogo**, in qualsiasi ordine. Il controllo cerca il codice completo, incluso il colore, in tutte le gestioni e offerte della stessa stagione e linea. I doppioni contano una volta sola nel totale. Per aggiornare una consegna, usa lo stesso nome del file precedente.

Per aggiornare le segnalazioni sulla lista aperta, premi **Controlla codici della lista**. Se i file sono già stati caricati, puoi ripetere il controllo direttamente.

## Gestire le fonti e confermare i verdi

In **Catalogo** trovi tutti i file in uso. Tocca il cestino accanto a una gestione o offerta e conferma per rimuoverla. L’originale e le liste restano sul dispositivo. Anche le aggiunte manuali legate a quella fonte vengono disattivate. Puoi annullare con **Indietro**.

Dopo una modifica al catalogo ripeti **Controlla codici della lista**. Un MPC giallo da OCR passa al verde chiaro se ha una struttura valida e coincide esattamente con una variante dei file caricati. Toccalo per confrontare foto e letture.

Usa **Conferma i verdi del look** nel look aperto oppure **Conferma i verdi della lista** in **Catalogo** o **Strumenti**. Solo i verdi diventano bianchi e risultano verificati manualmente. Le letture restano nelle note.

## Esportare le foto dei look

Apri la lista e tocca **Esporta → Esporta foto in Galleria**. Ogni volta viene creato un nuovo album con il nome della lista, la data e l’ora. Il nome di ciascun file inizia con la posizione del look. Se la tua galleria ordina le foto per data, scegli l’ordine per nome per seguire la sequenza del Lookbook.

L’app esclude i segnaposto **NEW LOOK** e le foto dei cartellini. Su Android 7–9 può chiedere il permesso di scrittura al momento dell’esportazione. L’esportazione funziona offline. Se il telefono esegue il backup della Galleria, anche questo album potrebbe essere sincronizzato.

## Bolla e selezione multipla

Tocca il segnalibro accanto a un articolo per conservarlo nella bolla. Puoi trascinare la bolla o lanciarla con il dito. Rimane in sovraimpressione anche cambiando lista. Toccala per vedere descrizioni e codici. Il cestino accanto a un codice lo toglie solo dalla bolla.

- **Dentro un look**, tocca un codice nella bolla per inserirlo subito.
- **Nel Lookbook**, tocca un codice nella bolla, seleziona uno o più look e premi **Inserisci**. Puoi cercare altri look senza perdere la selezione. Gli articoli vengono ordinati per categoria.
- **Seleziona** più articoli e usa **Copia** per incollarli insieme da **Incolla** in un altro look o in un’altra lista. La copia rimane negli appunti interni per la sessione. Con **Bolla** salvi invece i codici anche per le aperture successive.
- Nel Lookbook usa **Seleziona** e **Copia** per duplicare i look in fondo alla lista, foto e articoli compresi. I look mantengono il loro ordine. Lascia almeno un look nella lista.
- Con **Elimina** controlli e confermi gli elementi da rimuovere. Da **Strumenti** puoi annullare con **Indietro** e ripristinare con **Ripeti**. Per riordinare a mano, esci dalla selezione, tieni premuto e trascina.

Il caricamento ripristina le tendine **CATEGORY** delle righe vuote e compilate. Il foglio Param contiene le categorie e il totale dei look. Se la colonna B è libera o contiene i contatori, mostra anche il numero di capi per categoria. Nelle liste nuove puoi visualizzare Param con il comando **Scopri** di Excel.

## Dove sono i dati

Le modifiche e la bolla vengono salvate nella memoria privata dell’app. Esporta i file che vuoi conservare prima di cancellare i dati o disinstallare. Il file Excel esportato contiene il Lookbook. La bolla, il catalogo, l’archivio fotografico e la cronologia rimangono sul telefono.

Ogni telefono lavora sulla propria copia. Le modifiche non si sincronizzano automaticamente tra dispositivi. Per aggiornare l’app, usa il link sopra e installa la nuova versione mantenendo quella esistente.

[Versione separata per Windows](https://github.com/exitlistcompiler/compilatore-exitlist-download/releases/latest)
