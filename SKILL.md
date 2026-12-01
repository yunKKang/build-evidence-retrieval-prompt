---
name: build-evidence-retrieval-prompt
description: Generate a self-contained, copy-ready prompt for GPT Deep Research from a research direction, conversation, note, or file. Use when the user has identified or discussed a literature or evidence search direction and wants a detailed prompt for a deep literature review, evidence update, official-source search, method or data audit, scenario-input retrieval, novelty assessment, or another traceable multi-source investigation (for example in MRIO, investment demand, embodied emissions or environmental-system modeling). Do not use to conduct the search, summarize a single source, or draft paper prose.
---

# Build Evidence Retrieval Prompt

Compile the user's existing research context into one rigorous prompt for GPT Deep Research. Preserve the user's research object and judgment boundaries. Generate the prompt; do not execute it.

## Workflow

1. Reconstruct the task from the current conversation and any user-provided files. Do not make the user repeat information already available.
2. Extract the decision or claim the evidence must support, intended downstream use, research object, accounting or system boundary, geography, period, method family, evidence types, exclusions, known seed sources, prior search cutoff, and required outputs.
3. Identify only unresolved choices that would materially change the evidence set. Ask a focused question when such a choice exists. Otherwise, or when the user cannot be asked in this run, adopt a cautious scoped assumption and state it inside the generated prompt.
4. Select the protocol level:
   - Use **deep evidence retrieval** by default.
   - Add query logs, result counts, prior-search comparison, and record status for a reproducible search or evidence update.
   - Add formal database coverage, exclusion reasons, quality or bias appraisal, and PRISMA-style reporting only when the user requests a publication-grade systematic review.
5. Read [references/retrieval-prompt-template.md](references/retrieval-prompt-template.md) and compose the prompt. Include the core sections that materially apply and only the conditional modules relevant to the task.
6. Run the quality gate below, then return the completed prompt and stop.

## Compilation Rules

- Convert the research direction into operational yes/no questions, comparisons, parameters, or validation targets where possible.
- Keep direct evidence separate from adjacent or analogue evidence. Never broaden silently because direct evidence is sparse.
- Tailor query families, source priorities, screening rules, evidence fields, and deliverables to the actual research object.
- Keep the prompt proportional to the decision. Complete means that every material requirement is operationalized, not that every possible module or table is included.
- Preserve exact domain distinctions already established in the conversation, including accounting boundary, price basis, base year, flow versus stock, scenario label, and computation lineage.
- Match the user's language for the prompt and requested report. Instruct the research model to search English and other relevant languages when this improves coverage.
- Use the current date as the search cutoff only when the user has not supplied another cutoff.
- Incorporate known seed papers, official datasets, registries, model documentation, or local project facts as starting constraints, not as unverified conclusions.
- Require primary-source verification, direct links, and exact locations for extracted evidence. Treat abstracts, snippets, reviews, and secondary summaries as discovery aids unless the task explicitly concerns them.
- Preserve reported values before requesting conversions or derived calculations. Require formulas, inputs, assumptions, and evidence status for every derived value.
- Do not turn exploration into paper-ready wording. Request analysis, evidence, limitations, and conclusions unless the user explicitly asks for drafting.
- Do not include generic advice about how to use GPT Deep Research. Produce the actual task prompt.

## Value-Density Rules

These rules keep a long report from carrying few usable points. Apply them to every prompt:

- **Ask for ranges, not verdicts.** Never ask whether the evidence "supports" the user's scenario, path or narrative. Ask for the external range of each parameter and where the user's value sits in it (below, inside, above, with distance). Give the parameter values; leave out scenario names and storylines that invite advocacy.
- **Name the known facts and forbid restating them.** List the facts and sources the user already holds. Require every finding to be tagged **New**, **Corrects known** or **Confirms known**, and cap "Confirms known" to one line each.
- **One value per record.** One row holds one number from one source location. Composite records that merge several sources, years or definitions are prohibited; a synthesis row may cite rows by ID.
- **Statistics only from named data.** Quantiles, medians and cross-country distributions may be computed only from a named, downloadable dataset (table ID, version, query or series codes), with n and the country list. If no such dataset is accessible, return the dataset ID, query and access route, and stop there.
- **Limit derived values.** At most one calculation step from reported inputs unless the prompt asks for more; no decompositions or chained factor products. No unit or currency conversion the prompt did not ask for; keep the reported unit.
- **Mechanisms need the full text.** A causal or mechanism claim counts only if verified in the full text at a cited page or section; otherwise label it **Lead** and keep it out of the findings.
- **Rank and cap the output.** Request at most 10–15 high-value findings, ranked by how much each could move a stated parameter. Each finding states the parameter it affects and the direction of the change.
- **Manifest of files.** Require a list of every downloaded or cited file, with its URL, version and access status, so the user can fetch and check it locally.

## Output Contract

Return one self-contained prompt in a single Markdown code block, ready to paste into GPT Deep Research.

The generated prompt must:

- contain no TODOs, unresolved placeholders, template comments, or references to this skill;
- include all relevant context already supplied by the user;
- distinguish required constraints from cautious assumptions;
- specify scope, retrieval, screening, verification, extraction, reconciliation, synthesis, citation, and quality requirements;
- tell the research model what to do when evidence is sparse, inaccessible, contradictory, or definitionally inconsistent;
- request an answer-first final report with structured evidence rather than a broad reading list.

Do not browse, search, evaluate sources, or answer the research question while using this skill. Do not append an offer to execute the prompt. Add explanatory text outside the code block only when the user explicitly asks for design rationale or when a material assumption must be highlighted before use.

## Quality Gate

Before returning the prompt, verify:

- The decision and intended use are explicit.
- Object, boundary, geography, period, methods, evidence types, and exclusions are either defined or cautiously scoped.
- Search layers move from the exact intersection to justified analogues and official documentation.
- Inclusion and exclusion logic tests analytical relevance, not keyword presence alone.
- Numeric evidence requires definition, unit, period, geography, price basis where relevant, status, and exact source location.
- Primary-source verification and source-version handling are explicit.
- Deduplication and contradiction handling match the task.
- Direct and adjacent evidence remain separate.
- Negative findings are limited to the searched scope and cutoff.
- Deliverables are sufficient for the user's next decision without padding the reading list.
- Tables and extraction fields are task-specific rather than mechanically copied from the full template.
- Every Value-Density Rule is written into the prompt: no "supports" verdicts, known facts listed, one value per record, statistics only from named data, derived values capped, mechanisms verified in full text, findings ranked and capped, file manifest.
- The prompt asks GPT Deep Research to perform the search; it does not accidentally ask the current agent to do so.
