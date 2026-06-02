# Utility Bill Usage Extractor ⚡

An agentic application that uses Gemini's multi-modal capabilities to extract structured usage data (time-series) and account metadata from utility bill PDFs.

## 🏗️ Architecture

```mermaid
graph TD
    User([User]) -->|Upload PDF| Streamlit[Streamlit Frontend]
    Streamlit -->|Invoke| Agent[ADK Agent: bill_usage_extractor]
    
    subgraph "Agentic Pipeline (Tools)"
        Agent --> Tool1[Process PDF & Crop Images]
        Tool1 --> Docling[Docling: Markdown Extraction]
        Tool1 --> PyMuPDF[PyMuPDF: Chart Cropping]
        
        Agent --> Tool2[Identify Charts]
        Tool2 --> GeminiV[Gemini Vision: Filter Charts]
        
        Agent --> Tool3[Extract Data]
        Tool3 --> GeminiD[Gemini Vision: Visual Data Extraction]
    end
    
    GeminiD -->|Structured JSON| Agent
    Agent -->|Final Result| Streamlit
    Streamlit -->|Visualize| Charts[Plotly Charts & Data Tables]
```

## 🚀 Features

- **Multi-modal Extraction**: Uses Gemini to "see" and interpret usage charts directly.
- **Intelligent Filtering**: Automatically identifies relevant usage charts while ignoring logos, icons, and summary tables.
- **Cross-Validation**: Validates chart data against text found in the bill to ensure accuracy.
- **Interactive Dashboard**: Built with Streamlit for easy uploading and visualization.
- **Hybrid Processing**: Combines `Docling` for layout analysis and `PyMuPDF` for high-fidelity cropping.

## 🛠️ Setup

### Prerequisites
- Python 3.13+
- [uv](https://github.com/astral-sh/uv) (recommended for dependency management)
- Google Gemini API Key

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd invoice-usage-extractor
   ```

2. **Set up environment variables**:
   Create a `.env` file in the root directory:
   ```env
   GOOGLE_API_KEY=your_gemini_api_key_here
   ```

3. **Install dependencies**:
   Using `uv`:
   ```bash
   uv sync
   ```

## 📖 Usage

Run the Streamlit application:
```bash
uv run streamlit run app.py
```

Open your browser to `http://localhost:8501`, upload a utility bill PDF from the `data/` folder (or your own), and watch the agent process it in real-time.

## 🧠 Workflow Detail

1. **PDF Ingestion**: The system uses `Docling` to extract the full text as Markdown and identify all "Picture" elements.
2. **Surgical Cropping**: `PyMuPDF` crops these elements based on coordinates provided by Docling, filtered by minimum size constraints.
3. **Agentic Reasoning**:
   - **Step A**: The agent scans the Markdown for account details and billing dates.
   - **Step B**: The agent sends cropped images to Gemini to decide which ones are actual usage charts.
   - **Step C**: For each confirmed chart, the agent performs a detailed visual extraction, mapping bars/lines to specific time periods and values.
4. **Validation**: The extracted values are cross-referenced with the Markdown text. If a value appears in both a chart and a text table, it is marked as "Validated".

## 📂 Project Structure

- `app.py`: Streamlit frontend and visualization logic.
- `agent/`:
    - `agent.py`: ADK Agent definition and orchestration.
    - `tools.py`: Implementation of the three core extraction tools.
    - `prompts.py`: Highly optimized prompts for vision-based extraction.
    - `schemas.py`: Pydantic models for structured output.
- `pdf_processor.py`: Logic for layout analysis and image cropping.
- `data/`: Sample utility bills for testing.
- `test_pipeline.py`: CLI script for batch testing and validation.

## ⚖️ License
This project is licensed under the MIT License.
