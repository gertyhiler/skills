---
name: architecture-audit
metadata:
  version: "0.1.0"
description: Run an explicitly requested architecture audit or repeat assessment of a codebase. Trace drift from project decisions, recurring change costs and simplification opportunities over time. For a single candidate review use the project review workflow.
---

# Architecture audit

Help the owner decide what is worth changing and what to leave alone.
Run only on request. Stop at discussion. Keep product code, configuration,
tracker, scope and architectural decisions unchanged. No scheduled runs.
Use the project's language and access rules. Put experiments and reports only
in permitted disposable locations. Never publish or send them.

## Establish what applies

- Record scope, target SHA, freshness, baseline, dates and exclusions. Inspect
  applicable instructions, docs/ARCHITECTURE.md, docs/agents/architecture.md
  when present, and relevant area documents, ADRs and tests. Follow the links
  through to actual rules. In Project Harness projects the exact
  docs/ARCHITECTURE.md is required and must cover or link each distinct area.
  Follow each relevant route to an actual description of responsibilities and
  dependencies. A shared map can describe multiple areas. A name or an empty
  link alone is insufficient. Distinguish sampled coverage from a full inventory.
  Flag missing coverage even when other sources help the investigation.
  Continue independent checks. Never invent a standard for undocumented code.
- Separate team decisions, intended migration, accepted exceptions and observed
  conventions by area. Check when each rule took effect. Respect local decisions
  over generic preferences. Challenge a decision separately with evidence of
  changed needs, trade-offs and the owner's decision required.
- For repeat audits consult relevant open and closed issues, prior decisions
  and linked revisions via permitted read-only access. Verify against code.
  Identify resolved, persistent, worsened, recurring and new findings. Record
  unavailable sources and avoid claiming novelty or resolution without evidence.
  No private findings ledger.

## Follow changes through the system

1. Inspect history before choosing cases. Sample actively evolving behavior,
   including a counterexample where changes stayed local. Separate mechanical
   migrations, merges, renames, fixtures and formatting from feature pressure.
   Confirm usage where possible. Dormant code says little about resilience.
   Recheck known examples separately from independent discovery. Mark a case
   not revisited as unassessed. State coverage and blind spots. For changing conventions, comparative metrics
   or migration work, use [historical comparison](references/history.md).
2. Follow a concrete requirement from caller through data, decisions, side
   effects and tests. Find repeated fixes and files edited together. Inspect
   representative diffs to explain *why*. Separate a necessary contract change
   from copied knowledge. Check whether one rule has several owners or a module
   has accumulated unrelated reasons to change.
3. Ask what can be removed, inlined or kept local. Verify callers, dynamic entry
   points and compatibility obligations before calling code dead. Prefer a
   small stable interface hiding real complexity. Keep similar code separate
   when it evolves for different reasons. Test whether a replacement could be
   written from contracts and tests alone where the project expects autonomy.
   Identify the outside knowledge a maintainer or agent actually needs.
   Scale recommendations to the project. Reject abstraction for hypothetical use.
4. Try to disprove each material claim. Trace an alternative explanation or
   compare a healthy case. When useful and allowed, reproduce the smallest
   observable consequence in isolation against the pinned code. Run a control
   changing one condition, check relevant existing tests separately and preserve
   a reproducible recipe. Distinguish static evidence, mock behavior and runtime.
   Report gaps, uncertainty and negative results. Never infer AI authorship,
   production impact or hours saved from churn.

## Return decisions to the owner

Produce a temporary self-contained offline HTML report unless the user requests
another format or project restrictions preclude it. Include scope, exact refs,
method, limits and a short ranked summary. For each material finding show the
observed change, cause, code paths and revisions, consequence, counterevidence,
confidence, smallest simplification, before/after flow, verification, expected
benefit, effort and risks. Rank by demonstrated impact, recurrence and cost.
Include what to keep. Provide the absolute report path and a concise chat summary.
Keep confidential content local and exclude secrets.

Discuss the highest-value decision first. For each proposal the owner may
authorize a ticket, extend existing scope, defer, accept a trade-off or dismiss.
Only after explicit authorization use the project's tracker workflow for work
and ADRs for durable architectural decisions. Preserve evidence, revision and
acceptance criteria in any approved ticket. A report grants no write authority.
