# 📈 Stock Picker AI Crew (CrewAI Multi-Agent System)

## 📌 Overview
**Stock Picker AI Crew** is a multi-agent AI system built using **CrewAI**, designed to automatically identify trending companies in a selected sector, research them, and select the best investment opportunity based on market position, future outlook, and investment potential.

This project demonstrates how multiple AI agents collaborate in a structured workflow using:

- Real-time online search tools  
- Hierarchical task delegation (Manager agent)  
- Structured JSON outputs (Pydantic models)  
- Long-term and short-term memory storage  
- Push notification support (Pushover)  

---

## ✨ Key Features

- Finds trending companies in a chosen sector (e.g., Technology)
- Performs online research using real-time web search
- Generates structured research reports in JSON format
- Picks the best company for investment with clear reasoning
- Saves decision in a Markdown report
- Sends a push notification with the final decision
- Uses Short-Term, Entity, and Long-Term memory to reduce repetition
- Hierarchical multi-agent workflow using a Manager agent

---

## 🧠 How the System Works
The workflow is executed in three stages, controlled by a **Manager Agent** using hierarchical delegation.

---

### 1️⃣ Trending Company Finder
This agent scans the latest financial news and identifies trending companies in the given sector.

📌 Output saved to:

- `output/trending_companies.json`

Example output:

```json
{
  "companies": [
    {
      "name": "Microsoft",
      "ticker": "MSFT",
      "reason": "Microsoft is trending due to..."
    }
  ]
}
```

---

### 2️⃣ Financial Researcher
This agent receives the trending companies list and performs deeper research on each company.

It generates structured analysis including:

- Market position
- Future outlook
- Investment potential

📌 Output saved to:

- `output/research_report.json`

Example output:

```json
{
  "research_list": [
    {
      "name": "Microsoft",
      "market_position": "...",
      "future_outlook": "...",
      "investment_potential": "..."
    }
  ]
}
```

---

### 3️⃣ Stock Picker
This agent reviews the research report and selects the best company for investment.

It produces:

- Selected company
- Short rationale
- Detailed report explaining why it was selected
- Why other companies were not selected

It also sends a push notification to the user.

📌 Output saved to:

- `output/decision.md`

Example output:

```md
### Selected Company: Microsoft (MSFT)

Reason:
- Strong market position
- Strong growth outlook
- Stable investment potential
```

---

## 👑 Manager Agent (Hierarchical Execution)

This project runs in hierarchical mode:

```python
process = Process.hierarchical
```

**Meaning:**

- The **Manager agent** coordinates and delegates tasks  
- Agents work like a team under supervision  
- Results flow automatically from one task to the next  

---

## 🗺️ Workflow Diagram

<p align="center">
  <img src="assets/stock_picker_flowchart.png" width="800"/>
</p>

---


## 🧩 Agents and Their Roles

The system contains 4 AI agents:

| Agent | Role |
|------|------|
| Trending Company Finder | Finds companies trending in the news |
| Financial Researcher | Performs deep financial research |
| Stock Picker | Selects the best company for investment |
| Manager | Delegates tasks and controls workflow |

All agents are defined in:

- `src/stock_picker_test/config/agents.yaml`

---

## 🗂️ Tasks Pipeline

Tasks are defined in:

- `src/stock_picker_test/config/tasks.yaml`

The workflow includes:

1. `find_trending_companies`
2. `research_trending_companies`
3. `pick_best_company`

Each task has its own expected output format and output file.

---

## 🧠 Memory System (Important Feature)

This project uses CrewAI memory capabilities to improve decision-making and reduce repetitive outputs.

---

### 🟦 Long-Term Memory (Persistent Across Executions)

Stored in a SQLite database.

📌 File:

- `memory/long_term_memory_storage.db`

This memory remembers past executions across sessions, such as:

- Previously selected companies
- Stored decision patterns
- Avoiding repetitive investment choices

---

### 🟩 Short-Term Memory (RAG / Vector Database)

Stored using Chroma Vector DB (SQLite + binary files).

📌 Files:

- `memory/chroma.sqlite3`
- binary folders such as `13FEB...` containing:
  - `data_level0.bin`
  - `header.bin`
  - `link_lists.bin`
  - `links.bin`

Short-term memory stores contextual information temporarily during execution.

---

### 🟨 Entity Memory

Entity memory tracks important entities such as:

- Company names
- Tickers
- Key financial terms

It helps the system recognize repeated companies and avoid selecting the same company frequently.

---

## 📂 Output Files

After running the project, the following files are generated:

| Output File | Description |
|------------|-------------|
| `output/trending_companies.json` | List of trending companies |
| `output/research_report.json` | Detailed structured research |
| `output/decision.md` | Final investment decision report |

---

## ⚙️ Installation

### Requirements

- Python >= 3.10 and < 3.14
- OpenAI API Key
- Serper API Key (Google Search API)
- Pushover credentials (for push notifications)

This project uses **UV** for dependency management.

---

### Install UV

```bash
pip install uv
```

---

### Install Dependencies

From the root project folder:

```bash
crewai install
```

---

## 🔑 Environment Variables

Create a `.env` file in the root folder and add:

```env
OPENAI_API_KEY=your_openai_key_here
SERPER_API_KEY=your_serper_key_here

PUSHOVER_USER=your_pushover_user_key_here
PUSHOVER_TOKEN=your_pushover_app_token_here
```

---

## ▶️ Running the Project

To run the full multi-agent workflow:

```bash
crewai run
```

This command will:

1. Search trending companies  
2. Research them online  
3. Pick the best investment opportunity  
4. Save all outputs into the `output/` folder  
5. Send a push notification  

---

## 🏗️ Project Structure

```text
stock_picker/
│── src/
│   └── stock_picker_test/
│       ├── config/
│       │   ├── agents.yaml
│       │   └── tasks.yaml
│       ├── tools/
│       │   └── push_tool.py
│       ├── crew.py
│       └── main.py
│
│── memory/
│   ├── long_term_memory_storage.db
│   ├── chroma.sqlite3
│   └── (vector storage binary files)
│
│── output/
│   ├── trending_companies.json
│   ├── research_report.json
│   └── decision.md
│
│── pyproject.toml
│── README.md
│── .env.example
```

---

## 🛠️ Customization

### Change the Sector

Modify the input inside `main.py`:

```python
inputs = {
    'sector': 'Technology'
}
```

Examples:

- Healthcare
- Finance
- Energy
- AI
- Crypto

---

### Change Models

Edit:

- `src/stock_picker_test/config/agents.yaml`

Example:

```yaml
llm: openai/gpt-4o-mini
```

---

### Add More Agents / Tasks

To extend the system:

- Update `agents.yaml`
- Update `tasks.yaml`
- Implement logic inside `crew.py`

---

## 🚀 Future Improvements

- Add financial ratio calculations (P/E, EPS, revenue growth)
- Support multi-sector comparison

---

## 📌 Technologies Used

- Python 3.10+
- CrewAI
- OpenAI GPT Models (GPT-4o / GPT-4o-mini)
- SerperDevTool (Google Search API)
- Pydantic (structured validation)
- SQLite (long-term memory storage)
- Chroma Vector Database (short-term memory / RAG)
- Pushover API (push notifications)

---

