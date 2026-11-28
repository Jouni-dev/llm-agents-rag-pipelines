# 07 - Story RAG

A retrieval-augmented generation pipeline built from scratch over a short story: overlapping chunks, `text-embedding-3-small` embeddings, cosine similarity, a persistent ChromaDB store, and a `search_story` tool the model calls only when it needs the story.

```bash
pip install -r requirements.txt
python story_rag.py
```

The ChromaDB index is built automatically on first run. Design questions and answers for each stage: [notes.md](notes.md)
