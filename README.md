# AI Programming Dojo

Hands-on Python labs and sample projects for learning **practical AI**: local LLMs with [Ollama](https://ollama.com/), the OpenAI API, SQL-backed agents, computer vision, REST integrations, edge devices, and AI-assisted web scraping. This repository is organized as self-contained topic folders you can work through in any order, depending on your hardware and API access.

**Maintainer:** [John Anthony](https://github.com/anthonyjohn17)

---

## What’s inside

| Module | Focus |
|--------|--------|
| [Intro to Python and AI Programming (Full Day)](<Intro to Python and AI Programming (Full Day)/>) | Python fundamentals, functions, classes, and introductory AI scripting patterns. |
| [Intro to OpenAI API for Artificial Intelligence in Python](<Intro to OpenAI API for Artificial Intelligence in Python/>) | API keys, chat, images, voice, search, and model listing—end-to-end OpenAI examples. |
| [Intro to AI LLM Systems with Ollama and Python](<Intro to AI LLM Systems with Ollama and Python/>) | Local LLMs: memory, rules, filtering, location, autoblog flows, Beautiful Soup, and safety ideas (e.g. injection awareness). |
| [Intro to AI with SQL - Add Databases to Your Intelligent Projects](<Intro to AI with SQL - Add Databases to Your Intelligent Projects/>) | SQLite (and related patterns) for logging, caching, reporting, and image workflows tied to AI outputs. |
| [AI Computer Vision with MoonDream](<AI Computer Vision with MoonDream/>) | MoonDream-style vision demos: webcam, detection, captioning, and lab exercises. |
| [AI At the Edge with Raspberry Pi](<AI At the Edge with Raspberry Pi/>) | Pi-friendly scripts: cameras, speech/tts, Ollama/OpenAI on-device patterns, LEDs/LCDs; includes OpenCV cascades and bundled **OpenCV 4.12.0** tree for reference builds. |
| [Extending AI Capabilities with REST API's](<Extending AI Capabilities with REST API's/>) | REST + JSON exercises and AI-augmented function calling (weather, news, location, nested data). |
| [Web Scraping with AI](<Web Scraping with AI/>) | Parsers and AI-assisted scraping workflows (e.g. structured extraction from pages). |

### Workbooks and documents

- **`Intro to Python and AI Programming (Full Day).pdf`** — full-day course workbook (PDF).
- **[Introduction to AI Programming - Workbook](<Introduction to AI Programming - Workbook/>)** — companion LibreOffice and PDF: `Introduction to AI Programming - Workbook.odt`, `Introduction to AI Programming - Workbook.pdf`.

Each **topic folder** above includes its own `requirements.txt` so you can install only what that module needs. The **repository root** [`requirements.txt`](requirements.txt) lists the union of all dependencies (larger install).

---

## Tech stack snapshot

- **Languages:** Python 3  
- **AI / ML:** Ollama, OpenAI API, MoonDream (module examples), prompts and tool-style patterns  
- **Data:** SQLite, HTML reporting samples  
- **Vision / edge:** OpenCV-oriented scripts on Raspberry Pi; Haar/LBP cascade data under `AI At the Edge with Raspberry Pi/data/`  
- **Web:** REST clients, JSON parsing, scraping examples  

---

## Getting started

1. **Python** — Use **Python 3.10+** (the MoonDream client and several APIs expect a current interpreter). Create a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

   For a smaller footprint, `cd` into a topic folder and run `pip install -r requirements.txt` there instead of using the root file.

2. **API keys** — For OpenAI examples, set your key via environment variables or the patterns shown in `openai-key.py` / `openai-env.py` (never commit real keys).

3. **Ollama** — Install Ollama locally and pull the models referenced in the scripts you run.

4. **Raspberry Pi** — Pi-specific scripts assume GPIO/audio/camera setup appropriate to your board; OpenCV sources are vendored for advanced builds—most learners run prebuilt OpenCV on the Pi instead of building from this tree.

---

## Supplementary video playlist

Step-by-step recordings that follow this style of material are available on YouTube:

https://www.youtube.com/playlist?list=PLJcaPjxegjBVWgrFGXNxmzzqWAAxH8dih

---

## Conventions

When you see **single-quoted** strings in Python samples, they follow a consistent house style; **double-quoted** strings often indicate vendor examples or pasted snippets—treat those as integration samples and verify against current API docs.

---

## License

You may use this material for private, educational, or commercial purposes. The goal is to lower the barrier to practical AI education; if you ship or teach with it, that is explicitly welcome.

---

## Warranty

This is teaching and experimentation code. Some modules were early iterations and may contain mistakes or outdated API usage. Test before you depend on any sample in production or in a classroom.

