# 🏥 Healthcare Question Answering System

This project implements a **Question Answering (QA) system** focused on healthcare-related queries. It leverages **Large Language Models (LLMs)** from Google PaLM, **LangChain** for building the QA pipeline, and **FAISS** for efficient similarity search over a custom knowledge base.

---

## ✨ Features

- 🤖 **Google PaLM Integration** – Utilizes Google PaLM LLM for generating accurate and informative responses.
- 🔗 **LangChain Framework** – Employs LangChain for building a robust and modular QA pipeline.
- ⚡ **FAISS Vector Store** – Enables fast similarity search to retrieve the most relevant answers.
- 📄 **CSV Data Loading** – Loads healthcare questions and answers from a CSV file.
- 🧠 **HuggingFace Embeddings** – Uses `BAAI/bge-large-en` for generating dense vector representations.
- 💻 **Interactive Interface** – Built with `ipywidgets` for seamless interaction inside Jupyter Notebook.

---

## 🗂️ Project Structure

- `llm_code.ipynb` – Main Jupyter Notebook with full implementation and interactive UI.
- `data.csv` – Dataset of healthcare questions and responses (must be placed in `/content/` directory).

---

## ⚙️ Setup & Installation

### ✅ Prerequisites

- Python 3.8+
- Google API Key for Google PaLM

### 📦 Installation Steps

```bash
# Clone the repository
git clone <repository_url>
cd <repository_name>

# Install dependencies
pip install langchain==0.0.284
pip install python-dotenv==1.0.0
pip install streamlit==1.22.0
pip install tiktoken==0.4.0
pip install faiss-cpu==1.7.4
pip install protobuf==3.20.3
pip install chardet==5.0.0
pip install langchain-community==0.0.3
pip install transformers==4.34.0
pip install torch==2.0.1
pip install sentence_transformers
pip install openai ipywidgets
```

### 📁 Prepare Your Data

Ensure you have a `data.csv` file in the `/content/` directory. It must contain two columns: `Question` and `Response`.

**Example:**
```csv
Question,Response
What are the symptoms of COVID-19?,The most common symptoms of COVID-19 are fever, dry cough, and tiredness.
How can I improve my immune system?,Improve your immune system by eating a balanced diet.
```

### 🔐 Configure Google API Key

In the `llm_code.ipynb` notebook, locate and modify:
```python
from langchain.llms import GooglePalm
api_key = "YOUR GOOGLE API KEY"  # Replace with your actual key
llm = GooglePalm(google_api_key=api_key, temperature=0.7)
```

---

## 🚀 Usage

1. Launch Jupyter Notebook or JupyterLab.
2. Open `llm_code.ipynb`.
3. Run each cell in order:
   - Install dependencies
   - Initialize Google PaLM
   - Load `data.csv`
   - Set up embeddings and FAISS vector store
   - Build RetrievalQA chain
   - Interact via `ipywidgets`

### 💬 Interact with the System

- Type your query in the **"Query:"** textbox.
- Click **Submit**.
- The system will display an answer using the closest matches from `data.csv`.

---

## 🧠 How It Works

1. **Dependencies** – Installs required Python packages.
2. **LLM Initialization** – Configures Google PaLM using your API key.
3. **Data Loading** – Reads `data.csv` and treats each row as a document.
4. **Embeddings** – Converts documents into vectors using `BAAI/bge-large-en`.
5. **Vector Store** – Stores vectors in FAISS for fast similarity search.
6. **RetrievalQA** – Uses LangChain to:
   - Embed user query
   - Retrieve similar documents via FAISS
   - Provide context to Google PaLM for generating final answers

If no suitable answer is found, the model will reply: `"I don't know."`

---

## 🛠️ Customization

- **📁 `data.csv`** – Replace with your custom dataset. Ensure column names match.
- **🧪 LLM Parameters** – Tune `temperature` in GooglePalm for response creativity.
- **📝 Prompt Template** – Modify `prompt_template` to change instructions given to the LLM.
