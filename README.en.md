# CLG (Ciclo Lógico) — AI agent for market intelligence in Brazilian agribusiness

[🇧🇷 Português](README.md) · 🇺🇸 English

> This repository is a **showcase** of my work on CLG. The code is private; this page covers the problem, the architecture and the technical decisions, with no source code and no data.

**Product:** https://ciclologico.com.br · **My role:** lead developer, AI and back end. I was hired to plan and build the product. The idea belongs to the partners of Ciclo Lógico; all the development is mine, and I am the author of every commit in the production repository. · **Period:** January 2026 to present · **Author of this showcase:** [Helder Dombroski](https://www.linkedin.com/in/helder-dombroski-1b61a237/)

## The problem

People who make decisions in agribusiness (when to sell cattle, lock in a corn price, buy inputs) receive prices, news and opinions all day long, but almost never the relationship between them. A simple question such as "is cattle expensive or cheap for this point in the cycle?" requires crossing data on prices, exchange rates and logistics. A language model on its own answers that with generalities, because it does not have the data.

## The solution

CLG is an assistant that receives the question in natural language, through WhatsApp or the web, chooses which tools to call and answers with real market data. It covers live cattle, grains, exchange rates and logistics. Besides on-demand answers, it produces recurring deliverables such as the daily bulletin per commodity and the cattle-cycle indicators.

## What this project demonstrates

| What AI Engineering roles ask for | Where it is in CLG |
|---|---|
| An agent with tool calling | A single agent: the LLM interprets the question and decides which tools to call |
| Designing and maintaining tools for LLMs | About 111 purpose-built tools; they are what replaces a generic answer with a data-backed one |
| Model Context Protocol (MCP) | Its own MCP server |
| Data pipelines | Ingestion and ETL pipelines |
| Evaluation | Backtesting of the forecasting models |
| A system in production | Python and FastAPI back end on an Ubuntu server at DigitalOcean, serving WhatsApp and web |

## Architecture

```mermaid
flowchart LR
    U1["User on WhatsApp"] --> EVO["Evolution API<br/>(WhatsApp gateway)"]
    U2["User on the web"] --> API
    EVO --> API["FastAPI"]

    API --> AG["Single agent"]
    AG <--> LLM["LLMs: Qwen, GPT and Claude Opus<br/>(tool calling)"]
    AG --> TOOLS["Purpose-built tools<br/>(~111 functions)"]
    TOOLS --> DB[("Market data<br/>PostgreSQL 16")]

    FONTES["Market data sources"] --> PIPE["Pipelines<br/>ingestion and ETL"]
    PIPE --> DB

    DB --> BT["Backtesting<br/>of the forecasting models"]
    CLI["MCP clients"] --> MCP["MCP server"]
```

The path of a question: the message reaches FastAPI; the agent sends the LLM the question and the tool descriptions; the LLM returns which tools to call; the tools query the data; the LLM receives the results and writes the answer.

## Technologies and the role of each

| Technology | Role in CLG |
|---|---|
| Python | Language of the back end |
| FastAPI | API that receives messages from WhatsApp and the web |
| LLM with tool calling | Interprets the question, chooses the tools and writes the answer |
| Qwen, GPT (OpenAI) and Claude Opus (Anthropic) | Models used by the agent |
| PostgreSQL 16 | Production database |
| MCP server | A Model Context Protocol server built for the project |
| Evolution API | Inbound and outbound WhatsApp messages |
| DigitalOcean (Ubuntu) | Production server |

## Technical decisions

**The tools are the product.** Without tools, the LLM talks about the market in generic terms. With them, it answers with real data. That is why the agent has about 111 functions the model can call.

**One agent.** The architecture is a single agent with purpose-built tools, rather than several specialised agents.

**Forecasts checked against history.** The project includes backtesting of the forecasting models.

**Versioned database and a planned way back.** Database changes are versioned SQL migrations in the repository, and a rollback tag is created before a risky deployment.

## How it is validated and deployed

- Backtesting of the forecasting models.
- Versioned SQL migrations; the production database is PostgreSQL 16.
- Back end on an Ubuntu server at DigitalOcean.
- A rollback tag created before each risky deployment.

## Code numbers

| Metric | Value | Source |
|---|---|---|
| Assistant tools | about 111 functions | README of the production repository |

## Contact

- Email: helderd@gmail.com
- LinkedIn: https://www.linkedin.com/in/helder-dombroski-1b61a237/
- GitHub: https://github.com/d0mb
