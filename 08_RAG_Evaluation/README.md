# 08 - RAG Evaluation

An evaluation harness for the [07](../07_Story_RAG/) Story RAG pipeline. A 15-question golden set (single-passage, multi-passage and unanswerable) is scored with Ragas faithfulness and context precision plus a custom LLM-as-judge answer-relevancy scorer, which replaced Ragas' version after it hung under async execution.

Result (14 of 15 scored): faithfulness 0.95, answer relevancy 0.91, context precision 0.89.

```bash
pip install -r requirements.txt
python evaluate.py
```

Method, results and findings: [notes.md](notes.md)
