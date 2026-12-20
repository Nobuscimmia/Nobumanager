<div align="center">

<img src="assets/nobumanager_icon.png" width="110" alt="Nobumanager icon">

# Nobumanager

**Tasks, Pomodoro timer, charts and an AI assistant that knows your day.**
A small Windows desktop app that keeps everything on your PC.

**English** · [Italiano](README.it.md)

[**⬇ Download for Windows**](../../releases/latest) · [How to use it](#how-to-use-it) · [AI assistant](#the-ai-assistant)

![Version](https://img.shields.io/badge/version-1.0.1-534AB7)
![Electron](https://img.shields.io/badge/Electron-29-47848F?logo=electron&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-444)
![AI](https://img.shields.io/badge/AI-Claude%20(optional)-D97757)

<img src="docs/screenshots/home.jpg" width="860" alt="Home: summary, urgent tasks, focus timer and recent activity">

</div>

---

## What it is

Nobumanager puts the three things you need to get through a working day in one window: the list of what has to be done, a timer to focus on it, and charts that show how the week went. If you want, an assistant based on Claude reads those same tasks and helps you decide where to start.

There is no account and no server: your data stays on your computer. The interface is in Italian.

## Features

| | |
|---|---|
| ☀️ **Home** | Completed and pending tasks, total focus hours, the tasks marked *urgent* or *today*, recent activity and a quick-add bar. |
| ✅ **Tasks** | Three priorities: *urgente* (urgent), *oggi* (today), *domani* (tomorrow). Add, complete, reopen, delete. |
| ⏱️ **Pomodoro** | 15, 25, 45 or 60 minutes, with pause and reset. It keeps counting when the window is minimised, and each finished session is added to the statistics. |
| 📊 **Charts** | Tasks by priority, focus minutes per day and tasks completed per day. The two weekly charts start again every Monday. |
| 🤖 **AI assistant** | Optional. Ask about your own tasks, or use the ready-made buttons: productivity review, plan of the day, focus tips, weekly summary. |
| 🌗 **Light and dark** | Follows the Windows theme. |
| 🔒 **Local data** | Tasks, sessions and settings are saved only on your PC. Everything except the assistant works offline. |

<div align="center">
<img src="docs/screenshots/tasks.jpg" width="430" alt="Task list with priorities"> <img src="docs/screenshots/stats.jpg" width="430" alt="Weekly charts">
</div>

## Download & install

From the **[Releases](../../releases/latest)** page pick **one** of the two files:

| File | Choose it if… |
|---|---|
| `Nobumanager-Setup-1.0.1.exe` | you want it installed, with a desktop and Start menu shortcut |
| `Nobumanager-1.0.1-portable.exe` | you prefer a single file that runs without installing (the first seconds are slower: it unpacks itself) |

1. Download the file and open it.
2. It is not code-signed, so Windows may show *"Windows protected your PC"*: click **More info → Run anyway**.
3. With the installer, choose **Only for me** (no administrator password needed), then the folder, then finish.

## How to use it

1. **Set your name and timer.** Click the gear ⚙ at the bottom of the left bar: write your name under *Nome utente* and choose the length of a session under *Durata Pomodoro*.
2. **Add your first task.** In the Home, write it in the bar at the bottom and press Enter: it goes under *oggi* (today). To choose the priority, open the task page ☐, write the task, pick the priority and press **+ Aggiungi**.
3. **Focus.** Press **Avvia** (*Start*). When the time is up the app tells you and records the session.
4. **Complete.** Click the square next to a task. It is crossed out and counted in the weekly chart.
5. **Look back.** The charts page ◻ shows how the week is going.

## The AI assistant

The assistant is optional and needs **your own Anthropic API key**. The app does not contain one.

1. Create a key at [platform.claude.com](https://platform.claude.com). The API is pay-as-you-go and separate from a Claude subscription: you need some credit on that account.
2. In Nobumanager open ⚙ → **Assistente AI**, paste the key and press Tab.
3. Open the assistant ✦ and write, or press one of the ready-made buttons.

<div align="center">
<img src="docs/screenshots/assistant.jpg" width="430" alt="The assistant proposes a plan for the day (example conversation)"> <img src="docs/screenshots/settings.jpg" width="430" alt="Settings / Impostazioni">
</div>

- **What is sent:** each question goes straight from your PC to Anthropic, together with your name, the list of open tasks, the totals and the last three activities. Nothing is sent if you don't use the assistant.
- **Where the key is:** in the app's local storage, not encrypted. Anyone who can use your Windows account could read it. *Cancella tutti i dati* (*Delete all data*) removes it too.
- Each question stands alone: the assistant does not remember the previous ones.
- The model is `claude-sonnet-5-5`.

## If something goes wrong

| Problem | What to do |
|---|---|
| *Manca la API Key* | Paste your key in ⚙ → *Assistente AI*. |
| *API Key non valida* | The key is wrong or was revoked: create a new one. |
| *Errore API 4xx* | The message after the code is Anthropic's answer, often missing credit or too many requests. |
| I want to start over | ⚙ → **Cancella**. It deletes tasks, statistics, settings and key, and cannot be undone. |
| Where are my data? | In `%APPDATA%\nobumanager`. Uninstalling does not delete that folder. |

## Running from source

You need [Node.js](https://nodejs.org/) 18 or later.

```bash
npm install
npm start                 # run it
npm run build             # installer + portable exe in dist/
```

| File | What it does |
|---|---|
| `main.js` | the Electron window |
| `preload.js` | the bridge for the close, minimise and maximise buttons |
| `src/index.html` | the whole app: interface, tasks, timer, charts, assistant |
| `src/libs/chart.umd.js` | Chart.js 4.4.1, included so the charts work offline |

## Credits

Charts by [Chart.js](https://www.chartjs.org) (MIT licence). Independent project, not affiliated with Anthropic.

---

<div align="center">
<sub>© 2026 Nobuscimmia. All rights reserved.</sub>
</div>
