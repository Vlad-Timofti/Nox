[RO]

# 🤖 Nox – Asistent AI Local Modular

**Nox** este un asistent AI local, extensibil și modular, scris în **Python**, conceput pentru a rula direct pe calculatorul tău.
Scopul lui este să devină un asistent personal real: să înțeleagă comenzi, să scrie și să verifice cod, să gestioneze aplicații, să folosească tool-uri externe și să evolueze în timp.

> 🧠 Nox nu este doar un script – este o bază pentru un asistent AI personal complet controlabil.

---

## ✨ Funcționalități principale

* 🎙️ **Recunoaștere vocală** (wake word: *Hey Nox*)
* 🔊 **Text-to-Speech (TTS)** configurabil
* 💬 **Procesare comenzi text și voce**
* 🧩 **Arhitectură modulară** (ușor de extins)
* 🗂️ **Sistem multi-fișier** (core separat de logică)
* 🛠️ **Tool-uri interne** (system tools, web, apps etc.)
* 🖥️ **Control aplicații locale** (scanare și lansare aplicații)
* 🌦️ **Vreme & date externe** (configurabile)
* 🧠 **Context persistent** (setări, utilizatori, preferințe)
* 👤 **Sistem de utilizatori** (Owner / User)
* 📦 Gândit pentru **auto-extindere** și viitoare update-uri automate

---

## 🧱 Structura proiectului (exemplu)

```
Nox/
│
├── main.py                  # Entry point
├── wake.py                  # Wake word logic
│
├── nox/
│   ├── core.py               # Inima asistentului
│   ├── settings.py           # Setări persistente
│   ├── voice/                # Voice recognition & TTS
│   ├── system_tools.py       # Control aplicații & sistem
│   ├── web_tools.py          # Interacțiuni web
│   └── utils/                # Funcții auxiliare
│
├── data/
│   ├── users.json
│   ├── settings.json
│   └── logs/
│
├── requirements.txt
└── README.md
```

---

## 🚀 Instalare

### 1️⃣ Clonează repository-ul

```bash
git clone https://github.com/USERNAME/Nox.git
cd Nox
```

### 2️⃣ Creează și activează un virtual environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 3️⃣ Instalează dependențele

```bash
pip install -r requirements.txt
```

---

## ▶️ Rulare

```bash
python main.py
```

După pornire, Nox va inițializa toate modulele și va aștepta comenzi vocale sau text.

---

## 🗣️ Exemple de comenzi

* „Hey Nox”
* „Scanează aplicațiile”
* „Deschide Notepad”
* „Care este vremea în Iași?”
* „Scrie un script Python care…”
* „Verifică acest cod”
* „Creează un proiect cu mai multe fișiere”

---

## 🧠 Filosofia Nox

* 🔐 **Local-first** – tu controlezi datele
* 🧩 **Modular** – nimic nu e hardcodat
* 🛠️ **Extensibil** – ușor de adăugat tool-uri noi
* 🧠 **AI ca partener**, nu doar ca chatbot
* 📈 **Construit să evolueze**

---

## 🛣️ Roadmap (pe scurt)

* [ ] Auto-update pentru module
* [ ] Manager de tool-uri dinamice
* [ ] Învățare din erori (log + feedback)
* [ ] Sistem de plugin-uri
* [ ] Interfață web / GUI
* [ ] Mai multe voci & profiluri
* [ ] Integrare LLM avansată

---

## ⚠️ Status proiect

> 🚧 **Work in Progress**
> Nox este în dezvoltare activă. Structura și funcționalitățile pot suferi modificări frecvente.

---

## 📄 Licență

MIT License

Copyright (c) [2026] [Vladut Timofti]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

---

## 🤝 Contribuții

Contribuțiile sunt binevenite!
Idei, bug reports, sugestii sau pull requests – toate sunt apreciate.

---



[EN]
🤖 Nox – Modular Local AI Assistant

Nox is a modular, local-first AI assistant written in Python, designed to run directly on your computer.
Its goal is to become a real personal assistant: understanding commands, writing and reviewing code, managing applications, using external tools, and evolving over time.

🧠 Nox is not just a script — it’s a foundation for a fully controllable personal AI assistant.

✨ Key Features

🎙️ Voice recognition (wake word: Hey Nox)

🔊 Configurable Text-to-Speech (TTS)

💬 Voice & text command processing

🧩 Modular architecture (easy to extend)

🗂️ Multi-file system (clean separation of core logic)

🛠️ Internal tools system (system, web, apps)

🖥️ Local application control (scan & launch apps)

🌦️ Weather & external data support

🧠 Persistent context (settings, users, preferences)

👤 User system (Owner / User roles)

📦 Designed for self-extension and future auto-updates

🧱 Project Structure (example)
Nox/
│
├── main.py                  # Entry point
├── wake.py                  # Wake word logic
│
├── nox/
│   ├── core.py               # Assistant core
│   ├── settings.py           # Persistent settings
│   ├── voice/                # Voice recognition & TTS
│   ├── system_tools.py       # System & app control
│   ├── web_tools.py          # Web interactions
│   └── utils/                # Helper utilities
│
├── data/
│   ├── users.json
│   ├── settings.json
│   └── logs/
│
├── requirements.txt
└── README.md

🚀 Installation
1️⃣ Clone the repository
git clone https://github.com/USERNAME/Nox.git
cd Nox

2️⃣ Create and activate a virtual environment
python -m venv venv


Windows:

venv\Scripts\activate


Linux / macOS:

source venv/bin/activate

3️⃣ Install dependencies
pip install -r requirements.txt

▶️ Running Nox
python main.py


Once started, Nox initializes all modules and waits for voice or text commands.

🗣️ Example Commands

“Hey Nox”

“Scan applications”

“Open Notepad”

“What’s the weather in Iași?”

“Write a Python script that…”

“Review this code”

“Create a multi-file project”

🧠 Nox Philosophy

🔐 Local-first – you control your data

🧩 Modular by design – nothing is hardcoded

🛠️ Tool-oriented – extend with new capabilities easily

🧠 AI as a partner, not just a chatbot

📈 Built to evolve

🛣️ Roadmap (short)

 Module auto-update system

 Dynamic tool manager

 Learning from errors (logs + feedback)

 Plugin system

 Web interface / GUI

 Multiple voices & profiles

 Advanced LLM integrations

⚠️ Project Status

🚧 Work in Progress
Nox is under active development. Structure and features may change frequently.

📄 License

MIT License

Copyright (c) [2026] [Vladut Timofti]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

🤝 Contributing

Contributions are welcome!
Ideas, bug reports, suggestions, and pull requests are all appreciated.
