# La voce oltre la linea telefonica: integrare agenti IA in tempo reale nella tua web app con sessioni effimere

![La voce oltre la linea telefonica: integrare agenti IA in tempo reale nella tua web app con sessioni effimere](header.png)

Quando un team pensa agli agenti vocali IA, immagina quasi sempre un numero di telefono che squilla alla reception o al supporto clienti. La telefonia resta fondamentale — soprattutto quando l'utente chiama da fuori o compone un numero aziendale — ma molte interazioni iniziano già all'interno della tua applicazione web.

Un cliente ha effettuato l'accesso alla tua dashboard SaaS, sta compilando il portale pre-visita di una clinica o configurando un ordine nel checkout. Costringerlo a prendere il telefono e chiamare un altro numero spezza il flusso. Allo stesso tempo, costruire la voce nel browser da zero — gestendo stream audio, riconoscimento vocale, passaggio di turno, esecuzione di strumenti e sicurezza delle credenziali in JavaScript — può bloccare una roadmap di prodotto per mesi.

Con le **sessioni effimere in tempo reale di Orbitali**, puoi integrare esattamente lo stesso agente vocale IA che risponde alle tue linee telefoniche direttamente dentro qualsiasi browser web — senza configurazione telefonica, con gestione naturale delle interruzioni e mantenendo le tue API key protette lato server.

---

## 1. Un unico runtime vocale tra chiamate telefoniche e browser

Mantenere un sistema conversazionale per le telefonate e un bot separato per il web garantisce disallineamenti: i prompt divergono, le knowledge base restano indietro e le integrazioni di backend vengono duplicate.

In Orbitali, **le sessioni vocali da browser girano esattamente sullo stesso runtime in tempo reale delle chiamate telefoniche**. Che il tuo agente sia `static`, `http` o `webhook`, porta nel browser le stesse identiche capacità:

* **Audio full-duplex e barge-in naturale:** Gli utenti parlano liberamente dal microfono e possono interrompere l'agente a metà frase senza ritardi artificiali né pulsanti push-to-talk.
* **Identità, voce e conoscenza condivise:** L'agente utilizza la stessa identità, le stesse istruzioni, il profilo vocale selezionato, la lingua e i documenti di knowledge base (`.txt`, `.md` o `.pdf` interrogati tramite `search_knowledge`).
* **Esecuzione identica di tool e webhook:** I tool `http` e gli eventi `webhook` verso il tuo Server URL (`agent:assistant-request` e `agent:tool-call` firmati con HMAC-SHA256 tramite `x-orbitali-signature`) funzionano esattamente allo stesso modo anche nelle sessioni web.
* **Informativa IA e garanzie di privacy integrate:** Ogni sessione vocale da browser eroga automaticamente e in modalità fail-closed l'informativa obbligatoria sull'identità IA prima del saluto o di qualsiasi attività sostanziale dell'agente, rispettando l'elaborazione in Europa e le regole di conservazione granulare della tua organizzazione.

---

## 2. Come le sessioni effimere tengono la tua API key fuori dal browser

L'errore di sicurezza più frequente quando si integra l'IA in un frontend web è includere una API key di lunga durata nel codice JavaScript lato client. Chiunque apra i DevTools del browser può estrarla e utilizzarla a nome del tuo account.

Orbitali previene ogni esposizione di credenziali con un'architettura pulita in due passaggi basata su **sessioni effimere**:

