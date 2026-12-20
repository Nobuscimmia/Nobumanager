# Nobumanager 🟣

**App di produttività con AI integrata** — Task manager, timer Pomodoro, grafici e assistente AI (Claude).

---

## Come compilare il file .exe

### Requisiti
- [Node.js](https://nodejs.org/) v18 o superiore
- Windows 10/11 (o macOS/Linux con Wine per cross-compile)

### Istruzioni

```bash
# 1. Estrai questa cartella
# 2. Apri il terminale nella cartella

# 3. Installa le dipendenze
npm install

# 4a. Compila installer .exe (consigliato)
npm run build

# 4b. Oppure compila versione portable (singolo .exe, nessuna installazione)
npm run build-portable

# Il file .exe sarà nella cartella /dist
```

### Output
- `dist/Nobumanager Setup 1.0.0.exe` — Installer Windows (con shortcut desktop)
- `dist/Nobumanager 1.0.0.exe` — Versione portable (nessuna installazione)

---

## Funzionalità

- **Dashboard** — metriche settimanali, task urgenti, attività recente
- **AI Assistant** — Claude AI con contesto dati reali (richiede connessione internet)
- **Task Manager** — aggiungi, completa, elimina task con priorità
- **Grafici** — distribuzione task, focus per giorno, andamento settimanale
- **Timer Pomodoro** — sessioni focus con salvataggio automatico
- **Persistenza dati** — tutto salvato in localStorage

---

## Struttura file

```
nobumanager/
├── main.js          ← Processo principale Electron
├── preload.js       ← Bridge sicuro renderer ↔ main
├── package.json     ← Config build
├── assets/
│   └── nobumanager.ico  ← Icona app (multi-size)
└── src/
    └── index.html   ← App completa (HTML + CSS + JS)
```

---

## Note
- L'AI richiede una connessione internet per funzionare (API Anthropic)
- I dati sono salvati localmente nel browser storage di Electron
- Versione: 1.0.0 | Powered by Claude AI (Anthropic)
