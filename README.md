# Financial-Document-Information-Extraction-using-LLMs
This project applies LLMs and NLP techniques to extract structured information from unstructured financial documents.

Features
- Preprocessing of raw text/PDF financial documents
- Prompt engineering and fine-tuning with Hugging Face Transformers
- Retrieval-Augmented Generation (RAG) for domain-specific accuracy
- Structured output in JSON (borrower details, revenue, liabilities, valuations)
- Model evaluation using Precision, Recall, and F1-score
- Deployed via FastAPI for simple API access

Tech Stack
- Python, PyTorch, Hugging Face Transformers
- spaCy, FAISS
- FastAPI, Pandas, NumPy

How to Run
```bash
git clone https://github.com/your-username/financial-doc-llm-extraction.git
cd financial-doc-llm-extraction
pip install -r requirements.txt
uvicorn src.app:app --reload
