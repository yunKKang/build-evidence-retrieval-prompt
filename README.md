# build-evidence-retrieval-prompt

An agent skill (Claude Code / Codex `SKILL.md` format) that turns a research direction already discussed in a conversation into one self-contained, copy-ready prompt for **GPT Deep Research**. It writes the prompt; it does not run the search.

The generated prompt covers the decision the evidence must support, the research boundary, layered retrieval (exact intersection → synonyms → method analogues → official data → citation chaining), source hierarchy, screening, verification and extraction fields, deduplication and reconciliation, and an answer-first report. Value-density rules keep the report usable: ranges instead of "supports" verdicts, known facts listed and not restated, one value per record, statistics only from named datasets, capped derived values, ranked and capped findings, and a file manifest.

## Install

Copy this folder into your skills directory:

- Claude Code: `~/.claude/skills/build-evidence-retrieval-prompt/`
- Codex: `~/.agents/skills/build-evidence-retrieval-prompt/`

Then ask, for example: "Turn this research direction into a GPT Deep Research prompt."

## Files

- `SKILL.md` — workflow, compilation rules, value-density rules, output contract, quality gate
- `references/retrieval-prompt-template.md` — the prompt specification the skill composes from
- `agents/openai.yaml` — display metadata for Codex

## Notes

- The output caps findings at 10–15 and derived calculations at one step. For broad field-mapping reviews, raise these limits in your request.
- License: MIT.
