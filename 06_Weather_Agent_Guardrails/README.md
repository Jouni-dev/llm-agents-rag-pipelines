# 06 - Weather Agent with Guardrails

A weather chatbot that uses tool calling to fetch live data from the OpenWeatherMap API. An input guardrail (an LLM classifier) rejects off-topic questions before they reach the agent, and an output guardrail checks that each answer is actually about weather. Responses follow a strict JSON schema.

```bash
pip install -r requirements.txt
python guardrails_lab.py
```

Requires `OPENAI_API_KEY` and `OPENWEATHER_API_KEY` in the repository-root `.env`. Type `quit` to exit.
