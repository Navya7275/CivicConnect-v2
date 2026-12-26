# CivicConnect

A legal help assistant for India that shows its sources. It is being built to explain Indian law and welfare schemes in plain language, and to check the sections it cites before showing an answer.

> **Status:** in progress. The LangGraph flow, query understanding, citation checking and API work. Search and answer writing are not connected yet, so answers are placeholders for now.

## About this version

This started as a [group project](https://github.com/Navya7275/CivicConnect). I built the LangGraph flow, query understanding, citation checking and API, and my teammates built the rest. I am now continuing it on my own in this repo.

## How it is designed to work

1. **Understand the question.** Work out the topic and the state. If the law differs by state and the user hasn't named one, ask.
2. **Find the law.** Search by meaning and by exact words, then merge the two result lists.
3. **Write the answer** in plain language from the sections found.
4. **Check the citations.** If the answer cites a section that was not found, rewrite it, up to twice. If that fails, mark the answer as unverified.

## Run it

```bash
pip install -r requirements.txt
cp .env.example .env
uvicorn backend.main:app --reload
```

On Windows Command Prompt, use `copy` instead of `cp`. Add your own `GROQ_API_KEY` to the `.env` file.

Open http://localhost:8000/docs to try the API. `GET /health` shows which parts are working.

Run the backend tests (no network or API key needed):

```bash
pytest
```

## Next steps

1. Scrape the legal data again from official government sources, and clean it properly
2. Connect search and answer writing, then test them on questions not used for tuning
3. Deploy a public version
4. Rework the frontend

## Limits

- This is general information, not legal advice.
- It covers only the laws and schemes in its data, not all Indian law.

## Author

Navya Singhal: [GitHub](https://github.com/Navya7275) | [LinkedIn](https://www.linkedin.com/in/navya-singhal-ss7275/)
