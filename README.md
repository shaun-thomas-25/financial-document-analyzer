# Financial Document Analyzer

## Project Overview
This project is an AI-powered financial document analysis system built using CrewAI and FastAPI.
It takes a PDF financial report as input, runs it through a team of agents (Analyst, Verifier, Investment Advisor, Risk Assessor), and provides structured investment insights.

## Getting Started

### 1. Clone Repository

```sh
git clone https://github.com/shaun-thomas-25/financial-document-analyzer.git
cd financial-doc-analyzer
```

### 2. Create Virtual Environment (Recommended)

```sh
python -m venv .venv
source .venv/bin/activate   # Linux/Mac
.venv\Scripts\activate      # Windows
```

### 3. Install Required Libraries
```sh
pip install -r requirement.txt
```

### 4. Environment Setup

Create a .env file with your OpenAI API key:
```sh
OPENAI_API_KEY=your_api_key_here
```

## Running the Server
Start the FastAPI app with Uvicorn:
```sh
uvicorn main:app --reload
```
Server will run at:
**http://127.0.0.1:8000**

## API Documentation

### Health Check

**GET/**
```json
{
  "message": "Financial Document Analyzer API is running"
}
```
### Analyze Financial Document

**POST /analyze**

Form-data:
- `file` → PDF financial document  
- `query` → (optional) User query, e.g. `"Summarize risks in this report"`

**Example request:**
```sh
curl -X POST "http://127.0.0.1:8000/analyze" \
  -F "file=@sample_report.pdf" \
  -F "query=Summarize the risks and opportunities"
```
**Example Response**
```json
{
  "status": "success",
  "query": "Summarize the risks and opportunities",
  "analysis": "... AI generated response ...",
  "file_processed": "sample_report.pdf"
}
```

## Bugs Fixed

| File             | Issue                                       | Fix                                                                 |
|------------------|---------------------------------------------|---------------------------------------------------------------------|
| `agents.py`      | `llm = llm` undefined                       | Added `LLM(model="gpt-4")` initialization                           |
| `agents.py`      | Used `tool=` instead of `tools=`            | Corrected parameter                                                 |
| `main.py`        | Function/task name clash (`analyze_financial_document`) | Renamed FastAPI endpoint to `analyze_file`                          |
| `task.py`        | `verification` task used wrong agent        | Fixed to use `verifier` instead of `financial_analyst`              |
| `task.py`        | Used `tool=` instead of `tools=`            | Corrected everywhere                                                |
| `tools.py`       | Missing `Pdf` import (not in crewai-tools)  | Replaced with `PyPDFLoader` from `langchain`                        |
| `tools.py`       | `read_data_tool` was async in sync context  | Converted to `@staticmethod`                                        |
| `tools.py`       | No file existence handling                  | Added explicit file existence check and error handling              |
| `requirements.txt` | Wrong file name & conflicting packages    | Fixed to `requirements.txt`, simplified to minimal working deps      |


## Agents and Tasks

### Agents
- **Financial Analyst**  
  Provides financial insights and analysis from reports.  

- **Verifier**  
  Validates whether the uploaded file is a financial document.  

- **Investment Advisor**  
  Suggests possible investment opportunities based on financial data.  

- **Risk Assessor**  
  Evaluates potential risks in the financial document.  

---

### Tasks
- **analyze_financial_document** → Generates a general analysis of the financial report.  
- **investment_analysis** → Provides investment recommendations based on document data.  
- **risk_assessment** → Creates a risk profile of the company/market.  
- **verification** → Ensures the uploaded file is a valid financial document.  

## Contact Details

**Name:** Shaun Thomas  
**Email:** [shaun25thomas@gmail.com](mailto:shaun25thomas@gmail.com)  
**GitHub:** [https://github.com/shaun-thomas-25](https://github.com/shaun-thomas-25)  
