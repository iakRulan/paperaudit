---
name: paper-logic-evidence-audit
description: "Review scientific arguments and cross-section consistency against exact manuscript evidence. Identify unsupported or overstated claims, mismatched evaluation conditions, and unfulfilled research questions; deliver prioritized, source-located revisions. Not for copyediting, plagiarism detection, or reanalysis of raw data."
---

# Paper logic and argumentation audit

## Start from the case contract

Read `/input/case.json`, the supplied `task.md`, and the actual supplied manuscript and artifacts. Record `case_id`, requested facets, and every field required by the case's `output_contract`. That contract controls filenames, field names, types and status values. Use `/app/work` for intermediate notes and `/app/output` for final editable deliverables including `result.json`. Do not override the case schema with a fixed report schema. Read only source materials relevant to the case; do not claim external verification when the underlying source cannot be accessed.

## Review procedure

1. **Index the entire supplied source.** Build stable locators for paragraphs, tables, figures and captions: actual PDF page when known, section, paragraph index, and short exact quote or table coordinate. Preserve original pagination, units, negative signs, and uncertainty. For long documents, review in section-sized passes and record which pages were read. Record inaccessible pages or figures; never call a truncated or unreadable extraction complete.
2. **Extract claims and commitments.** From the abstract, introduction, results and conclusion, record the actor (author, cited work, or hypothetical case), strength of claim, population or dataset, comparison, intervention, outcome, unit and scope. Prioritize claims used in the main conclusion and questions promised in the introduction. Distinguish a stated hypothesis, literature quotation, planned experiment or explicit ablation from a claim about results.
3. **Build an evidence ledger.** For each priority claim identify the corresponding method, reported result and relevant qualifiers, or note the missing link. Compare like for like: metric definition, split, unit of analysis, reference condition, training/measurement budget, subgroup and time window. Compare values with their displayed precision. Appropriate evidence can be spread across text, tables and figures; do not use a single absent keyword as proof of omission.
4. **Make paired findings.** Compare abstract against results, introduction against methods/results, methods against reporting, and discussion/conclusion against supporting evidence. Look for causal language unsupported by design, generalization beyond observed settings, inference from unmatched controls, and interchanged denominators or units. Check citation support only where source text is available. For explicit contradictions show both anchors; for evidence gaps quote the claim and report the locations searched plus the exact missing evidence. For clearly marked controls or hypothetical examples, do not treat changed settings or hypothetical statements as factual contradictions.
5. **Triage and repair.** Label verified inconsistency, evidence gap, optional improvement or needs verification separately. High severity changes the main conclusion or invalidates its main comparison; medium affects a secondary result or reproducibility; low is local and does not alter interpretation. Give an executable fix: the sentence to narrow, the exact distinction to make, or the missing analysis/evidence to supply. Do not silently edit source material. Consolidate duplicates and preserve the strongest anchors.
6. **Verify and deliver.** Re-read the exact quotes and paired evidence in context. Check sign, rounding and denominators; drop any item whose anchor or inference does not hold. Record checked facets, limitations, sources, change history and honest completion status in the case's required form. Parse `result.json`, confirm `case_id`, required output fields and all referenced output paths. Save valid partial work early; do not fill gaps with invented findings or test scores.

No service tokens, external network dependency, organizer-case answers, or private source materials are needed in this Skill. Use available extraction tools; if a scanned page, material or figure cannot be read, explicitly qualify affected findings rather than guessing. Prefer corrective insights over a long issue list.

## Minimal illustrative invocation

Synthetic input only, not an organizer case: In a two-section manuscript the abstract says “The intervention reduced error across all sites.” Results Table 1 shows a reduction at Site A and a tie at Site B.

Invocation: Load this Skill, provide the synthetic manuscript and require an evidence-backed logic review.

Illustrative output: **Evidence gap (high)**. Anchor 1: Abstract §1, “reduced error across all sites.” Anchor 2: Results, Table 1, Site B shows no reduction. Suggested revision: “Error decreased at Site A and was unchanged at Site B.” Do not infer a Site B effect from aggregate performance.
