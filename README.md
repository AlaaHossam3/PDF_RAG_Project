# PDF RAG with Web Search Fallback

## Setup
1. Install Python 3.10 or later and Jupyter (`pip install notebook`).
2. Keep all these files in one folder.
3. Run `jupyter notebook`, open `pdf_rag_assistant.ipynb`, then choose **Run All**.

## API keys
| Variable | Where to get it |
|---|---|
| `GOOGLE_API_KEY` | Google AI Studio |
| `TAVILY_API_KEY` | tavily.com |

Set them as environment variables, or type them in the hidden prompt.

## Notes
- To use your own PDF, change `PDF_PATH`. The tests in section 9 only fit `sample.pdf`.
- The last cell waits for your questions. Press Enter on an empty line to stop.
- Page numbers are the PDF's page positions (first page = 1), not printed labels.
- The vector store is saved in `chroma_db/`.
