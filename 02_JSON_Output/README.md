# 02 - JSON Output

The assistant from [01](../01_AI_Assistant/), changed to always answer in JSON (`{"reply": ...}`) using `response_format={"type": "json_object"}` on `gpt-4o-mini`.

```bash
pip install -r requirements.txt
python task_2.py
```

Requires `OPENAI_API_KEY` in the repository-root `.env`. Type `quit` to exit.
