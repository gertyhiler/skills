---
name: agent-workflow-retrospective
description: Study completed agent work to find improvements to prompts, skill routing, project workflows, or tooling. Use when repeated delay, rework, a missed check, or a wrong result may warrant changing how the agent works.
---

# Review how the agent worked

Run a read-only retrospective. Start from a concrete work outcome or episode
and propose a change only when the evidence supports it.

1. Bound the project, sessions, and period. Trace relevant follow-ups when a
   task crosses sessions. Use original messages, tool events, diffs, and
   verified outcomes where available. Note gaps in the record.
2. Reconstruct what was requested, the rule or instruction available to the
   agent at that time, the action taken, and its consequence. Distinguish
   recorded facts, plausible causes, and open questions. Separate work
   time from CI or approvals when comparing delays. Treat later fixes as
   evidence of what changed, not proof of the earlier cause.
3. Identify the smallest change that addresses the established gap and name
   its owner. Consider recovering a missing route, updating a project
   instruction or an existing skill, or adding an objective check through
   existing tooling. Consider a new skill when a recurring scenario has a
   distinct trigger and no existing procedure can cover it cleanly.
4. Describe how to check the proposed change through a real entry point or
   a comparable replay. For uncertain benefit, propose a comparison with the
   same task and inputs. When a later workflow already addresses the gap,
   identify the behavior to verify and any remaining uncertainty.

## Return in the chat

Write Markdown in the user's language. Briefly state what was examined and
what the record supports. Give up to three prioritized findings using
**Episode and consequence | Cause and confidence | Change and owner |
How to verify the effect**. Link the evidence and name any remaining decision.
The retrospective returns recommendations and verification plans.
