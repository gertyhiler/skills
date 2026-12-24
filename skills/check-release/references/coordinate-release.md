# Coordinate an integrated release assessment

1. Pin the requested environment, each candidate, authoritative requirements
   and the release scope using the consuming project's production and
   compatibility workflow. Collect issue links, agreed decisions, repository
   refs, deployed-revision records, and relevant verification results once.
   Record what each source proves and retain the raw references.
2. Determine which affected dependencies will stay deployed and which need
   their own release. Verify the compatible deployed revision for the first
   group. For the second group, resolve its exact candidate using the declared
   project sources. Do not substitute a branch head when the release candidate
   is unresolved. Identify a component assessment by repository, target
   environment, source and target SHAs, merge method, and candidate tree.
3. The primary agent reuses component and review results where inputs, scope
   and evidence match. Assign missing component checks to independent
   read-only assessors. Assign uncovered review directions only while the
   shared round budget allows it. Report any mandatory gap that remains.
   Run independent assessments in parallel when possible. Hand off the exact candidate,
   effective target, agreed requirements, exclusions, applicable decisions,
   project rules and raw evidence. Preserve these inputs across retries.
   Component assessors report coverage, findings, missing review evidence and
   additional dependencies to the primary agent. The primary agent owns
   reviewer assignment and the task's shared review-round count. If a component
   is already integrated, verify the historical inputs and actual integration
   tree, then assess the next outstanding release prerequisite.
4. The primary agent obtains one independent `review-compatibility` verdict
   on the planned transition states. Reuse evidence for matching states and
   delegate uncovered ones alongside component checks once inputs are pinned.
   Identify the actual deployed combination, every
   intermediate combination used by the planned order, and the final
   combination. Include applicable migrations, shared artifacts, configuration
   and external dependencies. For a dependency staying deployed, reuse
   matching evidence for that exact boundary when available. Record the shared
   compatibility decision with each affected component. Component assessors
   evaluate their own readiness and report dependencies or assumptions. The
   compatibility assessor owns the verdict for the planned combinations.
5. The primary agent returns one GO or NO-GO with component decisions,
   compatibility, and any outstanding prerequisites. Link the independent
   results and give the verified identities. GO requires the relevant
   component decisions, applicable transition evidence, and mandatory assessment
   gates. Reassess affected conclusions when a candidate, deployed
   dependency or required rule changes, using the existing round budget.
   If an in-scope finding needs implementation work, hand it back to the
   authorized implementer outside the assessment. The project's delivery
   workflow defines the handoff after the verdict.
