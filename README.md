# Prompt-Improved Logo Generation and a TOEFL Writing Reflection Loop

Two small generative-AI experiments built with LangChain:

1. **Logo generation**: an LLM rewrites a short brief into a detailed image prompt, then an image model generates logos from both prompts so they can be compared.
2. **TOEFL writing assistant**: a writer LLM and a rater LLM take turns in a **reflection loop** until a judge accepts the essay.


---

## Part 1 – Logo generation

**Brief:** logo for *NextGrow* (greenhouses and farming) for farmers, green and earthy tones, greenhouse or leaf symbol.

**Steps**

1. An LLM acts as a creative director and expands the brief into a detailed prompt (style, lighting and mood, composition, symbol placement, things to avoid, technical parameters).
2. The image model `imagen-4.0-ultra-generate-001` (1024×1024) generates one logo from the original prompt (`image.png`) and one from the improved prompt (`image-improved.png`).
3. The two results are compared.

**Improved prompt produced by the LLM (summary):** a minimalistic 3D logo, rich green and earthy brown palette, a centered greenhouse silhouette combined with a stylized leaf, clean background, no clutter.

> Add `image.png` and `image-improved.png` to this folder and show them here:
>
> | Original prompt | Improved prompt |
> |---|---|
> | ![original](image.png) | ![improved](image-improved.png) |

## Part 2 – TOEFL writing assistant with a reflection loop

```
topic ─► Writer LLM ─► essay ─► Rater LLM (TOEFL rubric, JSON feedback)
              ▲                          │
              │                          ▼
              └──── feedback ◄──── Judge (agree: yes / no)
                                         │ yes
                                         ▼
                                   accepted essay
```

| Role | What it does |
|------|--------------|
| Writer | Writes a 150–300 word essay that sounds like a typical TOEFL test taker (target 18–22 / 30), then revises it when given feedback |
| Rater | Scores the essay 0–5 with the TOEFL rubric and returns JSON: `score`, `strengths`, `weaknesses`, `suggestions`, `naturalness_suggestions` |
| Judge | Structured output (`Judge.agreement`: yes/no) that decides whether to stop |

The loop runs for at most 5 attempts. The message history is passed with the roles swapped (`ai` ↔ `human`) so that each model sees the other's text as the conversation partner.

**Topic used:** "Do you agree or disagree: it is better to live in a small town than in a big city?"

**Result:** the first essay received a score of 4 from the rater, the judge answered "yes", and the loop stopped after attempt 1.

## Getting started

```bash
pip install langchain-openai langchain-core openai pydantic ipython
export OPENAI_API_KEY="your-key"
export OPENAI_BASE_URL="https://api.gapgpt.app/v1"
```

Run `Vision-And_Reflection.ipynb` from top to bottom.

## Concepts demonstrated

- Prompt improvement with an LLM
- Image generation through an OpenAI-compatible API (base64 output)
- Reflection / critique loops
- Role swapping in message histories
- Structured output with Pydantic

## Project structure

```
.
├── Vision-And_Reflection.ipynb
├── image.png               # logo from the original prompt
├── image-improved.png      # logo from the improved prompt
└── README.md
```

## Known limitations

- The judge sees only the feedback, not the essay, and has no explicit acceptance rule (for example "score ≥ 4").
- The rater's JSON output is kept as text and is not parsed.
- The improved prompt contains Midjourney-style flags (`--ar`, `--v`) that Imagen may not understand.

## Security note

Never commit API keys. If a key was ever shared in a notebook, revoke it and create a new one.
