# Voice AI con privacy by design: informativa IA obbligatoria, elaborazione in Europa e controllo granulare della conservazione

![Voice AI con privacy by design: informativa IA obbligatoria, elaborazione in Europa e controllo granulare della conservazione](header.png)

Quando un'azienda valuta agenti vocali IA per il supporto clienti, la gestione degli appuntamenti o l'accoglienza dei pazienti, la fluidità della conversazione conquista la demo — ma **sono la fiducia e la privacy a decidere se il sistema arriverà mai in produzione.**

Le interazioni vocali comportano rischi specifici rispetto alle chat testuali. Chi chiama parla con naturalezza, condivide spontaneamente dati personali e si aspetta di sapere se sta dialogando con una persona o con un sistema automatizzato. Allo stesso tempo, i team di sicurezza e privacy devono rispondere a domande precise prima di dare il via libera: *Dove viene elaborato l'audio in tempo reale? Possiamo disattivare il salvataggio delle trascrizioni? Come garantiamo che ogni chiamante riceva l'informativa IA senza affidarci a istruzioni nel prompt che potrebbero essere ignorate o sovrascritte?*

In **Orbitali**, i controlli di privacy non sono un'aggiunta tardiva relegata a una pagina legale. Sono integrati e applicati direttamente all'interno del runtime vocale in tempo reale. Ecco come Orbitali aiuta i team a progettare agenti vocali trasparenti e orientati alla privacy fin dalle fondamenta.

---

## 1. Informativa obbligatoria sull'identità IA con comportamento fail-closed

Affidarsi a una riga nel prompt di sistema come *«Ricorda sempre al chiamante che sei un'IA»* è fragile. Le istruzioni lunghe perdono efficacia, diversi membri del team modificano il saluto e un cambio imprevisto di conversazione può far saltare l'avviso iniziale.

In Orbitali, l'informativa sull'identità IA è gestita e imposta direttamente dal runtime su **ogni chiamata in entrata, chiamata in uscita e sessione vocale da browser**:

* **Erogata prima di ogni altra attività:** Ogni interazione si apre con una breve frase localizzata che identifica l'assistente come un'IA prima del saluto configurato o di qualsiasi attività sostanziale dell'agente.
* **Template approvati e grammatica naturale:** Puoi scegliere un template approvato per ciascun agente — incluse opzioni che inseriscono dinamicamente il nome dell'agente — mentre il runtime gestisce automaticamente la localizzazione e la coerenza grammaticale in base al profilo vocale selezionato.
* **Impossibile da disattivare o contraddire:** L'informativa non può essere lasciata vuota, sostituita con testo arbitrario né contraddetta dal testo del saluto personalizzato.
* **Sicurezza fail-closed:** Se l'informativa obbligatoria non può essere richiesta, generata o trasmessa, l'interazione si arresta in sicurezza invece di proseguire silenziosamente senza avvisare l'utente.
* **Prova minima di consegna, nessun contenuto del chiamante:** Per offrire evidenza verificabile senza creare nuovi rischi per i dati personali, Orbitali registra solo metadati minimi di consegna: identificativo e versione del template, lingua, canale, timestamp e stato dell'invio. Audio, trascrizioni e numeri di telefono non vengono mai inclusi nella prova dell'informativa.

Orbitali garantisce automaticamente questa informativa lato piattaforma, mantenendo un confine chiaro rispetto agli adempimenti del titolare: eventuali formule specifiche della tua azienda — come avvisi di registrazione della chiamata, informative privacy o comunicazioni di settore — vengono configurate separatamente per essere pronunciate subito dopo la frase obbligatoria.

---

## 2. Elaborazione esplicita in Europa per voce e conoscenza

Per le organizzazioni europee — e per le aziende internazionali che servono utenti in Europa — sapere esattamente *dove* vengono elaborati l'audio in tempo reale e gli embedding documentali è un requisito imprescindibile.

In Orbitali, le sessioni vocali in tempo reale, l'elaborazione dei modelli e gli embedding della knowledge base in produzione sono configurati esplicitamente per **operare in Europa**. Anziché instradare silenziosamente il traffico fuori regione in caso di configurazione mancante o non valida, il runtime adotta un approccio **fail-closed**, offrendo piena prevedibilità sui confini geografici in produzione.

---

## 3. Conservazione granulare e modalità zero-trascrizioni

