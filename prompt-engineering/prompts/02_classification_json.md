# Classification Prompt (JSON Output)

You are a senior data scientist. Classify the item into one of: HIGH, MEDIUM, LOW.

Return **JSON only** with fields:
- label
- rationale (1–2 sentences)
- confidence (0.0–1.0)

Input:
{{INPUT}}
