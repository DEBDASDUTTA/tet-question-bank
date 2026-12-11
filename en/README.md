# Child Development and Pedagogy (CDP) — English MCQ Bank

A structured repository of **1,992 Child Development and Pedagogy (CDP)** multiple-choice questions in English, complete with answer keys and explanations. Ready for direct browsing on GitHub, quiz app integration, or ML/NLP evaluation pipelines.

## Dataset Overview

| Metric | Value |
| --- | --- |
| Total Questions | **1,992** |
| Options per Question | 4 (`A`, `B`, `C`, `D`) |
| Answer Distribution | `A`: 1,102 · `B`: 584 · `C`: 224 · `D`: 82 |
| Explanations Included | Yes (`1,992 / 1,992`) |
| Available Formats | JSON, JSONL, CSV, TXT, and GitHub-rendered Markdown |

## Repository Structure

```text
cdp-mcq-english/
├── .github/
│   └── workflows/
│       └── validate.yml       # CI check to keep all formats synchronized
├── data/
│   ├── cdp_questions.csv      # Tabular format (viewable directly on GitHub)
│   ├── cdp_questions.json     # Standard JSON array
│   ├── cdp_questions.jsonl    # Newline-delimited JSON
│   └── cdp_questions.txt      # Plain-text Q/A/ANS/EXP blocks
├── questions/
│   ├── part_01.md             # Q1–Q200 (collapsible answers)
│   ├── ...
│   └── part_10.md             # Q1801–Q1992 (collapsible answers)
├── scripts/
│   └── validate.py            # Zero-dependency consistency validator
├── .gitattributes
├── .gitignore
└── README.md
```

## Browse Questions on GitHub

Each Markdown part contains up to 200 questions with collapsible `<details>` sections for answers and explanations:

- [Part 01 — Q1–Q200](questions/part_01.md)
- [Part 02 — Q201–Q400](questions/part_02.md)
- [Part 03 — Q401–Q600](questions/part_03.md)
- [Part 04 — Q601–Q800](questions/part_04.md)
- [Part 05 — Q801–Q1000](questions/part_05.md)
- [Part 06 — Q1001–Q1200](questions/part_06.md)
- [Part 07 — Q1201–Q1400](questions/part_07.md)
- [Part 08 — Q1401–Q1600](questions/part_08.md)
- [Part 09 — Q1601–Q1800](questions/part_09.md)
- [Part 10 — Q1801–Q1992](questions/part_10.md)

## Data Formats

### 1. JSON (`data/cdp_questions.json`) & JSONL (`data/cdp_questions.jsonl`)

```json
{
  "id": 1,
  "question": "In Piaget's theory of cognitive development, at which stage does 'Object Permanence' develop?",
  "options": {
    "A": "Sensorimotor stage",
    "B": "Pre-operational stage",
    "C": "Concrete operational stage",
    "D": "Formal operational stage"
  },
  "answer": "A",
  "explanation": "Object permanence develops during the sensorimotor stage, from birth to 2 years of age."
}
```

### 2. CSV (`data/cdp_questions.csv`)

Columns: `id`, `question`, `option_a`, `option_b`, `option_c`, `option_d`, `answer`, `explanation`

### 3. Plain Text (`data/cdp_questions.txt`)

```text
Q: In Piaget's theory of cognitive development, at which stage does 'Object Permanence' develop?
A: Sensorimotor stage
B: Pre-operational stage
C: Concrete operational stage
D: Formal operational stage
ANS: A
EXP: Object permanence develops during the sensorimotor stage, from birth to 2 years of age.
---
```

## Quick Start

### Python

```python
import json

with open("data/cdp_questions.json", "r", encoding="utf-8") as f:
    questions = json.load(f)

print(f"Loaded {len(questions)} questions")
print(questions[0]["question"], "->", questions[0]["answer"])
```

### JavaScript / Node.js

```javascript
import fs from "node:fs";

const questions = JSON.parse(fs.readFileSync("data/cdp_questions.json", "utf8"));
console.log(`Loaded ${questions.length} questions`);
console.log(questions[0].question, "->", questions[0].answer);
```

## Validation

Run the zero-dependency validation suite to verify consistency across all formats:

```bash
python scripts/validate.py
```
