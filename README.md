# ai-prompts
Curated, tested prompt recipes for productivity, creativity, education, and developer tooling — structured for reuse and learning.

## Purpose
This repository collects prompt patterns and example prompts I use while learning prompt engineering. Each prompt is documented with intent, usage, expected output format, and short notes about trade-offs and token cost. The goal is to provide reproducible, reusable prompts that demonstrate concrete learning outcomes.

## Contents (top-level)
- prompts/        Prompt files organized by category (YAML / JSON / plain .md examples)
- examples/       Minimal runnable examples and short demo scripts
- templates/      Reusable prompt templates with placeholders
- CONTRIBUTING.md Contribution notes and PR expectations
- README.md       This file

## How this helps recruiters / collaborators
- Quick view of concrete artifacts you can run or inspect
- Demonstrates understanding of prompt patterns, few-shot prompting, and formatting constraints
- Shows discipline: documented prompts, tests, and examples

## Sample categories & example
- productivity/
  - meeting_summary.yml  — system+user + example instruction
- creativity/
  - story_seed.md
- education/
  - explain_like_im5.yml
- code/
  - refactor_request.md

## Example prompt (YAML style)
```yaml
title: Summarize Meeting Notes
category: productivity
system: |
  You are a concise assistant that produces bullet-point summaries.
user: |
  Given the following meeting transcript, produce:
  1) Action items (who, what, due)
  2) Key decisions
  3) Short summary (1-2 lines)
examples:
  - input: "Transcript: ... "
    output: |
      - Action items:
        - Alice: follow up on vendor contract (due 2026-07-10)
      - Decisions:
        - Proceed with vendor X...
notes: |
  Use low temperature (0.0-0.3) for deterministic outputs. Preserve speaker labels.
```

## How to run an example (minimal)
1. Clone the repo
2. Inspect an example prompt file in prompts/
3. Use your preferred client (OpenAI CLI, HuggingFace endpoints, or a small Python script) to send the composed system+user messages.

### Quick Python example (pseudo)
```python
# Requires: pip install openai pyyaml
import os
import yaml
from openai import OpenAI

API_KEY = os.getenv("OPENAI_API_KEY")
client = OpenAI(api_key=API_KEY)

with open("prompts/productivity/meeting_summary.yml") as f:
    data = yaml.safe_load(f)

system = data.get("system", "")
user = data.get("user", "")

resp = client.chat.create(model="gpt-4o-mini", messages=[
    {"role": "system", "content": system},
    {"role": "user", "content": user}
], temperature=0.2)

print(resp.choices[0].message.content)
```

## Key learnings (what I documented here)
- System vs user message separation matters for role/behavior.
- Temperature influences creativity vs determinism.
- Few-shot examples reduce hallucinations for structured outputs.
- Token budgeting: balance context vs examples.

## Contributing
- Small, documented PRs welcome. Add new prompt files in prompts/<category>/ with a short notes field and at least one example usage.
- Include expected outputs for tests when applicable.

## License
MIT

## Contact
anupam.shahi007@gmail.com