1. **Il tuo backend autentica l'utente e genera la sessione:** Quando un utente autorizzato clicca su *«Parla con l'assistente»* nella tua web app, il browser chiama una rotta del tuo backend. È il tuo server — mai il browser — a inviare una richiesta `POST` a Orbitali usando la Bearer API key (custodita in un secret manager o in una variabile d'ambiente):

```ts
// Esempio di rotta backend (Node.js / TypeScript)
// Mantiene ORBITALI_API_KEY esclusivamente sul server
export async function createBrowserVoiceSession(agentId: string) {
  const response = await fetch(
    `https://api.orbitali.ai/public/v1/agents/${agentId}/realtime-sessions`,
    {
      method: "POST",
      headers: {
        Authorization: `Bearer ${process.env.ORBITALI_API_KEY}`,
      },
    },
  );

  if (!response.ok) {
    throw new Error(`Impossibile creare la sessione realtime: ${response.status}`);
  }

  const data = (await response.json()) as { websocketUrl: string };
  return { websocketUrl: data.websocketUrl };
}
```

2. **Il browser si collega con una `websocketUrl` valida 60 secondi:** Orbitali restituisce una `websocketUrl` temporanea con un token effimero che **scade dopo 60 secondi**. Il backend invia al browser solo questo URL temporaneo, consentendo al client di aprire una connessione WebSocket audio bidirezionale diretta con Orbitali.

Poiché la chiave API principale non lascia mai il server e l'URL effimero scade in 60 secondi, un eventuale token intercettato lato client non può essere usato per modificare agenti, leggere lo storico chiamate o generare nuove sessioni.

---

## 3. Passaggi di consegne tra specialisti dentro una singola sessione web

La voce nel browser non è limitata a semplici widget FAQ con un solo prompt. Se la tua organizzazione utilizza il **Workflow visivo e i passaggi di consegne tra agenti di Orbitali** (disponibili nei piani Advanced ed Enterprise), i trasferimenti tra specialisti funzionano nativamente anche nelle sessioni vocali da browser.

Un utente che dialoga con l'assistente della tua web app può essere trasferito senza interruzioni a uno specialista di Fatturazione, Prenotazioni o Supporto Tecnico senza chiudere il WebSocket né dover riconnettere la sessione:

* **Il contesto accompagna la conversazione:** L'agente ricevente ottiene un riepilogo sintetico della conversazione svolta finora insieme agli ultimi estratti della trascrizione.
* **Voci dedicate e strumenti circoscritti:** Ogni specialista mantiene il proprio prompt, profilo vocale, knowledge base e i propri tool di backend rigorosamente delimitati.
* **Instradamento controllato:** Sono supportati fino a otto passaggi di consegne (inclusi i ritorni) per singola sessione, con ogni transizione tracciata nella timeline della chiamata.

---

## 4. Dove la voce nel browser genera valore immediato

I team utilizzano le sessioni in tempo reale di Orbitali ovunque scrivere rallenti l'utente o una telefonata tradizionale risulti superflua:

1. **Onboarding SaaS interattivo e triage del supporto:** Guida i nuovi utenti nelle configurazioni complesse o risolvi problemi tecnici a voce direttamente nella dashboard del prodotto, attingendo alla knowledge base e ai tool di ticketing.
2. **Accoglienza pre-visita in cliniche e portali di servizio:** Consenti a pazienti o clienti di completare l'accettazione preliminare, verificare i propri dati e prenotare appuntamenti dal portale web senza attese telefoniche.
3. **Preventivi guidati e flussi di prenotazione:** Affianca all'interfaccia visiva della tua web app un assistente vocale conversazionale che chiarisce i requisiti e richiama in tempo reale gli endpoint di prenotazione del tuo backend.
4. **Staging senza operatore e test di sviluppo:** Testa prompt, saluti dinamici, tool webhook e handoff direttamente dal browser prima di collegare un numero Twilio o Telnyx — generando sessioni di prova anche dal tuo IDE con il tool `create_realtime_session` di `@orbitali/mcp`.

---

## 5. Best practice in produzione per la voce nel browser

Prima di mettere a disposizione degli utenti un pulsante vocale nella tua web app, segui quattro semplici regole ingegneristiche:

1. **Proteggi la creazione della sessione dietro la tua autenticazione:** Genera la sessione realtime solo dopo che il tuo backend ha verificato l'utente autenticato, i suoi permessi e gli eventuali rate limit.
2. **Genera il token su richiesta all'avvio della conversazione:** Poiché la `websocketUrl` scade dopo 60 secondi, richiedila nel momento in cui l'utente avvia la sessione vocale anziché pre-generarla al caricamento della pagina.
3. **Mantieni i webhook essenziali e verificati:** Per gli agenti `webhook`, verifica sempre `x-orbitali-signature` sul corpo grezzo della richiesta e restituisci soltanto i campi JSON compatti necessari all'agente.
4. **Allinea le policy di conservazione al caso d'uso:** Imposta finestre di conservazione indipendenti per metadati, trascrizioni, log degli strumenti e log di runtime — oppure disattiva completamente il salvataggio di trascrizioni e payload nei flussi più sensibili.

---

## Porta la voce in tempo reale dove si trovano già i tuoi utenti

Le migliori esperienze vocali non devono restare confinate dietro un segnale di linea telefonica. Quando lo stesso runtime a bassa latenza e privacy by design alimenta sia i tuoi numeri telefonici sia la tua web app, i clienti ottengono assistenza immediata nel canale più naturale per il momento — e il tuo team mantiene un'unica architettura pulita.

Con **sessioni effimere in tempo reale, isolamento delle chiavi lato server, tool webhook unificati e passaggi di consegne fluidi tra specialisti**, **Orbitali** rende la voce nel browser pronta per la produzione con un solo endpoint API.

*Pronto ad aggiungere la voce in tempo reale alla tua applicazione web? Scopri Orbitali su [orbitali.ai](https://orbitali.ai) oppure scrivi al nostro team a `info@orbitali.ai`.*
