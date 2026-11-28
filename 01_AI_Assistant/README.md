# 01 - AI Assistant

A terminal chatbot on the OpenAI Chat Completions API (`gpt-3.5-turbo`) with a custom system prompt. The full conversation history is sent on every turn, so the assistant remembers earlier messages.

```bash
pip install -r requirements.txt
python assistant.py
```

Requires `OPENAI_API_KEY` in the repository-root `.env`. Type `quit` to exit.
