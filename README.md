# workflow-kit

> **A repo-level agentic engineering harness** — persistent project memory, tiered context routing, reusable skills, and git/CI guardrails for AI coding agents and humans alike.

![Version](https://img.shields.io/badge/version-1.1.0-blue)
![Zero Dependencies](https://img.shields.io/badge/installer-zero--deps_Node.js-brightgreen)
![Agents](https://img.shields.io/badge/agents-Claude_%7C_Gemini_%7C_Cursor_%7C_JetBrains_%7C_Zed-purple)

One command installs it into any new or existing repository. Re-running updates the workflow in place — **without touching the files your project has customized**.

---

## Core Benefit

**Turns AI-agent discipline from "best-effort prompt instructions" into a repeatable, enforced engineering system.**

Even on a **complex solo project**, working with AI coding agents across dozens of sessions is effectively managing a distributed team where **every teammate wakes up with amnesia**. `workflow-kit` gives your repository persistent memory, structured task orchestration, and deterministic git/CI guardrails so neither you nor your agents lose context, skip tests, or forget past decisions.

---

## Problems It Solves & Use Cases

| Problem | How `workflow-kit` Solves It | Best-Fit Use Cases |
| :--- | :--- | :--- |
| **Session amnesia & lost decisions** | Stores Architecture Decision Records (`docs/decisions/ADR-*`), tasks (`docs/tasks/`), and milestones (`docs/milestones/`) in git rather than chat history. | Complex solo projects spanning weeks/months, or teams onboarding new contributors and agents. |
| **Context bloat & wasted tokens** | Tiered reading rules (`Tier 0–3` in `AGENTS.md`) + `PROJECT-MAP.md` tell agents *when* to skip docs (typos) and *when* to read PRDs, design docs, or ADRs. | Large codebases and monorepos where reading everything burns context and reading nothing causes bugs. |
| **Agents skipping tests & traceability** | `.husky/commit-msg` and CI scripts (`check-commit-footers.sh`, `check-test-files.sh`) block `feat` commits without test files and `feat`/`fix`/`perf` commits without `Implements:`/`See:`/`Closes:`/`Refs:` footers. | Any repo where you want hard guarantees—not just polite prompts—that features ship with tests and context. |
| **Multi-agent / parallel collision** | `pickup-task` lifecycle marks tasks `in-progress` (`🔄`) in `TASK-INDEX.md` and task frontmatter, paired with `WORKTREE_WORKFLOW.md` for isolated branch execution. | Running multiple agents in parallel worktrees or switching between tools without overlapping work. |
| **Multi-tool config drift** | One source of truth (`AGENTS.md`) wired into Claude Code, Gemini/Antigravity, Cursor, JetBrains AI, Zed, and `graft`, updated centrally via `install.mjs`. | Developers or teams using multiple AI editors/CLIs on the same repository. |

```text
📋 Pick Up Task (TASK-INDEX.md → mark 🔄 in-progress)
       │
       ▼
🗺️ Route Context (Tier 0–3 Document Map + PROJECT-MAP.md)
       │
       ▼
🛠️ Implement + Write Tests (worktree-ready)
       │
       ▼
🔒 Git & CI Gates (commitlint · traceability footers · test file check)
       │
       ▼
📝 Record Decisions & Progress (ADRs · Milestones · CHANGELOG)
```

---

## Honest Assessment: Are These Problems & Solutions Legit?

- **The problems are real:** Anyone building non-trivial software with AI agents hits context bloat, forgotten architectural rationale, skipped tests, and task drift across sessions.
- **What’s genuinely strong:**
  - **Hard gates beat prompts:** Prompts alone fail intermittently; `commitlint`, `commit-msg`, and CI scripts deterministically catch missing tests and missing traceability footers.
  - **Seed vs. Managed split:** Solves the classic template-repo problem—you can pull workflow upgrades anytime without clobbering your project-owned `AGENTS.md` or hooks.
- **Know the trade-offs:**
  - **Overkill for throwaway prototypes:** Requiring `PRD.md`, `TASK-INDEX.md`, ADRs, and commit footers adds ceremony you don't need for tiny scripts or quick experiments.
  - **Presence ≠ quality:** `check-test-files.sh` verifies that a test file changed in a `feat` commit, not that the tests are thorough—your test suite/CI still has to run them.
  - **Stack defaults:** Hooks ship pre-configured for `commitlint` + Node (`pnpm`/`npm`/`yarn`/`bun`), Biome, Go, and Dart. Other stacks (Android/Kotlin, Python, Rust, etc.) should use `--no-deps` and trim/adapt `.husky/*`.

---

## Quick Start (One Command)

Run inside your target repository (new or existing):

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash
```

What this does automatically:
1. Fetches the kit to a temporary directory (nothing extra left behind) and runs `install.mjs`.
2. Installs `commitlint` + `husky` (auto-detecting `pnpm`, `npm`, `yarn`, or `bun` from your lockfile).
3. Sets `git config commit.template .gitmessage`.
4. Prints the short checklist of project-specific sections to fill in.

### Pin to a release (recommended for CI / repeatability)

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash -s -- --ref v1.1.0
```

### Customize inline (no config file needed)

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash -s -- \
  --name "Lokalaku" \
  --description "One-liner product description" \
  --scope api=apps/api:Backend --scope web=apps/web:Frontend
```

<details>
<summary>All CLI options & configuration schema</summary>

**Flags:**
`--dir <path>` · `--name` · `--id` · `--description` · `--scope <n=p[:notes]>` (repeatable) · `--pm <pnpm|npm|yarn|bun>` · `--no-deps` · `--dry-run` · `--ref`

Precedence: **inline flags > `workflow.config.json` > folder-name defaults**. Run `bash -s -- --help` for full details.

**`workflow.config.json` schema:**

```jsonc
{
  "name": "Lokalaku",            // display name, injected into docs
  "id": "lokalaku",              // slug — used in hook banners, paths
  "description": "One-liner",    // injected into AGENTS.md intro
  "scopes": [                    // drives commitlint, COMMIT_CONVENTION, .gitmessage
    { "name": "api", "path": "apps/api", "notes": "Backend API" }
  ]
}
```

</details>

---

## Update & Drift Check

Re-running the installer updates managed workflow files in place while leaving your project-owned files untouched:

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash
```

Or from a local clone:

```bash
node install.mjs /path/to/project --config my.config.json   # update in place
node install.mjs /path/to/project --check                   # version + drift report
```

<details>
<summary>Manual install (fallback without bootstrap.sh)</summary>

```bash
# Fetch the kit and run it (no clone kept behind)
npx degit yanmii-inc/workflow-kit /tmp/workflow-kit
node /tmp/workflow-kit/install.mjs --dry-run                          # preview
node /tmp/workflow-kit/install.mjs --name "My App" --scope api=apps/api  # inline
node /tmp/workflow-kit/install.mjs --config workflow.config.json      # via config file

# Or from a local clone of this repo
node /path/to/workflow-kit/install.mjs /path/to/project --config examples/lokalaku.config.json
```

</details>

---

## Managed vs. Seed Files

Every installed file is tracked in `.workflow-kit.json` with a class:

| Class | Update Behaviour | Included Files |
| :--- | :--- | :--- |
| **`managed`** | Overwritten on every install/update (pure workflow logic) | Skills (`.claude/`, `.agents/`), tool configs (`.gemini/`, `.cursor/`, `.aiassistant/`, `.mcp.json`), `.gitmessage`, `.commitlintrc.json`, `docs/COMMIT_CONVENTION.md`, doc templates (ADR/TASK/MILESTONE), `scripts/check-*.sh`, `GEMINI.md` |
| **`seed`** | Written **only if missing** — project-owned afterwards | `AGENTS.md`, `CLAUDE.md`, `docs/PROJECT-MAP.md`, `docs/GLOSSARY.md`, `docs/tasks/TASK-INDEX.md`, `docs/milestones/CHANGELOG.md`, `.husky/*`, `scripts/gh_create_issues.py` |

> [!NOTE]
> Pass `--force` to re-seed everything (this overwrites project edits). Because seed improvements don't auto-propagate, you can inspect upstream updates anytime with:
> ```bash
> diff template/AGENTS.md /path/to/project/AGENTS.md
> diff template/.husky/commit-msg /path/to/project/.husky/commit-msg
> ```

---

## Post-Install Checklist (Once per Project)

1. **Fill `<!-- PROJECT: ... -->` blocks** in:
   - `AGENTS.md` (product principles, per-area instructions)
   - `docs/PROJECT-MAP.md` (domains, scopes, test commands)
   - `.husky/*` (keep only the stacks your repo uses)
   - `scripts/gh_create_issues.py` (label map)
2. **Install enforcement dependencies** (auto-handled by `bootstrap.sh` unless `--no-deps` is passed):
   ```bash
   pnpm add -D @commitlint/cli @commitlint/config-conventional husky && npx husky init
   ```
3. **Enable the commit message template:**
   ```bash
   git config commit.template .gitmessage
   ```
4. **Optional (recommended):** Set up [graft](https://github.com/nanonets/graft) (`graft build`) — the statusline, hooks, and MCP config shipped here are pre-wired for it.

---

## Repository Layout

```text
workflow-kit/
├── template/             # The universal layer installed into target projects
├── install.mjs           # Installer/updater — plain Node.js, zero dependencies
├── bootstrap.sh          # One-line curl installer + dependency setup
├── workflow.config.json  # Default config template
├── examples/             # Real-world configs (lokalaku = the origin project)
└── VERSION               # Semver of the workflow itself
```

### What Stays Project-Specific (Not Templated)

`PRD.md`, per-app `PRD.md`/`AGENTS.md`, `docs/GLOSSARY.md` content, `docs/WHY.md`, `docs/PROCESSES.md`, `docs/ARCHITECTURE.md`, `docs/decisions/ADR-*` records, `docs/milestones/M*` records, `docs/tasks/**` task records, `docs/design/*`, CI workflows (`.github/`), and your build system (`.moon/`, `package.json`, …).
