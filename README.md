# 🏥 MediCare – Agentic AI Patient Follow-up System

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-LLM-orange)
![GPT OSS](https://img.shields.io/badge/GPT--OSS-120B-blue)
![Agentic AI](https://img.shields.io/badge/Agentic-AI-purple)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458)
![Plotly](https://img.shields.io/badge/Plotly-Visualization-3F4F75)

## 📌 Project Overview

MediCare is an Agentic AI-powered patient follow-up system designed to assist healthcare teams in monitoring patients with chronic diseases, identifying potential clinical risks, analysing missed appointments, and generating prioritised follow-up recommendations.

The system leverages GPT-OSS 120B through the Groq API, native LLM tool calling, and autonomous multi-step agent orchestration to retrieve, analyse, and interpret structured patient data.

Unlike traditional rule-based systems, the agent dynamically selects appropriate tools, evaluates retrieved information, and generates evidence-grounded recommendations.

## 🎯 Problem Statement

Develop an intelligent patient follow-up agent capable of:

- Retrieving and analysing patient-specific clinical information.
- Evaluating laboratory results, vital signs, and clinical history.
- Identifying patients with missed appointments.
- Prioritising patients based on potential clinical risks.
- Generating context-aware follow-up recommendations.
- Autonomously selecting and executing appropriate tools.

### Project Constraint

**The case study requires the complete implementation to be within 250 lines of executable code.**

The solution successfully implements all five case study tasks within **247 lines of executable Python code**, including exploratory data analysis, tool development, LLM integration, agentic orchestration, and patient follow-up analysis.

## 🚀 Key Features

- Autonomous LLM-driven tool selection.
- Native function calling using Groq API.
- Iterative multi-step agentic workflow.
- Patient-specific clinical data retrieval.
- Laboratory results and vital signs analysis.
- Missed appointment identification.
- Risk-based patient prioritisation.
- Clinical evidence grounding and guardrails.
- Invalid clinical data detection.
- Interactive data visualisation using Plotly.

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User Query] --> B[AI Patient Follow-up Agent]
    B --> C[GPT-OSS 120B - Groq API]
    C --> D{Tool Calling Required?}
    D -->|Yes| E[Native Tool Calling]
    E --> F[Six Python Tools]
    F --> G[Pandas Data Processing]
    G --> H[Patient Dataset]
    H --> I[Structured Tool Results]
    I --> C
    D -->|No| J[Clinical Risk Assessment]
    J --> K[Prioritised Follow-up Recommendations]
    K --> L[Healthcare Professional Review]
```

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| GPT-OSS 120B | Large language model |
| Groq API | LLM inference and native tool calling |
| Pandas | Data processing and analysis |
| Plotly | Interactive data visualisation |
| JSON | Structured tool inputs and outputs |
| Jupyter Notebook | Development and execution |
| Prompt Engineering | Agent instructions and clinical guardrails |

## 📊 Dataset

The project uses a structured healthcare dataset containing **100 patient records and 18 features**.

The dataset includes:

- Patient demographics and identifiers.
- Chronic disease diagnoses.
- Prescribed medications.
- Laboratory tests and results.
- Vital signs.
- Clinical notes.
- Visit history and missed appointments.

**Dataset:** `patient_data.csv`

## 🧠 Agentic AI Workflow

1. Receive a patient-related query.
2. Pass the query and available tool definitions to the LLM.
3. Allow the LLM to autonomously select appropriate tools.
4. Execute the selected Python functions.
5. Return structured tool results to the LLM.
6. Repeat tool execution when additional evidence is required.
7. Generate evidence-grounded insights and follow-up recommendations.

The workflow is dynamic and does not rely on a predefined tool execution sequence.

## 🔧 Implementation

### Task 1: Exploratory Data Analysis

- Analyse patient records and chronic disease distributions.
- Identify missing or invalid clinical values.
- Analyse missed appointments.
- Generate interactive Plotly visualisations.

### Task 2: Agent Tool Development

- Develop six Python-based tools for clinical data retrieval and analysis.
- Define structured function schemas for native LLM tool calling.
- Return structured results for LLM interpretation.

### Task 3: Agentic Loop Implementation

- Integrate GPT-OSS 120B through the Groq API.
- Implement autonomous tool selection and execution.
- Maintain conversation and tool-response context.
- Support iterative multi-step agent execution.

### Task 4: Single Patient Analysis

- Perform comprehensive clinical analysis of patient `P0001`.
- Autonomously invoke five tools to retrieve relevant clinical evidence.
- Identify potential clinical risks and generate follow-up recommendations.

### Task 5: Missed Appointment Follow-up

- Identify all 15 unique patients with missed appointments.
- Analyse available clinical information.
- Categorise patients into four follow-up priority levels.
- Generate risk-based follow-up recommendations.

## 📈 Results and Achievements

| Metric | Result |
|---|---|
| Patient records | 100 |
| Dataset features | 18 |
| Python agent tools | 6 |
| Case study tasks completed | 5/5 |
| Tools invoked for P0001 analysis | 5 |
| Unique missed-appointment patients identified | 15/15 |
| Follow-up priority categories | 4 |
| Maximum permitted code lines | 250 |
| Actual executable code lines | **247** |
| LLM | GPT-OSS 120B |
| Inference provider | Groq |

### Key Achievements

- Successfully implemented all five case study requirements within the 250-line code constraint.
- Developed a lightweight agentic workflow with autonomous multi-step tool calling.
- Identified all 15 unique patients with missed appointments.
- Generated risk-based patient prioritisation.
- Detected invalid blood pressure measurements.
- Incorporated clinical evidence grounding to minimise unsupported recommendations.

## 💡 Technical Design Decisions

- **Native LLM Tool Calling:** Utilised Groq's native function-calling capabilities for dynamic tool selection and execution.
- **Framework-Independent Orchestration:** Implemented the agentic loop directly in Python without LangChain or LangGraph, reducing dependencies and code complexity.
- **Structured Data Retrieval:** Used Pandas-based tools instead of RAG, embeddings, or vector databases, as the patient dataset is structured.
- **Code Optimisation:** Designed a lightweight implementation to satisfy the strict 250-line executable code constraint.
- **Prompt Engineering:** Implemented clinical guardrails and evidence-grounded instructions without additional model training or fine-tuning.
- **Minimal Infrastructure:** Implemented the solution using the Groq API without requiring Azure OpenAI or additional Azure resources.

## 📂 Repository Structure

```text
MediCare-Agentic-AI/
│
├── MediCare_Agent.ipynb
├── patient_data.csv
├── .env
├── requirements.txt
└── README.md
```

## 🛠️ Installation and Setup

### Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/MediCare-Agentic-AI.git

cd MediCare-Agentic-AI
```

### Install Dependencies

```bash
pip install groq pandas plotly jupyter
```

### Configure Groq API Key

Generate an API key from https://console.groq.com/keys.

**Windows PowerShell:**

```powershell
$env:GROQ_API_KEY="your_api_key"
```

**Linux/macOS:**

```bash
export GROQ_API_KEY="your_api_key"
```

### Run the Notebook

```bash
jupyter notebook
```

Open `MediCare_Agent.ipynb` and execute all cells sequentially.

## 💬 Example Queries

- What is your role as a patient follow-up agent?
- Analyse patient P0001 and identify potential clinical risks.
- Identify all patients who have missed their appointments.
- Prioritise patients who require immediate follow-up.
- Generate follow-up recommendations based on available clinical evidence.

## 🔮 Future Enhancements

- Integration with Electronic Health Records (EHR).
- Multimodal RAG for medical reports and clinical documents.
- Medical guideline retrieval with source citations.
- Automated agent evaluation and hallucination monitoring.
- Human-in-the-loop approval workflows.
- FastAPI backend and Streamlit dashboard.
- Production-grade security, monitoring, and deployment.

## ⚠️ Disclaimer

This project is developed for educational and technical demonstration purposes. The results demonstrate functional performance on the supplied dataset, not independently validated clinical accuracy. All clinical recommendations require review by qualified healthcare professionals.

## 👨‍💻 Author

**Rajasekhara Reddy**

AI/ML | Generative AI | Agentic AI | Data Science

---

⭐ If you find this project useful, consider starring the repository.