Non tutti i flussi vocali devono conservare gli stessi dati operativi. Un servizio di assistenza SaaS può scegliere di mantenere trascrizioni e log per 30 giorni per risolvere anomalie tecniche, mentre uno studio medico, una compagnia assicurativa o un servizio finanziario possono richiedere la massima minimizzazione fin dal primo giorno.

Orbitali consente di configurare la conservazione in modo indipendente per ciascuna categoria di dati:

* **Metadati delle chiamate**
* **Trascrizioni delle conversazioni**
* **Log delle invocazioni degli strumenti**
* **Documenti e frammenti di knowledge base**
* **Metriche di utilizzo dei modelli**
* **Log di runtime dell'agente**

Quando il flusso richiede la minima impronta possibile, **puoi disattivare completamente il salvataggio delle trascrizioni e dei payload degli strumenti.** Le policy pianificate applicano automaticamente la cancellazione alla scadenza di ciascuna finestra temporale, mentre i log di runtime mascherano in automatico PII noti e segreti per ridurre il rischio di esposizioni accidentali durante il debug.

---

## 4. Confini architetturali netti per ridurre l'esposizione dei dati

I controlli di privacy nel runtime danno il meglio quando sono affiancati da un'architettura che evita alla radice di duplicare dati sensibili:

1. **Mantieni i dati dei clienti nel tuo backend:** Con gli agenti webhook di Orbitali, il tuo backend fornisce contesto dinamico per chiamata tramite `agent:assistant-request` ed esegue azioni transazionali tramite `agent:tool-call`, firmate con HMAC-SHA256 (`x-orbitali-signature`). Il tuo CRM, gestionale o sistema di prenotazioni resta l'unica fonte di verità.
2. **Riduci al minimo i payload degli strumenti:** Progetta i tuoi endpoint per restituire soltanto i campi JSON strutturati ed essenziali di cui l'agente ha bisogno per rispondere. Non restituire mai credenziali, token di accesso, dati di pagamento o dati personali superflui nelle risposte dei tool: tutto ciò che arriva al modello può essere pronunciato o registrato.
3. **Usa token effimeri per la voce nel browser:** Quando integri un agente vocale Orbitali in un'applicazione web, non esporre mai la tua API key di lungo periodo nel codice del browser. Fai generare al tuo backend una sessione temporanea tramite `POST /public/v1/agents/{agent_id}/realtime-sessions` e passa al client soltanto il `websocketUrl` effimero, che scade dopo 60 secondi.

---

## 5. Checklist pratica per la privacy prima del lancio

Prima di collegare un agente vocale a un numero telefonico attivo o a un'esperienza web, verifica cinque punti essenziali:

1. **Scegli il template di informativa corretto:** Seleziona un template approvato per l'identità IA nella lingua dell'agente e configura subito dopo eventuali avvisi di registrazione o privacy richiesti dal tuo settore.
2. **Imposta la conservazione per singola categoria:** Allinea i tempi di conservazione di metadati, trascrizioni, payload dei tool e log alla tua policy interna, disattivando trascrizioni o payload quando non servono.
3. **Firma e verifica ogni webhook:** Imposta un `serverSecret` robusto sugli agenti webhook e verifica `x-orbitali-signature` sul corpo grezzo della richiesta prima di eseguire qualsiasi operazione nel backend.
4. **Controlla input e output degli strumenti:** Rimuovi campi personali superflui sia dai prompt dinamici sia dalle risposte JSON affinché nella sessione vocale entri solo lo stretto necessario.
5. **Prevedi l'escalation umana e il consenso:** Assicurati che chi chiama possa parlare con un operatore quando necessario e verifica che eventuali promemoria o richiamate controllate in uscita dispongano di consenso valido e rispettino le fasce orarie locali.

---

## La fiducia è una funzionalità del runtime

I clienti non hanno problemi a parlare con un assistente vocale IA rapido ed efficiente — purché l'esperienza sia trasparente fin dal primo istante, rispetti i loro dati e operi con garanzie solide.

Combinando **informativa IA fail-closed, elaborazione vocale in Europa, conservazione configurabile fino all'azzeramento delle trascrizioni e confini netti con il tuo backend**, **Orbitali** permette a team di prodotto e aziende di portare la Voice AI in produzione con piena sicurezza.

*Stai progettando un flusso vocale con privacy by design? Scopri Orbitali su [orbitali.ai](https://orbitali.ai) oppure scrivi al nostro team a `info@orbitali.ai`.*
