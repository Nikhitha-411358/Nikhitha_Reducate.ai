# Nikhitha_Reducate.ai


# Syllabus Assistant: on-device question answering

Answers questions about a 40+ page university syllabus and shows the page and passage used.
After setup it needs no internet and no API key.

- Model: `qwen3.5:2b` (under 4B parameters; check with `ollama show qwen3.5:2b`)
- Embeddings: `nomic-embed-text`
- Document: CBIT Hyderabad, B.E. AI & Data Science syllabus (R-22 A)

## Run it (aim: under 10 minutes)
1. Install Python 3.10+ and Ollama (https://ollama.com/download).
2. Run:
```
ollama pull qwen3.5:2b
ollama pull nomic-embed-text
pip install -r requirements.txt
python get_document.py
streamlit run app.py
```
The first question builds the index. To use another model, set the `LLM` environment variable.

## Measure it
```
python evaluate.py vector     # before
python evaluate.py hybrid     # after
# grade the two CSVs in eval/ by hand, then:
python summarize.py
```

## Change tested: retrieval method
Vector search only, against vector + BM25 keyword search merged by reciprocal rank fusion.
Hypothesis: syllabi are full of course codes and exact titles, which keyword search matches better.

## Results
Run on: [laptop model, OS, RAM, GPU]

| Metric | Before: vector only | After: hybrid |
|---|---|---|
| Correct (of 25) | [ ] | [ ] |
| Easy (of 10) | [ ] | [ ] |
| Hard (of 10) | [ ] | [ ] |
| Correct refusals (of 5) | [ ] | [ ] |
| Made something up (of 25) | [ ] | [ ] |
| Right page retrieved | [ ] | [ ] |
| Average response time | [ ] | [ ] |
| Peak memory | [ ] | [ ] |

## Three worst failures
| Question | What it answered | Why it failed | What I would fix next |
|---|---|---|---|
| [ ] | [ ] | [ ] | [ ] |
| [ ] | [ ] | [ ] | [ ] |
| [ ] | [ ] | [ ] | [ ] |

## Files
| File | Purpose |
|---|---|
| `app.py` | Web screen: answer plus source passages |
| `rag.py` | PDF reading, chunking, retrieval and model call |
| `get_document.py` | Downloads the syllabus |
| `evaluate.py` | Runs the 25 questions |
| `summarize.py` | Builds the evaluation sheet |
| `eval/questions.csv` | Questions and expected answers |
| `docs/` | University scoring and notes |

## If something fails
- `ollama` not found: restart the terminal after installing.
- Connection refused on port 11434: open the Ollama app, or run `ollama serve`.
- Download fails: open the link printed by `get_document.py` and save the PDF as `data/syllabus.pdf`.
- `qwen3.5:2b` will not pull: run `ollama pull qwen3:1.7b` and set `LLM=qwen3:1.7b` (PowerShell: `$env:LLM="qwen3:1.7b"`).
- After changing the PDF or chunk settings, delete `data/index.json` and `data/index.npy`.

## Known limits
- Tables lose their layout in text extraction, so credit-table questions may fail.
- Refusal depends on the model following the prompt; there is no score threshold.
- One document, English only.

## AI use
Claude (Anthropic) drafted the code, test questions and this README. [State what you ran, checked, changed and graded.]
