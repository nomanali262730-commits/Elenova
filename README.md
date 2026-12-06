# Elenova (Voice Assistant) — Setup Guide

This script is a simple voice assistant: it listens to a spoken command,
replies out loud in English or Hindi depending on what it hears, and can
open a few common apps/sites, tell the time/date, or run a Google search.

> Note: this version has **no API key** and **no face recognition** — those
> are features from a different, more advanced build of Elenova. If you
> were expecting those, let me know and I'll walk you through that version
> instead. The steps below match exactly what's in this file.

---

## 1. Get the code from GitHub

**Option A — clone with Git:**
```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

**Option B — download as ZIP:**
1. On the repo page, click the green **Code** button → **Download ZIP**.
2. Extract it anywhere on your computer.
3. Open a terminal and `cd` into the extracted folder.

---

## 2. Install Python

You need **Python 3.9+**. Check with:
```bash
python --version
```

---

## 3. Install the required packages

```bash
pip install SpeechRecognition edge-tts pygame pyttsx3 langdetect pyaudio
```

**If `pyaudio` fails to install:**
- **Windows**: usually fine via pip. If it still fails, try `pip install pipwin` then `pipwin install pyaudio`.
- **macOS**: `brew install portaudio` first, then `pip install pyaudio`.
- **Linux**: `sudo apt install portaudio19-dev` first, then `pip install pyaudio`.

`langdetect` is optional — the script works without it (it falls back to script/keyword detection for Hindi), but installing it improves accuracy for longer or ambiguous sentences.

---

## 4. Run it

```bash
python elenova.py
```

That's it — no API key, no sign-up, no config file needed. On startup it just greets you based on the time of day, then starts listening for commands.

---

## 5. How the language detection works (so you know what to expect)

You don't need to configure anything here — it's automatic — but it helps to know how it decides English vs. Hindi:

1. If what you say contains actual Devanagari script, it's Hindi.
2. If it's romanized ("Hinglish") and uses common Hindi words (`kholo`, `samay`, `kaisa`, etc.), it's treated as Hindi.
3. Otherwise, if `langdetect` is installed, it double-checks longer phrases with that.
4. Anything else defaults to English.

Voices used:
- English → `en-GB-SoniaNeural` (online) — you can change this in the `VOICES` dict near the top of the file.
- Hindi → `hi-IN-SwaraNeural` (online)
- If there's no internet, it falls back to your system's offline voices (`pyttsx3`), picking a Hindi one automatically if your OS has one installed — otherwise it uses whatever's available.

---

## 6. What you can say

| Say something like… | What happens |
|---|---|
| "open youtube" / "open chrome" / "open notepad" | Opens that site or app |
| "what's the time" / "samay kya hai" | Speaks the current time |
| "what's the date" / "tarikh batao" | Speaks today's date |
| "search <something>" | Opens a Google search for it |
| "who are you" / "tell me about yourself" | Elenova introduces itself |
| "who is your creator" | Tells you who made it |
| "exit" / "quit" / "bye" / "stop" | Shuts the assistant down |

Apps it knows about out of the box: Notepad, Calculator, VS Code, Chrome, File Explorer, WhatsApp. Websites: YouTube, Google, Gmail, ChatGPT, GitHub, Wikipedia. You can add more by editing the `APPS` and `WEBSITES` dictionaries near the top of the file.

---

## Troubleshooting
- **It doesn't hear anything** → check your microphone is the default input device, and that nothing else (another app) is using it.
- **"Check your internet connection" message** → it couldn't reach Google's speech recognition service; needs internet for listening (the speaking part can work offline).
- **Hindi replies sound off / wrong voice** → confirm you have internet (for the neural voices) — the offline fallback depends entirely on what voices your OS has installed, which varies a lot machine to machine.
