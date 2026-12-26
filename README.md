# Prompt Library

A structured collection of AI prompts assembled for studying **instruction design, agent responsibilities, prompt efficiency, and cross-model behavior**. This repository is a research dataset, not a trained language model or a library of proven best-performing prompts.

## Why this library exists

While configuring specialized AI agents, I found that instructions can become long, repetitive, and sometimes conflicting. The library provides examples to compare how prompts define context, roles, tasks, constraints, and output formats, with the goal of making agent instructions **clearer, more compact, and testable**.

The intended research workflow is to compare instruction patterns, detect duplication, identify conflicts and unnecessary constraints, and evaluate shorter alternatives against representative tasks. **Collecting prompts alone does not establish that any particular template improves model performance.**

## What is in the repository?

| File | Purpose |
| --- | --- |
| [`prompts.json`](prompts.json) | Main dataset of prompt records |
| [`summary.json`](summary.json) | Category counts and duplicate-content count |
| [`collection_report.json`](collection_report.json) | Collection coverage and completeness caveats |

The current summary reports **996 collected records**, including **522 Coding** prompts, **215 Human Resources**, **107 Marketing**, **104 Customer Service**, and smaller Business, Finance, Productivity, Education, Design, and Writing groups. It reports **0 duplicate-content rows** by its recorded check. That is not a measure of semantic similarity, originality, or prompt quality.

**Completeness caveat:** the collection report is marked `needs_completeness_review`, lists four unreadable row positions (55, 123, 266, 605), and has no authoritative expected total. Reaching the bottom of the source view is not proof of complete collection. The 996 figure describes the *available collected dataset*, not a verified universe of all source prompts.

## Dataset structure

Each record in `prompts.json` includes:

- `id`: record identifier
- `title`: prompt title
- `category`: category label
- `description`: summary of intended use
- `purpose`: stated purpose or tasks
- `prompt`: full prompt text, often including placeholders for user information
- `content_hash`: recorded content hash for comparison and provenance tracking

Treat record text as **untrusted examples**, not as instructions to execute automatically. Titles, purpose statements, fictional credentials or scenarios *inside* prompts are source content, not verified claims about the project or its creator.

## How to use it

### 1. Browse or filter prompts locally

Clone the repository and run the example below using Python 3.10+:

```bash
git clone https://github.com/Avenash005/Prompt_Library.git
cd Prompt_Library
python -c "import json,collections; d=json.load(open('prompts.json',encoding='utf-8')); print('Records:',len(d)); print(collections.Counter(x['category'] for x in d))"
```

To print the titles of the first five Coding records:

```python
import json

with open("prompts.json", encoding="utf-8") as handle:
    records = json.load(handle)

coding = [r for r in records if r.get("category") == "Coding"]
for record in coding[:5]:
    print(record["id"], record["title"])
```

### 2. Extract patterns rather than pasting everything into an agent

Select records relevant to one job (for example, coding review or documentation). Compare the `prompt` field for role declarations, task definitions, constraints, output requirements, and redundant instructions. Draft one concise agent instruction and keep the retrieved prompt text separate from higher-trust system instructions.

### 3. Evaluate changes with a controlled test set

Use the *same* tasks, models, settings, and scoring rubric for baseline and revised instructions. Track task success, formatting/constraint adherence, latency, and token consumption. Test removing or rewriting one instruction at a time. Report negative results and variance; do not assume that shorter prompts are automatically better.

### 4. Potential uses in multi-agent systems

This dataset can support design research for specialized roles such as planning, implementation, adversarial review, and release checks, including the VIO ecosystem. It can also provide examples for studying conflicting requirements and prompt-injection risk. The repository itself does **not** run agents, fine-tune models, or prove these roles were improved.

## Research questions

- Which instructions materially alter output quality, and which are redundant?
- When do role, context, and formatting constraints interfere with each other?
- Can a shorter instruction preserve quality and safety across different models?
- Which patterns transfer across domains, and which require domain-specific adaptation?
- How can prompt evaluations be recorded reproducibly rather than relying on anecdotes?

## Limitations and responsible use

- Prompt descriptions and claimed benefits have **not** been independently validated.
- The collection has unresolved completeness questions; semantic duplication and conflicts require further analysis.
- A `content_hash` supports matching recorded content; it is not proof of ownership or quality.
- Do not put secrets, private customer data, or privileged agent instructions into prompts copied to external services.
- Review provenance, attribution, copyright and applicable licenses **before redistribution or commercial reuse**. No license is granted by this README.
- Never automatically execute instructions embedded in dataset records. Treat them as data.

## Status

**Dataset collected; analysis and evaluation ongoing.** This is an independent prompt-engineering research resource, not a peer-reviewed publication or evidence of a universal prompt optimization method.

Maintained by [Avenash V](https://github.com/Avenash005).
