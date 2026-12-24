---
name: review
description: Coordinate independent review of a candidate diff or prepare MR and PR feedback from existing review findings.
---

# Review a candidate

When asked to prepare feedback from existing findings, read the project review
workflow and use the [review message](references/report.md#review-message).
Preserve the user's findings and stated verdict. Attribute supplied evidence,
identify material gaps, and credit independent review only when it took place.
Use the full workflow below when asked to assess the candidate as well.

The primary agent coordinates the review. Keep one count of independent review
rounds for the task, including any review requested by `check-release`. One
round covers the applicable directions for one candidate. Parallel reviewers
in that round count together. Allow at most two rounds and honor any stricter
project limit. Reuse prior evidence where its content, inputs and scope still
match the candidate. Before assigning reviewers, recover the round count,
candidate identities, decisions and coverage from the existing task record.
Carry them across workflows, retries, handoffs and resumed sessions. Reconcile
an unknown count before starting another round. A new invocation cannot reset it.

1. Read applicable agent instructions and `docs/agents/workflows/review.md` at
   the consumer repository root. Use it to select directions and companion
   skills and resolve the project's authoritative documents. Honor an explicit
   request to review only named applicable directions. Record missing documents
   or evidence for the affected direction and continue independent work.
2. Record the target ref and SHA, comparison base, and candidate commit or tree.
   Identify the review mode as **committed** or **WIP** and the directions in scope.
   For WIP, capture the intended staged, unstaged and selected untracked content
   as one exact snapshot. State what the snapshot includes. Resolve the approved
   requirements and verification evidence. Reuse evidence only for matching
   content and relevant inputs.
3. Within the remaining round budget, normally assign one fresh, read-only
   reviewer session to each applicable direction that needs evidence. Give
   each its own question, the same candidate and approved requirements, exact
   project document paths, rules, raw evidence and the
   [report contract](references/report.md). Start without the author's
   rationale or other directions' conclusions. Always pass applicable owner
   decisions, exclusions, rejected approaches and exceptions. On a repeat,
   include the same direction's open findings for independent verification. Use the
   [Standards and Spec workflow](references/standards-and-spec.md) for those
   directions, including the prescribed use of Matt Pocock's `code-review`. Use the
   [Implementation correctness brief](references/implementation-correctness.md)
   when that direction applies.
   Use the workflow's named specialist skill for other assigned directions.
   Load [specialist directions](references/specialists.md) only when applicable.
   Follow the project's selected independent reviewer runtime, model and effort.
   Report an unavailable required profile before substituting another.
   An assigned reviewer performs its own direction and returns findings and
   applied rules to the coordinator. When explicitly asked to run a direct pass,
   execute the requested directions in the current read-only session and label
   the results as direct. A request for a single direction still uses an
   independent reviewer unless direct execution was requested. A direct pass
   leaves any independent review required by the release workflow outstanding.
   Record missing independent results and their reasons.
4. Consolidate findings and coverage into one verdict, retaining disagreements,
   failed checks, missing evidence and reasons for inapplicability. Tie each
   result to the candidate and report documentation impact. Reviewers report
   findings and leave fixes to the authorized implementer.
   The primary agent decides which confirmed findings need fixes within the
   agreed implementation scope. Record pre-existing findings outside that scope
   separately. Return regressions and missed requirements to the authorized
   implementer. Continue unrelated work. Escalate a blocking inherited defect
   or a new material decision with evidence, options and a recommendation.
   A NO-GO cannot expand scope or authorize a new ticket.
   Use the second round for affected directions when fixes or changed inputs
   invalidate evidence. Once the limit is reached, run targeted verification
   and report any remaining material finding or gap in required independent
   evidence to the decision owner. Targeted checks cannot replace required
   independent evidence. A request for review alone leaves the worktree unchanged.
5. For an integration candidate, bind the findings to its source and target
   SHAs, merge method and resulting tree. Preserve any documented decision on an
   open finding under project policy.
6. Use the [review message](references/report.md#review-message) when bringing
   findings or a verdict to the owner, and when preparing feedback for the
   author of a merge request or pull request. Return the message in chat or
   hand it to the authorized publication workflow. Review runs read-only.
