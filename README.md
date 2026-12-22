# MedVerify AI 🩺

**MedVerify AI** is a research and educational **neuro-symbolic medical calculation and verification prototype**. It combines local vector retrieval (**Sentence Transformers + FAISS**), structured LLM variable extraction (**Groq API + Pydantic**), deterministic Python mathematical execution, and stage-aware error auditing inside an ephemeral **Streamlit** interface.

> **⚠️ Clinical & Safety Disclaimer:**  
> MedVerify AI is strictly a **research and educational prototype**. It is **not** a medical device and is **not** intended for clinical diagnosis, patient monitoring, or treatment decisions. All formulas display verified source references and clinical assumptions, and all outputs require independent review by a qualified healthcare professional.

---

## Key Features

* **Neuro-Symbolic Guardrails:** LLMs are strictly restricted to extracting variables, checking units, and verifying formula alignment—they never invent equations or compute authoritative medical numbers.
* **Local Formula RAG:** Embeds verified formula definitions from `formulas.json` using `all-MiniLM-L6-v2` and builds an in-memory `FAISS` cosine-similarity index at startup (no hosted vector database required).
* **Deterministic Python Math Engine:** Executes authoritative unit conversions, physiological range checks, and step-by-step intermediate calculations.
* **Stage-Aware Error Auditing:** Identifies the exact stage where an issue occurs (Formula Retrieval, Variable Extraction, Unit Validation, Physiological Range Screening, or Arithmetic Precision).
* **Privacy-First Ephemeral Runtime:** Uses zero persistent databases (no PostgreSQL, MongoDB, or disk-saved patient records). Reports (JSON, CSV, PDF) are generated dynamically in RAM for direct download, and session memory can be wiped in one click.

---

## System Architecture

```text
[Streamlit UI (app.py)]
       │
       ├──► Stage 2: Local Formula RAG (rag/embeddings.py + rag/retriever.py)
       │         └─► Retrieves verified formula equation, allowed units, & assumptions from formulas.json
       │
       ├──► Stage 3: Groq Structured Extraction (modules/groq_client.py + modules/extraction.py)
       │         └─► Maps inputs to required variables & validates JSON schema via Pydantic
       │
       ├──► Stage 4A: Deterministic Calculation Engine (modules/calculations.py)
       │         └─► Normalizes units, checks physiological bounds, & executes step-by-step math
       │
       ├──► Stage 4B: Stage-Aware Verification Auditor (modules/verification.py)
       │         └─► Audits formula match, missing variables, units, & independent arithmetic recheck
       │
       └──► Stage 5: In-Memory Report Generator (modules/report_generator.py)
                 └─► Streams JSON, CSV, and PDF (fpdf2) downloads directly from memory
```

---

## Supported Medical Tests

| Medical Test | Formula ID | Required Inputs (Supported Units) | Output Unit | Verified Reference |
| :--- | :--- | :--- | :--- | :--- |
| **Body Mass Index (BMI)** | `bmi_quetelet_v1` | Weight (`kg`, `lb`), Height (`m`, `cm`, `in`) | `kg/m^2` | WHO & CDC Adult BMI Guidelines (Quetelet Index) |
| **Mean Arterial Pressure (MAP)** | `map_standard_v1` | Systolic BP (`mmHg`), Diastolic BP (`mmHg`) | `mmHg` | Guyton and Hall Textbook of Medical Physiology |
| **Creatinine Clearance (Cockcroft–Gault)** | `crcl_cockcroft_gault_v1` | Age (`years`), Sex (`male`/`female`), Weight (`kg`, `lb`), Serum Creatinine (`mg/dL`, `umol/L`) | `mL/min` | Cockcroft DW, Gault MH. *Nephron*. 1976;16(1):31-41 |

*Adding new tests requires only adding an entry to `formulas.json`, registering a deterministic function in `modules/calculations.py`, and adding UI field metadata in `TEST_CONFIGS` inside `app.py`.*

---

## Project Structure

