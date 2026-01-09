# ✈️ Aviation Incident Diagnosis Engine

## Overview
This system uses semantic similarity search and Bayesian analysis to diagnose aviation incidents by finding similar historical NTSB reports and identifying probable root causes.

## Project Structure

```
NTSB_Shivy/
├── main_app.py              # Core backend logic (similarity search, diagnosis)
├── streamlit_app.py         # Web UI for the diagnosis engine
├── config.py                # Configuration and file paths
├── requirements.txt         # Python dependencies
│
├── data/
│   ├── raw/                 # Original NTSB data files
│   │   ├── aircraft.xlsx
│   │   ├── engines.xlsx
│   │   ├── events.xlsx
│   │   ├── findings.xlsx
│   │   ├── injury.xlsx
│   │   ├── narratives.xlsx
│   │   └── *.txt           # Event sequence files
│   │
│   ├── processed/          # Generated data files (DO NOT EDIT)
│   │   ├── refined_dataset.json          # Consolidated incident data
│   │   ├── embeddings.npy                # OpenAI embeddings
│   │   ├── embeddings_map.json           # Embedding index + diagnostic data
│   │   └── bayesian_cause_statistics.json # Cause probabilities
│   │
│   └── preprocessing/       # Data pipeline scripts
│       ├── 01_create_refined_dataset.py   # Step 1: Consolidate raw data
│       ├── 2_generate_embeddings.py       # Step 2: Generate embeddings
│       └── 2b_precompute_bayesian_data.py # Step 3: Compute diagnostic data
│
├── tests/                   # Test and analysis scripts
│   ├── test_diagnosis.py
│   ├── quick_test.py
│   ├── analyze_data_distribution.py
│   └── explore_probabilities.py
│
├── docs/                    # Documentation and research
│   ├── Project_plan.md
│   ├── BN-NTSB RESS 2021.pdf
│   └── presentations/
│
├── experiments/             # Experimental versions (not production)
│   ├── llm_agent/          # LLM-based agent experiment
│   └── transformers/       # Alternative approaches
│
└── outputs/                 # Generated outputs (logs, reports, etc.)
```

## Quick Start

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Set Up Environment
Create a `.env` file with your OpenAI API key:
```bash
OPENAI_API_KEY=your-key-here
```

### 3. Run the Application
```bash
streamlit run streamlit_app.py
```

The app will open at http://localhost:8501

## How It Works

### Data Pipeline
1. **01_create_refined_dataset.py**: Loads and consolidates raw NTSB data into a single JSON file
2. **2_generate_embeddings.py**: Generates OpenAI embeddings for all incidents (narratives + findings + events)
3. **2b_precompute_bayesian_data.py**: Extracts root causes from both structured findings and narratives, calculates base probabilities

### Diagnosis System
- **Similarity Search**: Uses cosine similarity to find historically similar incidents
- **Dr. Smith's Weighted Bayesian Approach**: Weights root cause probabilities by similarity scores
- **Event Sequence Visualization**: Shows Mermaid charts of event progressions leading to each cause

### Coverage
- **Total Incidents**: 2,243 NTSB aviation accident reports
- **Diagnostic Coverage**: 58% of incidents (using both structured findings + narrative extraction)
- **Embedding Dimension**: 1,536 (OpenAI text-embedding-3-small)

## Key Features
✅ Real-time similarity-based diagnosis (no MCMC required)  
✅ Combines structured findings + free-text narratives for maximum coverage  
✅ Mermaid flowcharts showing causal event sequences  
✅ Transparent probability calculations with supporting evidence  
✅ Checkpoint/resume system for robust embedding generation  

## Development

### Running Tests
```bash
cd tests
python test_diagnosis.py
```

### Regenerating Data
If you update the raw data files, regenerate processed files:
```bash
cd data/preprocessing
python 01_create_refined_dataset.py
python 2_generate_embeddings.py
python 2b_precompute_bayesian_data.py
```

**Note**: Embedding generation takes ~30-60 minutes and requires OpenAI API credits.

## Configuration
All paths and settings are in `config.py`:
- `DATA_DIR`: Points to `data/processed/`
- `EMBEDDING_MODEL`: Default is `text-embedding-3-small`
- `LLM_MODEL`: Default is `gpt-4o-mini`

## Experiments
The `experiments/` folder contains alternative approaches:
- **llm_agent/**: Uses an LLM agent to generate hypothetical incident reports before diagnosis
- **transformers/**: Older transformer-based approaches

These are not part of the production system.

---

## Academic Context
This project implements a similarity-weighted empirical Bayesian approach for aviation incident diagnosis, inspired by research on Bayesian networks for accident investigation (see `docs/BN-NTSB RESS 2021.pdf`).

The system prioritizes:
- **Speed**: Real-time diagnosis without expensive MCMC sampling
- **Interpretability**: Clear evidence trails showing which historical incidents support each diagnosis
- **Robustness**: Works with incomplete/sparse data by combining multiple data sources
