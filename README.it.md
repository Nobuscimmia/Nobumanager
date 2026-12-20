<div align="center">

<img src="assets/nobumanager_icon.png" width="110" alt="Icona di Nobumanager">

# Nobumanager

**Task, timer Pomodoro, grafici e un assistente AI che conosce la tua giornata.**
Una piccola app per Windows che tiene tutto sul tuo PC.

[English](README.md) · **Italiano**

[**⬇ Scarica per Windows**](../../releases/latest) · [Come si usa](#come-si-usa) · [Assistente AI](#lassistente-ai)

![Versione](https://img.shields.io/badge/versione-1.0.1-534AB7)
![Electron](https://img.shields.io/badge/Electron-29-47848F?logo=electron&logoColor=white)
![Piattaforma](https://img.shields.io/badge/piattaforma-Windows%2010%2F11-444)
![AI](https://img.shields.io/badge/AI-Claude%20(facoltativa)-D97757)

<img src="docs/screenshots/home.jpg" width="860" alt="Home: riepilogo, task urgenti, timer e attività recente">

</div>

---

## Cos'è

Nobumanager mette in una finestra le tre cose che servono per arrivare in fondo a una giornata di lavoro: l'elenco di quello che c'è da fare, un timer per concentrarsi e i grafici che mostrano com'è andata la settimana. Se vuoi, un assistente basato su Claude legge quegli stessi task e ti aiuta a decidere da dove partire.

Non ci sono account né server: i tuoi dati restano sul tuo computer.

## Cosa sa fare

| | |
|---|---|
| ☀️ **Home** | Task completati e in sospeso, ore di focus totali, i task segnati *urgente* o *oggi*, l'attività recente e una barra per aggiungere al volo. |
| ✅ **Task** | Tre priorità: *urgente*, *oggi*, *domani*. Aggiungi, completa, riapri, elimina. |
| ⏱️ **Pomodoro** | 15, 25, 45 o 60 minuti, con pausa e reset. Continua a contare anche a finestra ridotta, e ogni sessione finita entra nelle statistiche. |
| 📊 **Grafici** | Task per priorità, minuti di focus per giorno e task completati per giorno. I due grafici settimanali ripartono ogni lunedì. |
| 🤖 **Assistente AI** | Facoltativo. Chiedi qualcosa sui tuoi task o usa i pulsanti pronti: analisi della produttività, piano della giornata, consigli sul focus, riepilogo della settimana. |
| 🌗 **Chiaro e scuro** | Segue il tema di Windows. |
| 🔒 **Dati locali** | Task, sessioni e impostazioni sono salvati solo sul tuo PC. Tutto tranne l'assistente funziona senza internet. |

<div align="center">
<img src="docs/screenshots/tasks.jpg" width="430" alt="Elenco dei task con le priorità"> <img src="docs/screenshots/stats.jpg" width="430" alt="Grafici della settimana">
</div>

## Scaricare e installare

Dalla pagina **[Releases](../../releases/latest)** scegli **uno** dei due file:

| File | Sceglilo se… |
|---|---|
| `Nobumanager-Setup-1.0.1.exe` | vuoi installarlo, con l'icona sul desktop e nel menu Start |
| `Nobumanager-1.0.1-portable.exe` | preferisci un file solo che parte senza installare (i primi secondi è più lento: si scompatta da sé) |

1. Scarica il file e aprilo.
2. Non ha la firma digitale, quindi Windows può mostrare *«PC protetto da Windows»*: clicca **Ulteriori informazioni → Esegui comunque**.
3. Con l'installer scegli **Solo per me** (non serve la password di amministratore), poi la cartella, e hai finito.

## Come si usa

1. **Metti il tuo nome e la durata.** Clicca l'ingranaggio ⚙ in fondo alla barra a sinistra: scrivi il nome in *Nome utente* e scegli quanto dura una sessione in *Durata Pomodoro*.
2. **Aggiungi il primo task.** Nella Home scrivilo nella barra in basso e premi Invio: finisce tra quelli di *oggi*. Per scegliere la priorità apri la pagina dei task ☐, scrivi, scegli la priorità e premi **+ Aggiungi**.
3. **Concentrati.** Premi **Avvia**. Quando il tempo è finito l'app ti avvisa e registra la sessione.
4. **Completa.** Clicca il quadratino accanto al task: viene barrato e contato nel grafico della settimana.
5. **Guarda com'è andata.** La pagina dei grafici ◻ mostra l'andamento della settimana.

## L'assistente AI

L'assistente è facoltativo e ha bisogno della **tua API Key di Anthropic**. L'app non ne contiene una.

1. Crea una chiave su [platform.claude.com](https://platform.claude.com). L'API si paga a consumo ed è separata dall'abbonamento a Claude: serve un po' di credito su quell'account.
2. In Nobumanager apri ⚙ → **Assistente AI**, incolla la chiave e premi Tab.
3. Apri l'assistente ✦ e scrivi, oppure premi uno dei pulsanti pronti.

<div align="center">
<img src="docs/screenshots/assistant.jpg" width="430" alt="L'assistente propone un piano per la giornata (conversazione di esempio)"> <img src="docs/screenshots/settings.jpg" width="430" alt="Settings / Impostazioni">
</div>

- **Cosa viene inviato:** ogni domanda va dal tuo PC direttamente ad Anthropic, insieme al tuo nome, all'elenco dei task aperti, ai totali e alle ultime tre attività. Se non usi l'assistente non viene inviato niente.
- **Dove sta la chiave:** nella memoria locale dell'app, non cifrata. Chi può usare il tuo account di Windows potrebbe leggerla. *Cancella tutti i dati* elimina anche quella.
- Ogni domanda è a sé: l'assistente non ricorda quelle precedenti.
- Il modello è `claude-sonnet-5-5`.

## Se qualcosa non va

| Problema | Cosa fare |
|---|---|
| *Manca la API Key* | Incolla la chiave in ⚙ → *Assistente AI*. |
| *API Key non valida* | La chiave è sbagliata o è stata revocata: creane una nuova. |
| *Errore API 4xx* | Il messaggio dopo il numero è la risposta di Anthropic, spesso credito finito o troppe richieste. |
| Voglio ricominciare da capo | ⚙ → **Cancella**. Elimina task, statistiche, impostazioni e chiave, e non si può annullare. |
| Dove sono i miei dati? | In `%APPDATA%\nobumanager`. La disinstallazione non cancella quella cartella. |

## Avviare dal sorgente

Serve [Node.js](https://nodejs.org/) 18 o più recente.

```bash
npm install
npm start                 # la avvia
npm run build             # installer ed exe portatile in dist/
```

| File | Cosa fa |
|---|---|
| `main.js` | la finestra Electron |
| `preload.js` | il collegamento per i pulsanti chiudi, riduci e ingrandisci |
| `src/index.html` | tutta l'app: interfaccia, task, timer, grafici, assistente |
| `src/libs/chart.umd.js` | Chart.js 4.4.1, incluso così i grafici vanno anche senza internet |

## Crediti

Grafici di [Chart.js](https://www.chartjs.org) (licenza MIT). Progetto indipendente, non affiliato ad Anthropic.

---

<div align="center">
<sub>© 2026 Nobuscimmia. Tutti i diritti riservati.</sub>
</div>