```text
MedVerify-AI/
│
├── app.py                      # Main Streamlit interface & pipeline orchestration
├── formulas.json               # Verified medical formula knowledge base
├── requirements.txt            # Python dependencies
├── README.md                   # Project documentation
├── .gitignore                  # Excludes secrets, caches, virtualenvs, and temporary artifacts
│
├── rag/
│   ├── __init__.py
│   ├── embeddings.py           # SentenceTransformer (all-MiniLM-L6-v2) wrapper
│   └── retriever.py            # Local in-memory FAISS IndexFlatIP retriever
│
├── modules/
│   ├── __init__.py
│   ├── groq_client.py          # Secure Groq API client (env / Colab Secrets)
│   ├── extraction.py           # Pydantic-validated LLM variable extraction
│   ├── calculations.py         # Deterministic unit conversion & formula math engine
│   ├── verification.py         # Multi-stage error detection & arithmetic verification
│   └── report_generator.py     # In-memory JSON, CSV, and PDF report builder
│
└── tests/
    ├── __init__.py
    ├── test_rag.py             # Unit tests for FAISS retrieval & metadata loading
    ├── test_calculations.py    # Unit tests for unit conversions, math, & range guards
    └── test_verification.py    # Unit tests for mismatch, missing variable, & unit error catching
```

---

## Local Installation & Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/MedVerify-AI.git
   cd MedVerify-AI
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # macOS / Linux
   # .venv\Scripts\activate       # Windows
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure your Groq API key:**
   ```bash
   export GROQ_API_KEY="your_groq_api_key_here"
   ```

5. **Run the unit test suite:**
   ```bash
   pytest -v
   ```

6. **Launch the application:**
   ```bash
   streamlit run app.py
   ```

---

## Running in Google Colab

1. Store your Groq API key in **Colab Secrets** (left sidebar key icon) under the name `GROQ_API_KEY` and enable notebook access.
2. Install dependencies (`pip install -r requirements.txt`).
3. Start Streamlit and render it directly via Google Colab's port proxy:

```python
import os
import subprocess
import time
from google.colab import output

APP_DIR = "/content/MedVerify-AI"

subprocess.Popen(
    [
        "streamlit",
        "run",
        "app.py",
        "--server.port",
        "8501",
        "--server.address",
        "0.0.0.0",
        "--server.headless",
        "true",
        "--server.enableCORS",
        "false",
        "--server.enableXsrfProtection",
        "false",
    ],
    cwd=APP_DIR,
    stdout=open("/content/streamlit.log", "wb"),
    stderr=subprocess.STDOUT,
)

time.sleep(5)
print("Open in a new tab:", output.eval_js("google.colab.kernel.proxyPort(8501)"))
output.serve_kernel_port_as_iframe(8501, height=900)
```

---

## Privacy & Security Architecture

* **Zero Persistent Patient Storage:** No relational or NoSQL databases (PostgreSQL, MongoDB, SQLite) are used. Patient inputs exist strictly in `st.session_state` during runtime.
* **One-Click Session Wipe:** Users can immediately clear all displayed inputs and reports using **Clear Current Session Data** in the sidebar.
* **Secret Protection:** `GROQ_API_KEY` is never hardcoded or logged; `.gitignore` excludes `.env`, `secrets.toml`, and generated report artifacts.
* **Third-Party API Notice:** Structured variable extraction transmits anonymized parameter values and units to the Groq API, which is governed by Groq's own transient data-retention policies. Do not enter real Protected Health Information (PHI).

---

## Screenshots (Placeholders)
<img width="910" height="448" alt="Screenshot 2026-12-22 234212" src="https://github.com/user-attachments/assets/41059dd0-a9f2-4ced-a2f8-60db54364094" />

<img width="940" height="419" alt="image" src="https://github.com/user-attachments/assets/21a3d13f-6f15-4e08-889b-687a8864f2f2" />


* `docs/images/01-input-interface.png` — *Dynamic patient input fields, unit selectors, and privacy/clinical safety notices.*
* `docs/images/02-verified-results.png` — *Explainable breakdown showing RAG retrieval, Pydantic JSON extraction, intermediate Python steps, and 4-stage verification status.*
* `docs/images/03-error-detection.png` — *Stage-aware verification halting calculation when missing variables, unsupported units, or physiological contradictions are detected.*
