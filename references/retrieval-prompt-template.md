# GPT Deep Research Prompt Specification

Use this specification to compose a task-specific prompt. Write the prompt as direct instructions to GPT Deep Research. Fill every applicable element from the conversation, omit inapplicable conditional modules, and remove all drafting cues before delivery.

## Contents

1. Task and decision
2. Research boundary
3. Layered retrieval
4. Source hierarchy
5. Screening
6. Verification and extraction
7. Deduplication and reconciliation
8. Deliverables
9. Conditional modules
10. Final integrity rules

## 1. Task and decision

Open with a compact statement containing:

- the research question or evidence direction;
- the decision, claim, model input, validation need, or novelty judgment the result must support;
- the intended downstream use;
- the requested report language and search cutoff.

Tell the research model to build an auditable evidence chain rather than a broad reading list. If the user is still exploring, explicitly prohibit unsolicited paper-ready drafting.

## 2. Research boundary

Define, as applicable:

- object or phenomenon;
- accounting, system, model, or causal boundary;
- geography and aggregation level;
- historical period, scenario horizon, and base or price year;
- method family and admissible analogues;
- eligible evidence types;
- explicit exclusions;
- known seed sources and facts that need verification;
- what counts as a usable result.

Label assumptions as assumptions. Require direct evidence and adjacent evidence to be reported separately, with a precise statement of what each adjacent item can and cannot support.

## 3. Layered retrieval

Require multiple query families, moving from the narrow core outward:

1. Exact intersection of the object, method, boundary, and outcome.
2. Synonyms, abbreviations, spelling variants, and domain-specific accounting language.
3. Structurally valid method analogues.
4. Official statistics, datasets, registries, standards, and model documentation.
5. Backward and forward citation chaining from verified seeds.

Ask for negative terms only when they exclude a recurring false-positive class. Require queries in English and other relevant languages when justified. For reproducible mode, require database or source, exact query, search date, filters, and result count.

## 4. Source hierarchy

Use this default priority, adapting named source families to the domain:

1. Original peer-reviewed work, supplement, and underlying repository or dataset.
2. Official statistical agency, government, intergovernmental organization, standards body, registry, or model documentation.
3. Transparent technical report with identifiable authorship and methods.
4. Review article for discovery and field mapping.
5. Secondary summary only as a lead.

Require important claims and numbers to resolve to the closest accessible primary source. Prohibit treating snippets, AI summaries, abstracts, news items, and database landing pages as full verification.

## 5. Screening

Require each retained item to contribute to at least one task-specific analytical role, such as:

- defining the boundary or positioning the method;
- providing an extractable demand, structure, technology, energy, material, emissions, or socioeconomic input;
- providing a validation endpoint, rate, range, or scenario result;
- supporting a defensible novelty, feasibility, or evidence-gap judgment.

Exclude keyword-only matches that do not fit the research object or analytical role. Record the reason for exclusion when reproducible or systematic-review mode is active.

## 6. Verification and extraction

Require full-source inspection whenever accessible. For every numeric or model-relevant result, request:

- full citation, stable URL, DOI or official identifier, and source version;
- source type and direct-versus-adjacent classification;
- analytical role and relevance judgment;
- variable definition, numerator and denominator where applicable;
- reported value or range before conversion;
- unit, currency and price basis, base year, period, geography, sector aggregation, and scenario label;
- accounting boundary, included gases or components, and flow-versus-stock status where relevant;
- evidence status: **Reported**, **Calculated**, **Digitized**, or **Inferred**;
- exact table, figure, page, appendix, dataset field, or equation location;
- formula, source inputs, and assumptions for calculated values;
- access or verification status, limitations, and unresolved inconsistencies.

Require suspicious definitions or values to be surfaced rather than silently repaired. If only an abstract or secondary account is accessible, label the claim as provisionally verified or unverified and prevent it from carrying the same weight as full primary-source evidence.

## 7. Deduplication and reconciliation

Require deduplication by DOI first, then normalized title, report number, dataset version, and canonical official URL. Treat preprint and published article as versions of one work while preserving version history.

Before comparing conflicting values, require reconciliation of definition, boundary, unit, base year, geography, aggregation, scenario assumptions, and calculation method. If disagreement remains, report the range and likely causes without selecting a preferred value without grounds.

For evidence updates, classify each record as new, updated, unchanged, merged, or removed relative to the prior cutoff.

## 8. Deliverables

Request an answer-first report in this order:

1. Ranked findings (at most 10–15): each one names the parameter it affects, its external range, where the user's value sits in that range, and a New / Corrects known / Confirms known tag. Make no verdict on whether a scenario or narrative is "supported".
2. Scope and method: searched sources, dates, query logic, coverage, and limitations.
3. Evidence table: one value per row, task-specific fields plus verification status and limitations. Cross-country statistics come only from a named downloadable dataset, with n; otherwise list the dataset ID and query.
4. Findings: established findings, qualified findings, calculations, inferences, and unsupported gaps kept distinct.
5. Priority reading list:
   - **Must read** for boundary, key input, or strong validation;
   - **Important reference** for material triangulation;
   - **Low priority** for adjacent, redundant, or weakly documented evidence.
6. Contradictions and suspicious data.
7. Evidence gaps and the smallest next retrieval or calculation needed to close each gap.
8. File manifest: every downloaded or cited file with URL, version and access status.

Require one concrete sentence explaining every reading-priority assignment. Do not pad categories to produce a longer list.
Use one evidence table for a narrow task and split it into multiple task-specific tables only when the downstream decision or model mapping requires distinct schemas.

## 9. Conditional modules

### Reproducible search or evidence update

Add previous and current cutoffs, searched databases, full query log, filters, result counts, deduplication keys, record status, and a transparent statement of coverage limitations.

### Publication-grade systematic review

Only when explicitly requested, add protocol or registration information, complete database strategy, screening-flow counts, exclusion reasons, quality or risk-of-bias appraisal, reviewer-consistency procedure if applicable, and PRISMA-style reporting. Do not imply compliance with a named standard unless its required elements are actually requested and delivered.

### Novelty assessment

Require separate searches for exact precedent, partial precedent, method analogues, and negative evidence. Frame the conclusion as not found within the searched scope and cutoff rather than proof of absence.

### Scenario or model-input retrieval

Require variable semantics, model and scenario version, historical calibration, interpolation or transformation steps, compatibility with the target accounting framework, and a clear boundary between source-reported and user-derived inputs.

## 10. Final integrity rules

End the generated prompt with explicit requirements that GPT Deep Research:

- cite every major factual claim with a source that directly supports it;
- use direct source links rather than search-result links;
- never invent citations, DOI values, page numbers, dataset fields, quotations, or access claims;
- distinguish absence of evidence from evidence of absence;
- expose inaccessible sources and unresolved contradictions;
- keep conclusions within the searched scope and available evidence;
- state the cutoff date and remaining gaps;
- return analysis and evidence, not unsolicited manuscript wording.
