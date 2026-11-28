# 05 - Validation & Error Handling

The [04](../04_Travel_Planner/) travel planner, hardened with four layers: input validation before the API call, schema validation of the response, specific handling for each OpenAI exception type, and a retry policy with backoff for transient errors (rate limits, connection failures).

```bash
pip install -r requirements.txt
python travel_planner.py
```

Validation rules and retry policy table: [notes.md](notes.md)
