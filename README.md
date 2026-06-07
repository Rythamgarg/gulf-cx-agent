# Gulf CX Intelligence Agent

> A multi-agent AI system that analyses the customer experience quality of any UAE enterprise using public data sources.

## What It Does

Enter a UAE company name and the system deploys four specialised AI agents that work in parallel to build a complete picture of the company's customer experience posture. The agents scrape and analyse app store reviews (supporting both Arabic and English), social media complaints, and public job postings to infer technology investments and CX priorities. An LLM synthesis layer then distils all findings into a structured CX gap brief that includes a maturity score, key pain points, and actionable AI opportunity recommendations. The final output is an interactive Streamlit dashboard where stakeholders can explore the data, drill into individual signals, and export the brief.

## Architecture

```
                         ┌─────────────────────┐
                         │    Company Name      │
                         │    (User Input)      │
                         └─────────┬───────────┘
                                   │
                 ┌─────────────────┼─────────────────┐
                 │                 │                  │
                 ▼                 ▼                  ▼
    ┌────────────────┐ ┌───────────────────┐ ┌───────────────────┐
    │  Agent 1:      │ │  Agent 2:         │ │  Agent 3:         │
    │  App Reviews   │ │  Social           │ │  Tech Stack &     │
    │  (Google Play  │ │  Complaints       │ │  Job Postings     │
    │  & App Store,  │ │  (Twitter/X,      │ │  (LinkedIn,       │
    │  AR + EN)      │ │  Reddit, forums)  │ │  GulfTalent,      │
    │                │ │                   │ │  Bayt.com)        │
    └───────┬────────┘ └────────┬──────────┘ └────────┬──────────┘
            │                   │                     │
            └───────────────────┼─────────────────────┘
                                │
                                ▼
                   ┌────────────────────────┐
                   │  Agent 4:              │
                   │  LLM Synthesis         │
                   │  (CX Gap Brief,        │
                   │   Maturity Score,      │
                   │   AI Opportunities)    │
                   └────────────┬───────────┘
                                │
                                ▼
                   ┌────────────────────────┐
                   │  Streamlit Dashboard   │
                   │  (Interactive UI)      │
                   └────────────────────────┘
```

## Tech Stack

| Dependency | Purpose |
|---|---|
| **LangChain / LangGraph** | Orchestrates the multi-agent pipeline with stateful, graph-based workflows |
| **OpenAI GPT-4** | Powers sentiment analysis, synthesis, and CX gap brief generation |
| **Streamlit** | Provides the interactive dashboard UI for exploring results |
| **google-play-scraper** | Scrapes Google Play Store reviews in bulk with language filtering |
| **app-store-scraper** | Retrieves Apple App Store reviews and ratings |
| **Tweepy** | Collects social media complaints and brand mentions from Twitter/X |
| **BeautifulSoup4** | Parses HTML from job boards and forums for structured data extraction |
| **Requests** | Handles HTTP calls to public APIs and web pages |
| **ChromaDB** | Stores vectorised review embeddings for semantic search and deduplication |
| **Pandas** | Structures and transforms scraped data for analysis and display |
| **Plotly** | Renders interactive charts and visualisations in the dashboard |
| **python-dotenv** | Loads API keys and config from `.env` files securely |

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/Rythamgarg/gulf-cx-agent.git
cd gulf-cx-agent
```

### 2. Create a virtual environment

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and replace `your_key_here` with your OpenAI API key.

### 5. Run the dashboard

```bash
streamlit run dashboard/app.py
```

The dashboard will open at `http://localhost:8501`.

## Example Output

> **Screenshot coming soon**

The dashboard displays a company-level CX scorecard with:
- An overall CX maturity score (1–5 scale) with a breakdown by category
- Sentiment distribution across app store reviews (Arabic and English)
- Top recurring complaint themes from social media
- Inferred tech stack and CX tool adoption based on job postings
- AI opportunity recommendations ranked by estimated impact

## Why I Built This

After years of deploying contact center transformations and conversational AI platforms for Fortune 500 clients, I kept seeing the same pattern across the Gulf region — companies investing heavily in CX technology but lacking a data-driven view of where their actual experience gaps sit. The insights were always there in public data (app reviews, social complaints, hiring signals) but no one was connecting the dots systematically. I built this tool to automate that analysis, giving CX leaders a rapid, AI-generated diagnostic of any UAE enterprise's customer experience posture so they can prioritise investments where they matter most.

## Roadmap

- [ ] Add competitor comparison mode
- [ ] Arabic sentiment scoring with CAMeL Tools
- [ ] Export CX brief as PDF
- [ ] Add UAE bank benchmark dataset

## License

MIT
