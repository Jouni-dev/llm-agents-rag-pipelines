# 10 - Multi-Source RAG Agent

A `gpt-4o` agent on the OpenAI Responses API with three tools: a document retriever (Anthropic company corpus), a financial PDF retriever, and OpenAI's hosted `web_search`. It can validate claims from its own corpus against the live web. On a 16-question golden set it scores 100% tool accuracy and 100% exact-match accuracy.

```bash
pip install -r requirements.txt
python financial_retrieval.py   # first run only: builds the financial index
python chat.py                  # interactive CLI
python evaluate.py              # full evaluation
```

Architecture, data flow, evaluation and caveats: [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md)
