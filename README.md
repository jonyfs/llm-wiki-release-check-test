# llm-wiki-release-check-test

A notebook that an AI assistant writes and keeps up to date, built from the
[LLM Wiki Template](https://github.com/jonyfs/llm-wiki-template).

- `raw/` holds your sources. The assistant reads them and never edits them.
- `wiki/` holds the linked markdown pages the assistant writes. Start at `wiki/index.md`.
- `AGENTS.md` and `.agents/skills/` tell the assistant how to ingest, answer, check and clean up.

## First steps

Open this folder with your assistant, then run the skills from its prompt:

1. Add a source: `/wiki-ingest <path or link>`. It asks before saving a copy in `raw/`.
2. Ask a question: `/wiki-query What does the wiki say about ...?`
3. Now and then: `/wiki-lint`.
4. To get the template's newer skills and scripts later: `/wiki-update`.

If your assistant has no slash commands, name the skill in a sentence, such as "Use wiki-ingest on <file>."
