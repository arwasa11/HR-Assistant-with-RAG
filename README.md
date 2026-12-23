# Internal HR Assistant

An assistant that answers employees' questions about government HR regulations in Arabic or English. It answers from the regulation files only and cites its sources.

## Workflow
Employee question → safety check → intent detection → route → grounded answer

| Intent | Route |
|---|---|
| Policy question | RAG search with cited answer |
| Salary question | `get_salary` tool (function calling) |
| Secondment allowance | `check_secondment` Python rules |
| Secondment request | Demo request, only after explicit confirmation |
| Out of scope | Polite decline |

A LangChain agent chooses between two tools: `search_regulations` and `process_hr_request`.

## Technologies
Python, Google Colab, Groq (`openai/gpt-oss-120b`), LangChain, ChromaDB, Qwen3-Embedding-0.6B, bge-reranker-v2-m3 (GPU runtime only), Pydantic, Gradio.

## Repository contents
- `hr_assistant_rag.ipynb` - the complete notebook
- `data/md/` - the four regulation files
- `evaluation/` - test cases and secondment rule results

## Setup and run
1. Open the notebook in Google Colab.
2. Add your Groq key to Colab Secrets as `GROQ_API_KEY` and enable notebook access.
3. First run: set `UPLOAD = True` to upload the four files from `data/md/`, and `REBUILD_INDEX = True` to build the index. Set both back to `False` afterwards.
4. Run all cells, then open the Gradio link.

Building the index on CPU is slow; a GPU runtime is recommended for the first run.

## Evaluation results
| Test | Result |
|---|---|
| Secondment rules (`check_secondment`), 9 cases | 9/9 passed |
| End-to-end agent questions, 6 cases | 6/6 behaved as expected |

The notebook also contains a golden dataset (14 cases) and an LLM judge (Section 8). That full run has no recorded results yet.

## Limitations
- Covers four regulation files only.
- Request creation is a demo, not connected to a real HR system.
- Needs an internet connection (Groq API).
- The Gradio link is temporary.

## Future improvements
- Run the full evaluation and expand the test cases.
- Add more regulations.
- Run the model locally.
- Deploy with a permanent link.

## Acknowledgment
This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).
