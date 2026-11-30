---
name: audit-skill-usage
description: Audit which installed agent skills a project uses or still needs. Use when deciding what to retain, invoke on demand, reroute, replace, or remove based on session evidence, dependencies, and effective discovery.
---

# Audit installed skill usage

Run a read-only audit. Answer whether the installed skills are useful and
discoverable for this project.

1. Pin the checkout or historical snapshot, its installed inventory, the
   project scope, the time window, and the runtimes covered. Include worktrees
   or sessions started from a shared directory when their work actually belongs
   to the project. Report which histories were available and any gaps.
2. For each candidate, separate explicit invocation, a confirmed read of its
   instructions, and a helper execution attributable to it. Count unique
   sessions per signal. Availability, a name in search output, or carried-over
   history is not a use. A read for inspection or maintenance does not by
   itself show application. Distinguish installed copies where the evidence
   gives a path or source; mark ambiguous copies.
3. Check applicable project scenarios, instructions that point to the skill,
   and declared or observed dependencies. Consider new skills and rare but
   necessary scenarios. For suspected collisions, check what the applicable
   runtime actually discovers and how the descriptions compete. Mark an
   untested runtime or trigger accordingly.
4. Recommend retaining, making available on demand, changing routing,
   replacing, or removing an installation. A missing usage signal alone is
   insufficient for removal. For consolidation or removal, name the consumers,
   surviving route, and any dependency or runtime check still needed.

## Return in the chat

Write Markdown in the user's language. State the snapshot and scope, coverage,
and headline result. Include only entries with a decision to discuss. Use
**Skill | Confirmed evidence | Proposed action | Check before changing**.
Link to representative evidence and place uncertainty next to the affected
decision. Offer a full inventory when requested. Changes to an installation
or its configuration belong to a separately requested implementation.
