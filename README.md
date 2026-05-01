# 🔍 DeepBrief — Multi-Agent AI Research Assistant

> Autonomously searches the web, reads sources, writes structured reports, and critiques its own output — powered by LangChain, OpenAI, and Tavily.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat&logo=python)
![LangChain](https://img.shields.io/badge/LangChain-0.1+-green?style=flat)
![Streamlit](https://img.shields.io/badge/Streamlit-1.x-red?style=flat&logo=streamlit)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-orange?style=flat&logo=openai)


---

## 📌 Overview

**DeepBrief** is a multi-agent AI system that takes a research topic as input and autonomously produces a scored, structured research report — without any manual intervention.

It orchestrates four specialized agents in a pipeline:

```
User Topic → [Search Agent] → [Reader Agent] → [Writer Chain] → [Critic Chain] → Report
```

Each agent has a single responsibility, making the system modular, explainable, and easy to extend.

---

## ✨ Features

- 🔎 **Live Web Search** — Uses Tavily API to retrieve real-time, relevant web results
- 📄 **Intelligent Web Scraping** — Extracts clean readable text from any URL using BeautifulSoup
- 📝 **Structured Report Generation** — LLM-powered writer produces a well-organized research report
- 🧠 **Self-Critique Loop** — A critic agent scores the report and identifies weaknesses automatically
- 🖥️ **Streamlit UI** — Clean, interactive web interface — no command-line required

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                    DeepBrief                      │
│                                                     │
│  ┌──────────────┐     ┌──────────────────────────┐  │
│  │ Search Agent │────▶│ Tavily Web Search Tool   │  │
│  │ (LangChain)  │     │ Returns URLs + Snippets  │  │
│  └──────┬───────┘     └──────────────────────────┘  │
│         │                                           │
│  ┌──────▼───────┐     ┌──────────────────────────┐  │
│  │ Reader Agent │────▶│ Scrape URL Tool          │  │
│  │ (LangChain)  │     │ BeautifulSoup Extraction │  │
│  └──────┬───────┘     └──────────────────────────┘  │
│         │                                           │
│  ┌──────▼───────┐                                   │
│  │ Writer Chain │────▶  Structured Research Report  │
│  │ (OpenAI LLM) │                                   │
│  └──────┬───────┘                                   │
│         │                                           │
│  ┌──────▼───────┐                                   │
│  │ Critic Chain │────▶  Score + Strengths + Gaps    │
│  │ (OpenAI LLM) │                                   │
│  └──────────────┘                                   │
└─────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
research_multi_agent/
│
├── app.py              # Primary Streamlit UI
├── app2.py             # Alternate Streamlit UI (different theme)
├── agents.py           # Agent & chain definitions (LangChain + OpenAI)
├── tools.py            # Custom tools: web_search, scrape_url
├── requirements.txt    # Python dependencies
└── .env                # API keys (not committed — see setup)
```

---

## ⚙️ How Each Agent Works

### 🔎 Search Agent (`agents.py → build_search_agent`)
A LangChain agent equipped with the `web_search` tool. Given a topic, it queries Tavily and returns the most relevant URLs and content snippets from across the web.

### 📄 Reader Agent (`agents.py → build_reader_agent`)
A LangChain agent equipped with the `scrape_url` tool. It takes a URL from the Search Agent, fetches the page, strips HTML noise (nav, scripts, ads), and returns clean readable text.

### ✍️ Writer Chain (`agents.py → writer_chain`)
An LLM chain (GPT-4) that receives the gathered research content and produces a structured report with introduction, key findings, analysis, and conclusion.

### 🧐 Critic Chain (`agents.py → critic_chain`)
An LLM chain that reviews the generated report and returns:
- A **quality score** (e.g., 0–10)
- **Strengths** of the report
- **Suggested improvements**

### 🛠️ Tools (`tools.py`)
| Tool | Description |
|------|-------------|
| `web_search(query)` | Searches the web via Tavily; returns recent snippets and URLs |
| `scrape_url(url)` | Fetches a URL, strips tags, returns clean text via BeautifulSoup |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- An [OpenAI API key](https://platform.openai.com/account/api-keys)
- A [Tavily API key](https://app.tavily.com/) (free tier available)

### 1. Clone the repository

```bash
git clone https://github.com/koushal1768/DeepBrief.git
cd DeepBrief
```

### 2. Create and activate a virtual environment

```bash
# Create
python -m venv venv

# Activate (Linux/Mac)
source venv/bin/activate

# Activate (Windows PowerShell)
venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set up environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

### 5. Run the app

```bash
streamlit run app.py
```

Open the URL shown in your terminal (usually `http://localhost:8501`) in your browser.

---

## 🖥️ Usage

1. Enter a research topic in the input field (e.g., *"Latest advancements in quantum computing 2024"*)
2. Click **Run Research**
3. Watch the pipeline execute step by step:
   - Search results are fetched
   - A source URL is scraped
   - A structured report is generated
   - The critic evaluates and scores the report
4. Download or copy the final report

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `streamlit` | Web UI framework |
| `langchain`, `langchain-openai` | Agent orchestration and LLM chains |
| `openai` | GPT-4 LLM access |
| `tavily-python` | Real-time web search |
| `requests`, `beautifulsoup4`, `lxml` | Web scraping |
| `python-dotenv` | Load API keys from `.env` |
| `pydantic`, `tiktoken`, `tenacity` | Data validation, token counting, retries |

---

## 🔮 Roadmap

- [ ] Add memory so agents can reference earlier research sessions
- [ ] Support multiple URL scraping per query for richer reports
- [ ] Export reports as PDF or Markdown file
- [ ] Add source citation links inline in generated reports
- [ ] Swap OpenAI for local LLM (Ollama/LLaMA) for offline use

---

## 🙋 Author

**Koushal Patel**  
Final-year MCA student at NIT Raipur  
[LinkedIn](www.linkedin.com/in/koushal-patel-8a7626289) • [GitHub](https://github.com/koushal1768) • [LeetCode](https://leetcode.com/u/koshu1768/)