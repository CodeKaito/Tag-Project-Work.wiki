Benvenuti nella wiki del progetto finale di Talent Garden DevOps:

## Documento di progetto

### Introduzione
Il progetto si propone di progettare e configurare un'architettura cloud su Google Cloud Platform (GCP) per il monitoraggio e il controllo in tempo reale di impianti industriali. L'obiettivo è consentire all'azienda produttrice di impianti di deumidificazione di monitorare i dati provenienti dalle schede dei loro impianti e inviare comandi per la gestione degli stessi da remoto. 

### Requisiti e Vincoli
- Progettare un'architettura scalabile ed efficiente che consenta la connessione delle schede dei dispositivi al gateway esterno, l'invio e la ricezione dei dati in cloud GCP.
- Garantire la sicurezza dei protocolli di comunicazione per proteggere i dati sensibili.
- Assicurare l'affidabilità delle connessioni per evitare interruzioni del servizio.
- Limitare i costi di servizio cloud a un massimo di € 0,50 per macchina all'anno.
- Ottimizzare la dimensione dei dati da inviare in cloud per ridurre la duplicazione e consentire un'interrogazione efficiente tramite API o query SQL.

### Architettura proposta
L'architettura proposta prevede l'utilizzo dei seguenti componenti e servizi GCP:

1. Gateway esterno: un dispositivo hardware o virtuale che funge da punto di raccolta dei dati provenienti dalle schede dei dispositivi industriali. Il gateway si connetterà ai dispositivi tramite protocollo MQTT per raccogliere i dati in tempo reale.

2. Google Cloud IoT Core: un servizio di Google Cloud Platform che consentirà la gestione e la connessione dei dispositivi IoT. Verranno configurati i dispositivi e i relativi registri per l'invio dei dati al cloud.

3. Google Pub/Sub: un servizio di messaggistica e streaming che permetterà la trasmissione dei dati dal gateway al cloud GCP. I dati verranno pubblicati su specifici topic nel formato desiderato (binario, numerico, stringa).

4. Google Cloud Storage: un servizio di archiviazione che verrà utilizzato per conservare i dati inviati dal gateway. Sarà possibile organizzare i dati in una struttura gerarchica per una facile interrogazione tramite API o query SQL.

5. Google Cloud Functions: servizio serverless che consente di eseguire del codice in risposta a eventi specifici. Saranno create funzioni che elaboreranno i dati ricevuti, applicheranno eventuali trasformazioni o calcoli e attiveranno meccanismi di allarme in tempo reale in caso di anomalie o condizioni critiche.

6. Google Cloud Monitoring e Google Cloud Logging: questi servizi permetteranno il monitoraggio in tempo reale dell'infrastruttura e dei dati ricevuti. Saranno configurate le metriche e gli avvisi per rilevare e segnalare eventuali problemi o situazioni critiche.

### Costi teorici di infrastruttura
Per calcolare i costi teorici di infrastruttura, verranno considerati i seguenti fattori:

1. Numero di macchine di deumidificazione: __X__ unità.
2. Frequenza di invio dei

 dati dalle schede dei dispositivi: __Y__ volte al minuto.
3. Dimensione media dei dati inviati da ogni dispositivo: __Z__ KB.

Attraverso l'utilizzo di un calcolatore dei costi di GCP, saranno stimati i costi associati all'utilizzo dei servizi necessari per l'infrastruttura proposta. Saranno considerate le tariffe applicate per l'elaborazione dei dati, il trasferimento dei dati, l'archiviazione e altri servizi utilizzati. Sarà importante tenere in considerazione le opzioni di tariffe e sconti disponibili per ottimizzare i costi.

## Template Terraform o altra soluzione di IaC
Il team di lavoro dell'architettura valuterà la soluzione più idonea per implementare l'infrastruttura proposta utilizzando Terraform o una soluzione di Infrastructure-as-Code (IaC) simile. Sarà creato un template Terraform che permetterà di definire l'intera infrastruttura necessaria, includendo la configurazione dei dispositivi, i servizi GCP e le connessioni tra di essi. Il template verrà versionato e documentato per consentire una gestione efficiente e riproducibile dell'infrastruttura.

## Codice sorgente degli script per simulare un impianto
Saranno scritti gli script necessari per simulare il funzionamento di un impianto di deumidificazione e inviare dati al gateway. Gli script saranno sviluppati utilizzando il linguaggio o gli strumenti più adatti alle esigenze del progetto, ad esempio Python con le librerie MQTT. Saranno considerate le specifiche di invio dei dati e la loro formattazione in base alle esigenze dell'architettura proposta.

## Screenshot del report di billing del progetto
Al termine dell'implementazione dell'infrastruttura su GCP, verrà generato uno screenshot del report di billing del progetto. Il report mostrerà i costi di infrastruttura reali associati all'utilizzo dei servizi GCP. Saranno identificate eventuali differenze rispetto al calcolo teorico dei costi e verranno mappate le azioni di miglioramento per ottimizzare i costi. Saranno considerate anche le eventuali opzioni di sconto o risparmio disponibili tramite l'utilizzo di risorse riservate o programmi di sconti di GCP.

Questi output saranno consegnati come parte del progetto, fornendo un quadro completo della progettazione, implementazione e costi associati all'architettura cloud per il monitoraggio e controllo di impianti industriali su GCP.
