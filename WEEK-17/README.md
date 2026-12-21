# Week 17: RAG Endpoint with Grounded Generation & Citations

Build the RAG endpoint with context construction, grounded generation, and citations.

## Run in VS Code Terminal

```powershell
pip install -r requirements.txt
python main.py
```

Open `http://127.0.0.1:8000/docs` and test POST `/ask`:

```json
{
  "question": "What is retrieval augmented generation?",
  "k": 3
}
```
