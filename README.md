# Enterprise GenAI Product Lab

A portfolio-ready starter project demonstrating:
- Document-grounded Q&A (lightweight RAG)
- A constrained tool-using assistant
- Baseline input/output guardrails
- Basic retrieval evaluation
- Product requirements and architecture documentation

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and optionally add an OpenAI API key:
```env
OPENAI_API_KEY=your_key_here
OPENAI_MODEL=gpt-4o-mini
```

Run the API:
```bash
uvicorn app.main:app --reload
```

Run the UI in another terminal:
```bash
streamlit run ui/streamlit_app.py
```

API docs: http://127.0.0.1:8000/docs

## Included capabilities

- `POST /chat`: retrieves local Markdown knowledge and optionally generates a grounded answer using OpenAI.
- `POST /agent`: routes a task to a restricted calculator or local knowledge search.
- `POST /guardrails/check`: checks for a small set of prompt-injection phrases.
- `GET /health`: health check.

The retrieval baseline uses transparent keyword matching rather than a vector database, keeping setup simple. See `architecture/system-design.md` and `product-strategy/roadmap.md` for next steps.

## Security

Never commit `.env`, API keys, confidential documents, or customer data. The included guardrails are educational examples, not a production security boundary. Before production use, add authentication, authorization, tenant isolation, audit logging, robust prompt-injection defenses, privacy controls, monitoring, and formal evaluation.

## Tests

```bash
pytest -q
python -m evaluation.evaluate
```

## License
MIT. See `LICENSE`.
