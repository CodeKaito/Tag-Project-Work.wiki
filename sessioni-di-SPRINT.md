# Prima SPRINT del 2106
Controllare su MQTT il peso effettivo dei dati.

Effettuare Ipotesi, quanti messaggi per macchina.

Ipotizzare nuovi controlli, nuovi codici di errore.

## Utilizzare App Engine all'interno di Compute Engine
Collegando un'istanza di Compute Engine all'applicazione App Engine. È possibile utilizzare Compute Engine per eseguire altre parti dell'infrastruttura o del carico di lavoro, mentre l'applicazione principale viene eseguita su App Engine. La combinazione offre le seguenti caratteristiche:  bilanciamento del carico e scalabilità automatica di App Engine con la flessibilità e il controllo di Compute Engine per altre componenti del sistema.

### Passaggi:
1. Configurazione del repository GitHub di un'app python di controllo e monitoraggio sensori.

2. Creazione di progetto GCP.

3. Collegamento del repository GitHub a Cloud Source Repositories.

4. Configurazione di un'applicazione App Engine.

5. Configurazione di un'istanza di Compute Engine.

6. Collegamento dell'istanza di Compute Engine all'applicazione App Engine.

7. Configurazione del servizio MQTT sul dispositivo o sull'istanza di Compute Engine per inviare i dati a Cloud Pub/Sub.

8. Crea l'argomento di Cloud Pub/Sub nel tuo progetto GCP.

9. Configurazione di un abbonamento per l'argomento di Cloud Pub/Sub. 

10. L'abbonamento specifica l'App Engine che riceverà i messaggi MQTT dal Python.

11. Nell'applicazione App Engine: creazione API o endpoint che riceva i messaggi MQTT provenienti da Cloud Pub/Sub. (Flask o Express)

12. Decodifica i dati binari, numerici o di stringa nel formato corretto e utilizzarli nell'applicazione.

13. Rilevazioni di errori o eccezioni che possono verificarsi durante l'elaborazione dei messaggi MQTT.

14. Rilevazioni di errori durante la comunicazione tra l'istanza di Compute Engine e l'applicazione App Engine.

15. Implementazione di clausole di sicurezza come l'autenticazione e l'autorizzazione per garantire che solo i messaggi validi vengano accettati dall'istanza di Compute Engine e elaborati dall'applicazione App Engine.
