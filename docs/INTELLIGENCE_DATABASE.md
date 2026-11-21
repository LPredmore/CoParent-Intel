# Co-Parent Intelligence — Database-first operating contract

The Supabase database is the primary source of truth. The previous application is replaceable. This guide is intentionally generic; private parties, events and evidence remain in Supabase, not in GitHub.

## Project boundaries

- Preserved raw evidence lives in the existing `ofw_*` tables and private Storage.
- Structured continuity lives in `intel_*` tables. Do not overwrite or delete raw messages to update an interpretation.
- All intelligence tables have RLS enabled; ordinary browser users have no direct access yet. `intel_access_grants` is separate from people mentioned in records and has **no grants** until the new app's ownership policies are deliberately created.
- Use a trusted backend/service role for case queries. Never put the Supabase secret/service key in frontend code.
- No historical OFW drafts should be ingested. Outbound draft creation belongs in a separate, explicitly authorized workflow.

## Mandatory context-loading sequence before substantive advice

1. Read `select public.intel_case_context('<case-key>');` to load the current brief, critical user-confirmed or reported constraints, current issues, barriers, historical failed strategies, latest person profiles, longitudinal patterns, pending corrections and source freshness.
2. For each relevant issue, read `select public.intel_issue_context('<issue-uuid>'::uuid);`.
3. Follow `intel_source_refs` / `intel_evidence_links` to the **original** `ofw_messages`, `ofw_expenses`, `ofw_calendar_items`, documents or other actual sources. Do not infer verified events from someone's statement that they occurred.
4. Review both baseline and short-term change: `intel_patterns`, `intel_pattern_occurrences`, `intel_pattern_windows`, `intel_profile_snapshots`, `intel_observations`, `intel_person_concerns`, `intel_person_contributions`. **No profile/pattern rows means analysis has not yet populated them; it does not mean the historical record is empty.**
5. Before advice, check applicable legal documents, exact provisions and their verification status, agreements and each party's acknowledgment, commitments, barriers, and `intel_strategy_outcomes`. If a strategy previously failed or requires a legally unavailable action, do not suggest it as if novel and feasible. State unresolved constraints plainly.
6. Check open user corrections in `intel_feedback` and versioned rules in `intel_case_memory`. Prioritize user-supplied corrections and current authenticated source evidence over stale AI inferences.
7. Deliver source-grounded advice. Distinguish **observed source record**, **claim attributed to a person**, **independently verified fact**, **plausible interpretation**, **disputed proposition**, and **recommendation**.

These SQL helpers return a summary and do **not** replace source inspection. ChatGPT/another client must actually invoke the Supabase connector on a relevant request; creating these tables does not make past evidence automatically appear in every conversation.

## Long-term vs recent behavior

- `intel_observations` stores individual, dated acts and their positive, negative or mixed effect, without clinical labels.
- `intel_patterns` names candidate/recurring patterns for a specific person or issue. `intel_pattern_occurrences` explicitly links supporting events, counterexamples, improvements, and relapses.
- **APPEND** `intel_pattern_windows` for comparable 30-, 90-, 365-day and lifetime windows when evidence coverage permits. Record completeness and sample count. Never replace older windows when a new one shows improvement. A changed status (improving, dormant, recurred) is not deletion.
- `intel_profile_snapshots` is versioned and keeps both long-term baseline and recent behavioral summary. Profiles should include strengths, challenges, concerns and evidence *for each parent*. They are not diagnostic personality evaluations.
- `intel_person_concerns` marks explicitly stated concerns separately from inferred motivations. `intel_person_contributions` permits helpful, harmful, mixed and unclear assessments of both parents. Include counterevidence.
- Do not overinterpret a few incidents or presume that one party is consistently right. A recent improvement should affect current advice even if earlier problems remain documented.

## Operational tables by role

- **Identity/cases:** `intel_cases`, `intel_people`, `intel_case_people`, `intel_access_grants`, `intel_case_sources`, `intel_entities`.
- **Provenance:** `intel_source_refs`, `intel_evidence_links`, `intel_claims`.
- **Issues/history:** `intel_issues`, `intel_issue_events`, `intel_issue_relations`, `intel_observations`.
- **Legal/agreements/accountability:** `intel_legal_documents`, `intel_legal_provisions`, `intel_obligations`, `intel_agreements`, `intel_agreement_parties`, `intel_agreement_terms`, `intel_commitments`, `intel_commitment_events`.
- **Longitudinal analysis:** `intel_patterns`, `intel_pattern_occurrences`, `intel_pattern_windows`, `intel_person_concerns`, `intel_person_contributions`, `intel_profile_snapshots`.
- **Feasibility/decision support:** `intel_barriers`, `intel_strategies`, `intel_strategy_outcomes`, `intel_strategy_barriers`, `intel_recommendations`.
- **AI/change continuity:** `intel_case_memory`, `intel_case_briefs`, `intel_analysis_runs`, `intel_findings`, `intel_feedback`, `intel_change_log`.

## Rules for updating the intelligence

- Never present an inferred motive, diagnosis, quoted court obligation, alleged claim submission or remembered circumstance as independently verified without the appropriate evidence.
- Use `intel_evidence_links` for **supporting, contradictory, and contextual** sources. Preserve exact source message identifiers and quote text when possible. The database requires one typed target per evidence link.
- Track one recurring issue over time rather than creating a redundant issue on every new message. Store dated reopenings and improvements in `intel_issue_events` and links between related issues in `intel_issue_relations`.
- A claimed agreement does **not** become `mutually_agreed` merely because one person wrote it. Store the other party's acknowledgment and supporting evidence. A reported legal provision is not verified until the actual order has been reviewed.
- A known failed strategy stays searchable in `intel_strategy_outcomes` and the applicable `intel_case_memory`. Try again only when material conditions changed, and name the changed condition.
- A recommendation may be marked `approved` or `implemented` only after legal limits, real-world barriers, historical outcomes and current behavior have all been reviewed and it is feasible or explicitly conditional. Database constraints enforce this gate.
- On user correction, create `intel_feedback`, amend/retract relevant interpretation as appropriate, then add a **new** memory/profile/brief version; do not silently rewrite the historical baseline. Updates/deletes are audited by `intel_change_log` triggers.
- When new OFW messages, expenses or calendar items are imported, triggers automatically create `intel_source_refs` for the case mapped in `intel_case_sources`. This is evidence indexing, **not** automated behavior analysis.

## Implementation status / limitations

- The intelligence schema is installed directly in Supabase using tracked migrations. It is not dependent on the old app.
- Original OFW content has source references. An initial neutral case, two participants, user-reported operating constraints and a small source-backed issue example have been seeded.
- **Comprehensive personality/pattern analysis, court-order extraction, historical strategy scoring and issue extraction are NOT yet complete.** No automated LLM analysis or schedule is running.
- `intel_case_memory` flags previously user-reported legal or practical restrictions as **reported** and in need of verification; do not treat them as adjudicated legal findings.
- Security for the eventual browser app requires a separate, explicit identity/ownership policy and code migration. Existing RLS denies direct browser access.
- Import completion, raw file archive completion and AI intelligence extraction are three separate statuses. Do not conflate them.
