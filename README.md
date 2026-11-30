# Skills from everyday engineering

Reusable workflows I use with coding agents: verifying changes, delivering to an
environment, assessing releases, cleaning up worktrees, debugging runtime behavior,
and keeping tests and module boundaries useful.

These grew out of my project work. I share the procedures here so they can travel
between repositories without carrying company infrastructure or private context.

**The skill supplies the method. Your project supplies the operating contract.**
Commands, branches, environments, access and approval rules belong in your
repository's runbook, linked from `AGENTS.md`, or in direct project instructions.
Installing a skill never grants permission to deploy or discard work.

## Pick a skill

| Skill | When it helps |
| --- | --- |
| [setup-runbooks](skills/setup-runbooks/SKILL.md) | Configure or reconcile project runbooks: inspect, preview, confirm, then write. |
| [verify-changes](skills/verify-changes/SKILL.md) | Choose proportionate checks and tie evidence to the actual diff or candidate. |
| [deliver-to](skills/deliver-to/SKILL.md) | Deliver into a named non-production environment without overwriting its history. |
| [check-release](skills/check-release/SKILL.md) | Assess the actual integration candidate; distinguish readiness from deployment. |
| [clean-worktrees](skills/clean-worktrees/SKILL.md) | Analyze all worktrees, present a cleanup plan in chat, then remove after confirmation. |
| [debug](skills/debug/SKILL.md) | Run a project-native debug session with a temporary collector, reproduction pauses, confirmation and marked cleanup. |
| [design-tests](skills/design-tests/SKILL.md) | Choose tests that protect observable behavior at the right level. |
| [review](skills/review/SKILL.md) | Coordinate independent review of one candidate through the project's workflow. |
| [review-spec](skills/review-spec/SKILL.md) | Trace implementation to approved requirements and domain rules. |
| [review-code](skills/review-code/SKILL.md) | Check implementation, placement, regressions and affected consumers. |
| [review-tests](skills/review-tests/SKILL.md) | Review the confidence a test suite actually provides. |
| [review-design](skills/review-design/SKILL.md) | Compare a rendered interface with an approved design. |
| [review-accessibility](skills/review-accessibility/SKILL.md) | Review semantics, keyboard interaction and focus. |
| [review-seo](skills/review-seo/SKILL.md) | Review public routes and indexing behavior. |
| [review-docs](skills/review-docs/SKILL.md) | Verify affected documentation against its canonical sources. |
| [organize-code](skills/organize-code/SKILL.md) | Place code by ownership and keep primitives, compositions and internal modules distinct. |
| [review-delivery](skills/review-delivery/SKILL.md) | Review evidence behind a delivery or runtime-readiness claim. |
| [grafana-access](skills/grafana-access/SKILL.md) | Read bounded Loki logs and Prometheus metrics through a project-local access contract. |
| [postgresql-access](skills/postgresql-access/SKILL.md) | Read schema first, select the intended database and run bounded read-only queries. |
| [investigate](skills/investigate/SKILL.md) | Correlate code, logs and persisted state into facts, hypotheses and next actions. |
| [audit-skill-usage](skills/audit-skill-usage/SKILL.md) | Use session evidence and project dependencies to decide what to retain, reroute, replace or remove. |
| [agent-workflow-retrospective](skills/agent-workflow-retrospective/SKILL.md) | Trace episodes of agent rework or missed checks and propose targeted process improvements. |

See [the investigation workflow](docs/investigation-workflow.md) for how I connect
skills with AGENTS.md, runbooks and ignored `.agents/local/.env.agents` files.

## Install only what you need

Use the [Skills CLI](https://github.com/vercel-labs/skills) from your consumer
repository:

```sh
npx skills add gertyhiler/skills --list
npx skills add gertyhiler/skills --skill verify-changes -a codex
```

For a project already managed by [SkillsX](https://github.com/gertyhiler/skillsx),
register this repository as a source and install the selected package:

```sh
skillsx source personal --url https://github.com/gertyhiler/skills.git --ref main
skillsx install review --source personal --path skills/review
skillsx verify
```

Install the review directions named by the project's workflow. Set an approved
commit ref for a fixed version, or use a tracked ref and explicitly run
`skillsx update` when adopting an update.

Other supported agents can use the same Markdown skills. Alternatively, copy the
whole selected `skills/<name>/` directory into your agent's configured skill
location, including any supporting files. Never silently overwrite a local skill
with the same name. Review updates before replacing an installed copy.

The procedures are independently installable; no other skill in this repository
is required. `clean-worktrees` retains explicit-only invocation in its Codex
metadata. Other agent runtimes may not enforce that metadata; its instructions
still require a cleanup request and scoped authorization.

## Connect your project

Use `setup-runbooks` when you want help configuring or reconciling these pointers
and their project instructions. It inspects the repository and presents a concrete
draft for confirmation before writing. Existing runbooks can also satisfy the
contract directly; setup is not a prerequisite for using other skills.

Add pointers to the process documents you already maintain. Paths below are
examples, not required filenames:

```markdown
## Project workflow runbooks

- Review workflow: docs/workflows/review.md
- Verification: docs/runbooks/verification.md
- Environment delivery: docs/runbooks/delivery.md
- Release readiness: docs/runbooks/release.md
- Hosting access: docs/runbooks/hosting.md
- Runtime debugging: docs/runbooks/debugging.md
- Worktrees: docs/runbooks/worktrees.md
- Testing: docs/testing.md
- Architecture: docs/architecture.md
```

Link only documents that exist and that your selected skills need. A single
runbook with sections is enough. See [the project contract](docs/project-contract.md)
for the information each procedure needs. If a required input is missing, the
agent should identify the gap and continue independent inspection rather than
invent a branch, command or approval.

## How I use them

```text
Verify this diff against the project's testing policy.
$review — review this candidate using the project's workflow.
Assess this branch against the current release target; do not merge it.
$deliver-to stage — deliver these commits using the project runbook.
Investigate this intermittent bug using temporary local traces.
Inventory completed worktrees; show what would be removed before deleting anything.
```

These are instruction workflows, not an autonomous platform or a guarantee of
correctness. Review their assumptions against your project and agent runtime.
Verification, review, publication, deployment and runtime acceptance are separate
claims, each requiring its own evidence.

## Maintain

Maintenance and executable skills use **Python 3.12+ through uv**. No Node runtime
or consumer application dependency is required. Git and Make are used for repository
maintenance. See [the runtime contract](docs/runtime.md) for isolated installation,
locked execution and migration from the earlier Node commands.

```sh
make setup
make verify
```

Checks validate skill metadata, local documentation links and invocation metadata.
`make test` runs isolated helper tests with fictional configuration and a local HTTP fixture.
CI also runs `make test-integration`: disposable Docker PostgreSQL servers with
and without TLS, certificate verification, schema selection and read-only checks.
Run that target locally with Docker and openssl; it owns and removes its containers
and fictional configuration. Ordinary `make test` skips live DB tests unless the
fixture variables are set. Never point them at a real project database.
These tests do not execute workflows against your real environments.
For behavioral changes, use a small representative scenario and record what was
actually verified. Keep improvements driven by repeated work rather than growing
a universal rulebook. See [contributing](CONTRIBUTING.md) and
[scope and provenance](docs/scope.md).

MIT licensed. More of my tools and setup: [gertyhiler](https://github.com/gertyhiler).
