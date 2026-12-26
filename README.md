# OpenSymphony Template

A GitHub template repository for projects using OpenSymphony for autonomous agent-driven development.

## What is OpenSymphony?

OpenSymphony is an autonomous orchestration system that runs coding agents (via OpenHands) to implement Linear issues end-to-end. Each issue gets its own workspace, and agents follow a structured workflow to plan, implement, validate, and submit PRs.

## Quick Start

### 1. Create Your Repository

Click **"Use this template"** at the top of this page to create a new repository from this template.

For an existing Git checkout with an origin, use `opensymphony init` with
the v4 CLI. It fetches the starter workflow, skills and PR template, asks
about your project, branch and review provider, and initializes memory.
Review the generated files before committing. For an existing OpenSymphony
installation, see [Upgrade an existing project](#upgrade-an-existing-project).

### 2. Configure WORKFLOW.md

When using the GitHub template directly, replace `YOUR-TARGET-BRANCH` with
the local branch name (for example `main`) and `YOUR-REVIEW-PROVIDER` with
`none`, `codex` or `openhands`. Disable the bundled OpenHands review workflow
when using another provider or none. The push, pull and land skills and Code Graph
use the branch marker. Configure the project and repository too:

```yaml
project_slug: "YOUR-PROJECT-SLUG"  # From Linear project URL
```

```yaml
after_create: |
  git clone --depth 1 https://github.com/YOUR-ORG/YOUR-REPO.git .
```

### 3. Configure `config.yaml`

The template includes a root-level `config.yaml` that `opensymphony run` reads by default.

Update it for your machine and deployment mode:

```yaml
control_plane:
  bind: 127.0.0.1:2468

openhands:
  tool_dir: ~/.opensymphony/openhands-server
```

- Keep the control-plane port on `2468` unless you have a reason to change it
- For managed local OpenHands, run `opensymphony install openhands` once before `opensymphony run`
- If you run against an external OpenHands agent-server, you can omit `openhands.tool_dir`
- The default path above is the app-owned install location that the published CLI manages

### 4. Set Up Linear

1. Create a Linear project for your repository
2. Note the project slug from the project URL (e.g., `my-project-abc123`)
3. Set `LINEAR_API_KEY` environment variable

### 5. Set Up GitHub

1. Set your maintainers in `.github/CODEOWNERS`. For manual approval, the
   `symphony` label is optional. Create it under **Issues → Labels → New label**.

2. Set `GITHUB_TOKEN` environment variable with repo access

3. Choose an automated PR review provider and record it under
   `Automated AI PR review` in `WORKFLOW.md` (`opensymphony init` does this
   for you):

   **Option A — Codex code review** (included with a ChatGPT subscription;
   GitHub-triggered reviews draw from a separate code-review usage pool, so
   they never compete with implementation runs for quota):

   1. Sign in at https://chatgpt.com/codex with the ChatGPT account that
      should fund reviews. If your GitHub identity is linked to more than one
      ChatGPT account (personal + workspace), connect from the intended
      account last — the most recently connected account wins.
   2. In Codex settings, install the Codex GitHub app for this repository.
   3. Create a **Codex cloud environment** for the repository at
      https://chatgpt.com/codex/cloud/settings/environments. Until one
      exists, Codex only replies "To use Codex here, create an environment
      for this repo" instead of reviewing. Defaults are fine for review-only
      use; no setup script needed.
   4. Enable **Code review** for the repository and turn on **Automatic
      reviews** so every newly opened PR gets an initial review.
   5. No GitHub Actions workflow, secret, or `review-this` label is needed.
      Follow the review ledger and stop after a clean scan.

   **Option B — OpenHands PR Review plugin** (pay-per-token with your own
   LLM API key):

   1. Create the `review-this` label (triggers AI PR review re-runs).
   2. Keep `.github/workflows/ai-pr-review.yml` and configure repository
      secrets/variables (**Settings → Secrets and variables → Actions**):

      | Secret | Required | Description |
      |--------|----------|-------------|
      | `AI_REVIEW_API_KEY` | Yes | API key for your review LLM provider |
      | `GITHUB_TOKEN` | Auto | Provided automatically by GitHub Actions |

      > **Note**: For repositories that need to post review comments from a bot account, use `ALLHANDS_BOT_GITHUB_PAT` instead of the default `GITHUB_TOKEN`.

      See [OpenHands PR Review Plugin](https://github.com/OpenHands/extensions/tree/main/plugins/pr-review) for full documentation.

   When review is active, count the opening review. Request another scan
   only when fixes change the head. Stop after a clean result or eight scans,
   then review any remaining fixes locally at the exact commit.

#### Optional automatic merge into `develop`

New projects use manual approval. To opt in, select Codex review and
`develop` as the PR target. Use an OpenSymphony CLI that lists
`--auto-merge` in `opensymphony update --help`. Preview the files in
your initialized checkout. Substitute the exact CI check names your
project requires for the example names below.

```bash
opensymphony update --auto-merge review-gated \
  --required-check rust --required-check acp-windows \
  --required-check typescript --dry-run
```

Remove `--dry-run` to write the files for review. Follow the
[operator guide](https://github.com/kumanday/OpenSymphony/blob/develop/docs/review-gated-auto-merge.md)
to deploy the trusted workflow on the default branch, configure required
checks on `develop` and enable `OPENSYMPHONY_AUTO_MERGE`. Create the
`symphony`, `symphony-ready`, `human-review` and `do-not-merge` labels before activation.
Keep the repository switch off while changing enforcement.

The worker opens a non-draft PR with `symphony`. It adds `symphony-ready`
only after validation, a feedback sweep starting in Linear, and a clean
review of the current commit. A new push requires fresh evidence.
`human-review` or `do-not-merge` keeps a PR under manual control. Keep
promotions to `main` manual.

To stop automatic merges, turn off the repository switch first. Reconcile
required checks before retiring the gate with
`opensymphony update --auto-merge manual`. Review and commit the changes.

### 6. Generate Implementation Plan

Create a detailed implementation plan with structured tasks:

Use the repo's `create-implementation-plan` skill with your coding agent to
generate the initial planning docs and `docs/tasks/*.md` files. The skill
definition lives at `.agents/skills/create-implementation-plan/SKILL.md`.

OpenSymphony does not currently provide a built-in `opensymphony plan`
subcommand.

Or manually create `docs/tasks/` with one markdown file per task containing:
- Summary
- Scope (in/out)
- Deliverables
- Acceptance Criteria
- Test Plan
- Dependencies (blockedBy, blocks, parent)

### 7. Convert Tasks to Linear Issues

Use the repo's `convert-tasks-to-linear` skill with your coding agent to turn
`docs/tasks/` into Linear parent issues, sub-issues, and blocker
relationships. The skill definition lives at
`.agents/skills/convert-tasks-to-linear/SKILL.md`. The converter uses the
GraphQL queries in `.agents/skills/linear/queries/` to read existing issues,
publish tasks, and link dependencies.

For a single repository, the default `legacy_single` mode accepts tasks
without a repository label. For a project spanning multiple repositories,
add these fields to `docs/tasks/task-package.yaml`.

```yaml
routingMode: project_set
repositoryAliases: [api, web]
```

Give each leaf task exactly one alias from that list in its Markdown
frontmatter. Use either `repository: api` or `labels: ["repo:api"]`. Leave
parent tasks unbound. The converter checks the bindings before publishing
and updates the managed `repo:` and `area:` labels while preserving other
Linear labels.

Preview the task order locally before publishing to Linear.

```bash
uv run --script .agents/skills/convert-tasks-to-linear/scripts/convert_tasks_to_linear.py dry-run
```

### 8. Run OpenSymphony

```bash
# From the target repo root, run the orchestrator
opensymphony run

# Reattach to a managed issue conversation for debugging
opensymphony debug YOUR-ISSUE-ID
```

## Directory Structure

```
.
├── .agents/
│   └── skills/
│       ├── commit/           # Commit formatting skill
│       ├── convert-tasks-to-linear/  # Task → Linear conversion
│       ├── create-implementation-plan/  # Generate implementation plan
│       ├── land/             # PR merge workflow
│       ├── linear/           # Linear GraphQL operations
│       ├── opensymphony-memory/  # Dependency evidence and handoffs
│       ├── pull/             # Branch sync workflow
│       └── push/             # PR creation workflow
├── .github/
│   ├── CODEOWNERS            # Review ownership
│   ├── pull_request_template.md
│   └── workflows/
│       └── ai-pr-review.yml  # Automated PR review
├── docs/
│   └── tasks/                # Implementation task files
├── AGENTS.md                 # Agent context and conventions
├── WORKFLOW.md               # Orchestration configuration
├── config.yaml               # Runtime config for `opensymphony run`
└── README.md                 # This file
```

## Project memory in v4

For a direct template checkout run `opensymphony memory init` once. Check
`opensymphony memory status`. The CLI creates `.opensymphony/memory/memory.yaml`.
Review that file before committing it. Keep the LadybugDB graph, logs and
private evidence local. Store backups and extraction archives outside the
repository. The run loop captures completed work by default. Automatic
archival is off. See [memory configuration](https://github.com/kumanday/OpenSymphony/blob/main/docs/memory.md).

Before planning, consult direct dependencies and verify their citations in the
checkout. Use `code.graph.context` for bounded discovery when an index is
available and `opensymphony memory context --issue APP-42 --paths src/parser.rs --include-code-intel` to refresh live
evidence for the current issue. The [memory skill](.agents/skills/opensymphony-memory/SKILL.md)
covers fallback behavior, review changes and the exact workpad format.

Keep a reusable decision, warning or lesson under `### Engineering handoff`.
Use the same format for safe, independently verifiable evidence in the
[PR description](.github/pull_request_template.md). A merged PR can supply
evidence even when the tracker issue is archived. Omit routine entries and
private details. Run `opensymphony memory lint --pr-body < draft.md` locally
before posting. It checks formatting and common private references. Review
the intended audience and citations yourself. Review recovered proposals before relying on them.

### Upgrade an existing project

Use the v4 CLI in an initialized project with `WORKFLOW.md` and `config.yaml`.
Preview and apply only the workflow changes.

```sh
opensymphony update --memory-directives --dry-run
opensymphony update --memory-directives
git diff -- WORKFLOW.md
```

The offline command preserves custom steps and stops on conflicting handoffs.
Keep project instructions outside the managed block. Compare customized skills
and PR templates separately. Plain `opensymphony update` refreshes upstream
skills and can overwrite local skill edits. For DuckDB projects follow the
[graph upgrade guide](https://github.com/kumanday/OpenSymphony/blob/main/docs/graph-upgrade.md)
before starting v4. Keep the original catalog and executable until verification.

## Workflow Process

1. **Brainstorm** - Design your project with LLM assistance (future tooling)
2. **Plan** - Use the `create-implementation-plan` skill, or write the docs/tasks manually
3. **Convert** - Use the `convert-tasks-to-linear` skill, or create the Linear issues manually
4. **Configure** - Update `WORKFLOW.md` and `config.yaml` with project details
5. **Execute** - Run OpenSymphony to implement issues autonomously

## Key Files to Customize

### WORKFLOW.md

The main orchestration configuration. Key sections:

- `tracker.project_slug` - Your Linear project
- `tracker.waiting_states` - Active states OpenSymphony watches without starting a
  worker. OpenSymphony 4.2.3 and earlier reject this setting. See
  [waiting and service tiers](https://github.com/kumanday/OpenSymphony/blob/main/docs/waiting-and-service-tiers.md).
- `hooks.after_create` - How to clone your repo
- `openhands.conversation.agent.llm.model` - LLM model selection

### config.yaml

Runtime config for `opensymphony run`.

- `control_plane.bind` - Local control-plane HTTP/SSE address for the TUI
- `openhands.tool_dir` - Path to the managed local OpenHands install when running in supervised local mode

### AGENTS.md

Project-specific context for agents. Include:

- Coding conventions
- Architecture decisions
- Testing requirements
- File organization

### .agents/skills/

Repo-owned operational instructions for the coding agent. These are not
OpenSymphony CLI subcommands. Review and customize them for your project,
especially any validation commands, PR-body checks, or workflow assumptions.

### docs/tasks/

Implementation tasks in markdown format. Each task should have:

```markdown
---
title: Task Title
milestone: M1
priority: 1
blockedBy: [PARENT-ISSUE-ID]
---

## Summary
Brief description

## Scope
### In scope
- Item 1

### Out of scope
- Item 2

## Deliverables
- File 1
- File 2

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Test Plan
- Test command 1
```

## Skills

These skills are intended to be used by the coding agent working in the target
repo. They are not commands implemented by the `opensymphony` CLI.

| Skill | Purpose |
|-------|---------|
| `create-implementation-plan` | Generate structured task breakdown |
| `convert-tasks-to-linear` | Create Linear issues from markdown tasks |
| `commit` | Format commits with proper messages |
| `push` | Create/update PRs |
| `pull` | Sync with the configured target branch |
| `opensymphony-memory` | Check dependency guidance and capture engineering handoffs |
| `land` | Merge PR after approval |
| `linear` | Direct Linear GraphQL operations |

## Requirements

- OpenSymphony CLI installed
- Linear API key
- GitHub authentication available to `gh` CLI
- OpenHands agent-server running locally or remotely, or the Codex harness
  with a ChatGPT subscription
- LLM API key (model specified in WORKFLOW.md), or a ChatGPT subscription when
  using the Codex harness and Codex code review

## Troubleshooting

### Agent can't find Linear tools

Ensure `LINEAR_API_KEY` is exported and the repo-local `linear` skill files
are present under `.agents/skills/linear/`.

### PR not linked to Linear issue

The agent should use the repo-local `linear` skill with
`queries/attachment_link_github_pr.graphql` or
`queries/attachment_link_url.graphql` to attach the PR in Linear.

### Workpad comment not updating

Only one active workpad comment is used per issue. Check for resolved comments that might be interfering.

## License

MIT
