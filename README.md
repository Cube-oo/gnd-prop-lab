# GND Prop Lab 1.0

**Laboratorio web per confrontare e riprogettare eliche da drone FPV racing.** Scegli due eliche, imposta il tuo quad e confronta la risposta al gas, la ripresa, la velocità in curva e la punta sul rettilineo.

L'applicazione funziona in un browser moderno. Interfaccia in italiano, inglese e cinese semplificato. Accesso tramite password condivisa.

## Novità della versione 1.0

- **GND Global** comprende la 5×3,7×3, la GND e i modelli aggiunti dal responsabile del sito. Il filtro del database permette di separarli dai profili personali.
- **Personale** conserva nel browser il file di origine, la mesh di calcolo e i profili importati. Puoi indicare produttore e revisione. Cerca per nome, marca o revisione.
- **Modello 3D / STP** apre anche le nuove importazioni. Modifica passo, corda e sezioni, confronta le viste e salva una variante. Il comando Sorgente recupera il file originale. I pulsanti STP e STL nel visualizzatore esportano la revisione.
- **Redesign** mantiene la ricerca automatica degli obiettivi sulla GND. Per gli altri modelli usa le regolazioni manuali nel visualizzatore 3D.

## Importare e conservare un prototipo

1. Apri **Database → Scegli file**. Usa una tripala simmetrica chiusa, Ø 80–180 mm, asse X, Y o Z, millimetri, STEP/STP o STL fino a 40 MB. Il valore iniziale della densità è 1,20 g/cm³.
2. Verifica massa, inerzia e pitch al 75% del raggio. Assegna nome, produttore e revisione, poi premi **Salva profilo**.
3. Scegli **Usa A** o **Usa B** e passa a **Confronta A / B**. Per riaprire una revisione come nuovo modello preferisci STL binario. Lo STEP triangolato può superare il limite di importazione.
4. Prima di ogni aggiornamento usa **Backup JSON**. Conserva il file in privato e usa **Ripristina JSON** nella nuova pagina. I backup 0.9 recuperano le misure. Reimporta il CAD per avere il 3D dei vecchi profili.

Le mesh dense possono richiedere diversi secondi e molta memoria. Usa una sola scheda di lavoro e premi Blocca prima di uscire. L'archivio IndexedDB è locale e cifrato. La cancellazione dei dati del browser o la fine della navigazione privata possono eliminarlo. Il backup personale comprende i file originali delle nuove importazioni. Il catalogo JSON contiene le geometrie selezionate in chiaro e serve solo per preparare una nuova edizione. Non pubblicare i JSON.

## Prima prova

1. Apri il sito e inserisci la password ricevuta dal responsabile del progetto.
2. In **Confronto** seleziona la 5×3,7×3 come A e la GND come B. Imposta massa, motori e batteria.
3. In **Galleria del vento** prova 19.200 RPM e 10 m/s. Imposta le condizioni in **Clima** usando la pressione locale della pista.
4. In **Pressioni** sposta la sonda dal 75% al 95% del raggio e osserva come cambia il carico verso la punta.
5. In **Analisi** passa da pari giri a pari spinta. Confronta la potenza richiesta per ottenere la stessa spinta.
6. In **Risultati** leggi cosa potresti percepire in volo. Apri i pannelli finali per consultare i valori e il metodo di calcolo.

## Funzioni

| Area | Cosa puoi fare |
| --- | --- |
| Confronto e simulatore | Valutare accelerazione, risposta del rotore, velocità e spinta statica |
| Galleria del vento | Variare giri, velocità dell'aria, temperatura, umidità e pressione |
| Pressioni e analisi | Ispezionare 80 fasce radiali, perdite in punta, circolazione, flessione e torsione stimate |
| Geometria e database | Importare STEP, STP e STL in millimetri, salvare profili, esportare e ripristinare il database |
| Redesign | Creare varianti delle basi integrate e dei modelli importati, visualizzarle in 3D ed esportare STEP a facce triangolari |
| Risultati | Leggere un confronto dinamico in linguaggio da pilota ed esportare i dati CSV |

## Interpretazione

Le stime usano un modello aerodinamico semplificato con polare ipotizzata. I colori indicano la differenza di pressione media lungo la corda. Il flusso animato è illustrativo. Le previsioni richiedono riscontri al banco e in volo. I risultati non certificano la resistenza delle pale né un limite di giri sicuro.

## Accesso e dati

Il browser decifra localmente l'applicazione e i modelli integrati con AES-256-GCM. La chiave deriva dalla password tramite PBKDF2-HMAC-SHA256 con 1.000.000 di iterazioni. Il file cifrato è scaricabile e consente tentativi di password offline. Chi possiede la password può copiare i contenuti. Non sono previsti account individuali.

Le impostazioni e il database locale dipendono da dispositivo, browser e versione cifrata. Usa **Database** per fare un backup prima di cambiare versione. I file esportati sono in chiaro. Premi **Blocca** quando hai finito.

## GitHub Pages

Il sito è statico e non richiede una build. Il file di ingresso è `index.html`. Pubblica la radice del ramo `main` tramite [GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site). Usa HTTPS e un browser aggiornato con Web Crypto e DecompressionStream.

## Licenze

Il progetto include la licenza GNU GPL v3 e le note delle dipendenze in `licenses/`. Dopo lo sblocco, **Licenze e sorgente** consente di consultare il codice dell'applicazione. Il lettore CAD usa [occt-import-js](https://github.com/kovacsv/occt-import-js) 0.0.23 e Open CASCADE.
