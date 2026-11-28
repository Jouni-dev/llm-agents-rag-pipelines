# 09 - Financial PDF Agent

A two-tool agent that routes each question to the story retriever, a financial PDF retriever, or both. The PDF is parsed with pdfplumber and regex into one labelled chunk per ledger row. Evaluated on 16 questions across 9 metrics: tool accuracy 87.5%, faithfulness 85.9%, answer relevancy 84.4%, exact-match accuracy 100%.

```bash
pip install -r requirements.txt
python financial_retrieval.py   # first run only: builds the financial index
python chat.py                  # interactive CLI
python evaluate.py              # full evaluation
```

Extraction approach, metrics and known issues: [notes.md](notes.md)
