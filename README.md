<div align="center">
 
# 🧭 Agile Guide: LangChain Chatbot
 
### An AI Agile Coach you can chat with, built three ways to show how prompt templates and chat memory work in LangChain.
 
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-LCEL%20%7C%20Memory-1C3C3C?logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-Chat%20Model-412991?logo=openai&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20UI-FF4B4B?logo=streamlit&logoColor=white)
![Level](https://img.shields.io/badge/Level-Beginner-2E8B57)
 
</div>
 
---
 
## 📑 Table of Contents
 
- [✨ Features](#-features)
- [🧭 How It Works](#-how-it-works)
- [🧰 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🆚 The Three Versions](#-the-three-versions)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [💬 Example Conversation](#-example-conversation)
- [⚙️ Customising the Coach](#️-customising-the-coach)
- [🧯 Troubleshooting](#-troubleshooting)
- [⚠️ Limitations](#️-limitations)
- [🗺️ Ideas for Improvement](#️-ideas-for-improvement)
- [📄 License](#-license)
 
---
 
## ✨ Features
 
| | Feature | Description |
|---|---|---|
| 🧑‍🏫 | **Agile Coach persona** | A system prompt makes the AI answer questions about Agile, Scrum, sprints and related topics. |
| 🧩 | **Prompt templates** | `ChatPromptTemplate` combines the coach's instructions with your question. |
| 🧠 | **Conversation memory** | `RunnableWithMessageHistory` lets the coach remember what you said earlier. |
| 🌐 | **Web interface** | Two Streamlit apps, one without memory and one with memory. |
| ⌨️ | **Terminal chat** | A command-line version with memory. |
| 🔑 | **Safe key loading** | The API key is read from a `.env` file, not written in the code. |
 
---
 
## 🧭 How It Works
 
```mermaid
flowchart LR
    U["👤 You<br/>ask a question"] --> P["ChatPromptTemplate<br/>system role + history + question"]
    H[("Chat history<br/>(memory)")] <--> P
    P --> L["🤖 ChatOpenAI<br/>language model"]
    L --> R["💬 Answer"]
    R --> U
```
 
1. Your question is placed into a **prompt template** together with the system instruction: *"You are an Agile Coach."*
2. In the memory versions, the earlier messages are inserted into the prompt through a `MessagesPlaceholder`, so the model sees the whole conversation.
3. The model replies, and both your question and the answer are saved to the history for the next turn.
 
The chain is built with LangChain's pipe style: `prompt_template | llm`.
 
---
 
## 🧰 Tech Stack
 
| Tool | Used for |
|---|---|
| **Python** | Application code |
| **LangChain** (`langchain-core`, `langchain-community`) | Prompt templates, chains and message history |
| **langchain-openai** + **OpenAI** | The chat language model |
| **Streamlit** | Web interface |
| **python-dotenv** | Loading the API key from a `.env` file |
 
---
 
## 📂 Project Structure
 
```text
agile-guide-langchain/
├── chat_prompt_template_app.py   # 🌐 Streamlit app, no memory (start here)
├── chat_history_cli.py           # ⌨️ Terminal chat with memory
├── chat_history_app.py           # 🌐 Streamlit app with memory
├── requirements.txt              # 📋 Dependencies
├── .env                          # 🔑 Your API key (create this yourself, never upload it)
├── .gitignore                    # 🚫 Keeps .env out of GitHub
└── README.md
```
 
---
 
## 🆚 The Three Versions
 
Each file adds one idea to the one before it. Follow them in order to learn step by step.
 
| | File | Interface | Remembers earlier messages? | Concept it teaches |
|---|---|---|---|---|
| 1️⃣ | `chat_prompt_template_app.py` | Web (Streamlit) | ❌ No | Prompt template + chain (`prompt \| llm`) |
| 2️⃣ | `chat_history_cli.py` | Terminal | ✅ Yes | `MessagesPlaceholder` + `ChatMessageHistory` + `RunnableWithMessageHistory` |
| 3️⃣ | `chat_history_app.py` | Web (Streamlit) | ✅ Yes | `StreamlitChatMessageHistory` (memory that lives in the browser session) |
 
**Why version 1 forgets:** every question starts a fresh request, so a follow-up like "explain that more simply" has nothing to refer to.
**Why versions 2 and 3 remember:** the history is added to every request.
 
---
 
## 🚀 Getting Started (Step by Step)
 
### ✅ Prerequisites
 
- **Python 3.10 or newer**
- **pip**
- An **OpenAI API key** from [platform.openai.com](https://platform.openai.com/api-keys). API use may require billing to be set up.
 
---
 
### Step 1 · Get the project
 
```bash
git clone <your-repository-url>
cd agile-guide-langchain
```
 
Or download the ZIP and extract it.
 
---
 
### Step 2 · Create a virtual environment
 
**Windows (PowerShell)**
 
```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```
 
**macOS / Linux**
 
```bash
python3 -m venv .venv
source .venv/bin/activate
```
 
✅ You should see `(.venv)` at the start of your prompt.
 
---
 
### Step 3 · Install dependencies
 
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```
 
---
 
### Step 4 · Add your API key 🔑
 
Create a file named **`.env`** in the project folder (next to the Python files) with this one line:
 
```env
OPENAI_API_KEY=your_api_key_here
```
 
- No quotes and no spaces around `=`.
- The file name starts with a dot and has no other extension (not `.env.txt`).
 
> 🔒 **Never upload `.env` to GitHub.** Add it to `.gitignore` first (see the Troubleshooting section).
 
---
 
### Step 5 · Run a version 🚀
 
**1️⃣ Web app without memory**
 
```bash
streamlit run chat_prompt_template_app.py
```
 
**2️⃣ Terminal chat with memory**
 
```bash
python chat_history_cli.py
```
 
**3️⃣ Web app with memory**
 
```bash
streamlit run chat_history_app.py
```
 
For the web apps, open the URL Streamlit prints (usually **http://localhost:8501**), type a question and press **Enter**.
 
> If `streamlit` isn't found, use `python -m streamlit run chat_history_app.py`.
> To stop the terminal chat, press **Ctrl + C**.
 
---
 
## 💬 Example Conversation
 
Try this in the **memory** versions (2 and 3), then try the same thing in version 1 and compare:
 
| Turn | You | What to notice |
|---|---|---|
| 1 | *"What is a sprint in Scrum?"* | The coach explains sprints. |
| 2 | *"How long should it be?"* | With memory, the coach knows "it" means a sprint. Without memory (version 1), it has no idea what you mean. |
| 3 | *"Give me an example of a sprint goal."* | The answer stays on topic and builds on the earlier replies. |
 
In `chat_history_app.py`, the **HISTORY** section at the bottom of the page shows the messages saved so far.
 
---
 
## ⚙️ Customising the Coach
 
| What to change | Where |
|---|---|
| **The persona** | The system message in `ChatPromptTemplate.from_messages(...)`. Change "Agile Coach" to another role, such as a Python tutor or a career mentor. |
| **The model** | The `model="..."` value in `ChatOpenAI(...)`. |
| **Creativity** | Add `temperature=0.2` (focused) or `temperature=0.8` (varied) to `ChatOpenAI(...)`. |
| **Session name** | `"session_id": "abc123"`. Every session ID can hold its own separate history if you store histories in a dictionary. |
 
> 💡 The three files don't all use the same model name. Check the `model=` line in each file and set it to a model your account can use.
 
---
 
## 🧯 Troubleshooting
 
| Problem | Fix |
|---|---|
| `openai.OpenAIError: The api_key client option must be set` | Check your `.env` file exists in the project folder, contains `OPENAI_API_KEY=...`, and isn't named `.env.txt`. |
| `AuthenticationError` / 401 | Copy a fresh key and remove extra spaces or quotes. |
| `model_not_found` / "model does not exist" | The model name in the file isn't available to your account. Change `model=` to one you can use. |
| `429` quota or rate-limit error | Wait a moment, or check your usage and billing settings. |
| `ModuleNotFoundError` | Activate your virtual environment and run `pip install -r requirements.txt`. |
| The web app asks nothing after the first answer | Edit the question box and press Enter again. The page re-runs each time. |
| Version 1 forgets what you said | That's by design. Use version 2 or 3 for memory. |
| Memory disappears in the web app | The history lives in the browser session. Refreshing or closing the tab starts a new conversation. |
| `streamlit` not recognised | Use `python -m streamlit run <file>.py`. |
 
### Keep your key private (`.gitignore`)
 
Create a `.gitignore` file containing:
 
```text
.venv/
__pycache__/
*.pyc
.env
```
 
---
 
## ⚠️ Limitations
 
- 🧠 **One shared conversation.** All versions use a single fixed session ID (`abc123`), so there is only one conversation at a time.
- 💾 **Memory isn't saved.** The terminal version loses its history when you close it, and the web version loses it when the page is refreshed.
- 📏 **History grows.** Every message is sent again with each request, so long conversations use more tokens and cost more.
- 🚪 **The terminal chat has no exit command.** Stop it with Ctrl + C.
- 🛡️ **No error handling.** A network or API error stops the app with a traceback.
- 🤖 AI answers can be wrong. Check important advice against official Agile guides.
- 🎓 This is a learning project, not a production application.
 
---
 
## 🗺️ Ideas for Improvement
 
- [ ] Show the conversation as chat bubbles with `st.chat_message` and `st.chat_input`
- [ ] Add a "quit" command and friendly error messages to the terminal version
- [ ] Let users start a new conversation, and keep separate histories per session ID
- [ ] Trim or summarise old messages to control cost
- [ ] Stream answers word by word
- [ ] Use the same model setting in all three files, read from `.env`
- [ ] Add a knowledge base (RAG) with Agile guides and cite sources
- [ ] Deploy the Streamlit app and store the key as a secret
 
---
 
## 📄 License
 
No license is currently specified. Add a `LICENSE` file (for example MIT) before sharing or redistributing the project.
 
---
 
<div align="center">
 
**Built for learning 🎓 · Powered by LangChain 🦜 and OpenAI · Ship small, iterate fast 🏃**
 
⭐ If this project helped you, consider giving it a star!
 
</div>
 
