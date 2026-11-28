# 04 - Travel Planner

Asks for a destination and trip length, then returns a day-by-day itinerary from `gpt-4o-mini` using a strict JSON schema (`response_format` type `json_schema`). Includes temperature and max-token experiments, settling on 0.7 and 700.

```bash
pip install -r requirements.txt
python travel_planner.py
```

Schema design and parameter experiments: [notes.md](notes.md)
