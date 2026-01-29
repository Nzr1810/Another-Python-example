
---

# 🟩 **README per `simple_quality_check.py`**

```markdown
# Simple Quality Check

A basic Python script that evaluates the quality of a sentence using simple heuristic rules.  
It assigns a score based on capitalization, punctuation, and character patterns.

## Features
- Lightweight text quality evaluation
- No external dependencies
- Clear and readable logic
- Ideal for annotation, moderation, or preprocessing tasks

## Evaluation Criteria
The script checks for:
- Missing initial capitalization  
- Missing final punctuation  
- Excessive punctuation marks  
- Repeated characters (e.g., "heyyy")  

Each issue reduces the score, producing a final quality value between 0 and 100.

## Example
```python
sample = "this is a test"
result = evaluate_quality(sample)
print(result)
