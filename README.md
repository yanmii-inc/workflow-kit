<div align="center">

# ⚡ workflow-kit

### A Repo-Level Agentic Engineering Harness

*Persistent project memory, tiered context routing, reusable skills, and deterministic git/CI guardrails — for AI coding agents and humans alike.*

[![Version](https://img.shields.io/badge/version-1.1.0-0ea5e9?style=for-the-badge)](./VERSION)
[![Installer](https://img.shields.io/badge/node-zero_dependencies-22c55e?style=for-the-badge&logo=node.js&logoColor=white)](./install.mjs)
[![Agents](https://img.shields.io/badge/Claude_·_Gemini_·_Cursor_·_JetBrains_·_Zed-8b5cf6?style=for-the-badge)](#multi-tool-support)

[Core Benefit](#-core-benefit) • [Problems & Use Cases](#-problems-it-solves--use-cases) • [Quick Start](#-quick-start) • [What's Inside](#-whats-inside) • [Updates](#-update--drift-check)

</div>

---

> **One command** installs `workflow-kit` into any **new or existing** repository.  
> Re-running updates managed workflow files in place — **without touching the files your project has customized.**

---

## 🎯 Core Benefit

**Turn AI-agent discipline from "best-effort prompt instructions" into a repeatable, enforced engineering system.**

Even on a **complex solo project**, working with AI coding agents across dozens of sessions is effectively managing a distributed team where **every teammate wakes up with amnesia**. `workflow-kit` gives your repository persistent memory, structured task orchestration, and hard git/CI guardrails so neither you nor your agents lose context, skip tests, or forget past decisions.

---

## 🔁 How the Workflow Flows

```mermaid
flowchart LR
    A["📋 Pick Up Task<br/>(TASK-INDEX.md → 🔄)"] --> B["🗺️ Route Context<br/>(Tier 0–3 + PROJECT-MAP)"]
    B --> C["🛠️ Implement & Test<br/>(Worktree-Ready)"]
    C --> D{"🔒 Git & CI Gates<br/>(commitlint · footers · tests)"}
    D -- "Blocked" --> C
    D -- "Passed" --> E["📝 Record Memory<br/>(ADRs · Milestones · Changelog)"]
    E -. "Feeds next session" .-> A
```

---

## 🧩 Problems It Solves & Use Cases

| Pain Point | How `workflow-kit` Solves It | Best-Fit Use Cases |
| :--- | :--- | :--- |
| **🧠 Session amnesia & lost rationale** | Stores Architecture Decision Records (`docs/decisions/ADR-*`), tasks (`docs/tasks/`), and milestones (`docs/milestones/`) in git instead of ephemeral chat logs. | Complex solo projects spanning weeks/months, or teams onboarding new contributors and agents. |
| **💸 Context bloat & wasted tokens** | Tiered reading rules (`Tier 0–3` in `AGENTS.md`) + `PROJECT-MAP.md` tell agents *when* to skip docs (typos) and *when* to read PRDs, design docs, or ADRs. | Large codebases and monorepos where reading everything burns tokens and reading nothing causes bugs. |
| **🚨 Agents skipping tests & traceability** | `.husky/commit-msg` and CI scripts (`check-commit-footers.sh`, `check-test-files.sh`) block `feat` commits without tests and `feat`/`fix`/`perf` commits without `Implements:`/`See:`/`Closes:`/`Refs:` footers. | Any repo where you want deterministic enforcement—not polite suggestions—that features ship with tests and context. |
| **⚔️ Parallel agent collisions** | `pickup-task` lifecycle marks tasks `in-progress` (`🔄`) in `TASK-INDEX.md` and task frontmatter, paired with `WORKTREE_WORKFLOW.md` for isolated branches. | Running multiple agents in parallel worktrees or switching tools mid-feature without overlapping work. |
| **🔀 Multi-tool config drift** | One source of truth (`AGENTS.md`) wired into Claude Code, Gemini / Antigravity, Cursor, JetBrains AI, Zed, and `graft`, updated centrally via `install.mjs`. | Developers or teams mixing multiple AI editors and CLIs on the same repository. |

---

## 🚀 Quick Start

Run inside your target repository (new or existing):

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash
```

What happens automatically:
1. Fetches the kit to a temp directory (no clone left behind) and runs `install.mjs`.
2. Installs `@commitlint/cli`, `@commitlint/config-conventional`, and `husky` (auto-detecting `pnpm`, `npm`, `yarn`, or `bun`).
3. Sets `git config commit.template .gitmessage`.
4. Prints the short list of `<!-- PROJECT: ... -->` sections left to fill in.

### Pin to a Release (Recommended for CI)

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash -s -- --ref v1.1.0
```

### Customize Inline (No Config File Needed)

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash -s -- \
  --name "Lokalaku" \
  --description "One-liner product description" \
  --scope api=apps/api:Backend --scope web=apps/web:Frontend
```

<details>
<summary><b>⚙️ All CLI Flags & <code>workflow.config.json</code> Schema</b></summary>

<br>

**Flags:**
`--dir <path>` · `--name` · `--id` · `--description` · `--scope <n=p[:notes]>` (repeatable) · `--pm <pnpm|npm|yarn|bun>` · `--no-deps` · `--dry-run` · `--ref`

Precedence: **inline flags > `workflow.config.json` > folder-name defaults**. Run `bash -s -- --help` for full details.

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

<details>
<summary><b>📦 Manual Install (Fallback Without <code>bootstrap.sh</code>)</b></summary>

<br>

```bash
# Fetch the kit and run it (no clone kept behind)
npx degit yanmii-inc/workflow-kit /tmp/workflow-kit
node /tmp/workflow-kit/install.mjs --dry-run                            # preview
node /tmp/workflow-kit/install.mjs --name "My App" --scope api=apps/api # inline
node /tmp/workflow-kit/install.mjs --config workflow.config.json        # via config file

# Or from a local clone of this repo
node /path/to/workflow-kit/install.mjs /path/to/project --config examples/lokalaku.config.json
```

</details>

---

## 🧰 What's Inside

<table>
<tr>
<td width="50%" valign="top">

### 🤖 Agent Layer
- **Single Source of Truth:** `AGENTS.md` (Tier 0–3 reading map, global principles, task lifecycle)
- **Bundled Skills (`.agents/skills/` & `.claude/skills/`):**
  - `pickup-task` — claim tasks & mark `🔄 in-progress`
  - `write-task` — author structured task specs
  - `write-adr` — record architecture decisions
  - `record-milestone` — log milestone progress
  - `reconcile` & `graft` — back-fill docs & query repo graph

</td>
<td width="50%" valign="top">

### 🛡️ Enforcement & Docs Layer
- **Git Hooks (`.husky/`):** `pre-commit` (Biome/Go/Dart), `commit-msg` (commitlint + footers + test presence), `pre-push`
- **CI Scripts (`scripts/`):** `check-commit-footers.sh`, `check-test-files.sh`, `gh_create_issues.py`
- **Doc Templates (`docs/`):** ADRs, tasks, milestones, `PROJECT-MAP.md`, `GLOSSARY.md`, `COMMIT_CONVENTION.md`, `WORKTREE_WORKFLOW.md`

</td>
</tr>
</table>

<a name="multi-tool-support"></a>

> [!TIP]
> **Multi-Tool Wiring Included:** Pre-configured entrypoints and settings for **Claude Code** (`CLAUDE.md`, `.claude/`), **Gemini / Antigravity** (`GEMINI.md`, `.gemini/`), **Cursor** (`.cursor/rules/`), **JetBrains AI** (`.aiassistant/rules/`), **MCP** (`.mcp.json`), and **graft** (`graft build`).

---

## 🔄 Update & Drift Check

Re-running the installer refreshes `managed` files while keeping your `seed` files untouched:

```bash
curl -fsSL https://raw.githubusercontent.com/yanmii-inc/workflow-kit/main/bootstrap.sh | bash
```

Or from a local clone:

```bash
node install.mjs /path/to/project --config my.config.json   # update in place
node install.mjs /path/to/project --check                   # version + drift report
```

### Managed vs. Seed File Matrix

Every installed file is recorded in `.workflow-kit.json`:

| Class | Update Behaviour | Files |
| :--- | :--- | :--- |
| **`managed`** | Overwritten on every install/update *(pure workflow logic)* | `.claude/`, `.agents/`, `.gemini/`, `.cursor/`, `.aiassistant/`, `.mcp.json`, `.gitmessage`, `.commitlintrc.json`, `docs/COMMIT_CONVENTION.md`, doc templates, `scripts/check-*.sh`, `GEMINI.md` |
| **`seed`** | Written **only if missing** *(project-owned afterwards)* | `AGENTS.md`, `CLAUDE.md`, `docs/PROJECT-MAP.md`, `docs/GLOSSARY.md`, `docs/tasks/TASK-INDEX.md`, `docs/milestones/CHANGELOG.md`, `.husky/*`, `scripts/gh_create_issues.py` |

<details>
<summary><b>🔍 How to inspect upstream changes to seed files</b></summary>

<br>

Improvements to `seed` files do not auto-propagate by design (pass `--force` only if you want to overwrite your edits). Diff against `template/` after an update:

```bash
diff template/AGENTS.md /path/to/project/AGENTS.md
diff template/.husky/commit-msg /path/to/project/.husky/commit-msg
```

</details>

---

## ✅ Post-Install Checklist (Once per Project)

- [ ] **Fill `<!-- PROJECT: ... -->` blocks** in `AGENTS.md`, `docs/PROJECT-MAP.md`, `.husky/*`, and `scripts/gh_create_issues.py`
- [ ] **Verify enforcement deps** *(auto-installed by `bootstrap.sh` unless `--no-deps`)*:
  ```bash
  pnpm add -D @commitlint/cli @commitlint/config-conventional husky && npx husky init
  ```
- [ ] **Enable commit template:** `git config commit.template .gitmessage`
- [ ] **Optional (recommended):** Run `graft build` ([graft](https://github.com/nanonets/graft)) — statusline, hooks, and MCP config are pre-wired for it

---

## 📁 Repository Layout

```text
workflow-kit/
├── template/             # Universal layer installed into target projects
├── install.mjs           # Installer/updater — plain Node.js, zero dependencies
├── bootstrap.sh          # One-line curl installer + dependency setup
├── workflow.config.json  # Default config template
├── examples/             # Real-world configs (lokalaku = the origin project)
└── VERSION               # Semver of the workflow itself (1.1.0)
```

> **What stays project-specific (not templated):** `PRD.md`, per-app `PRD.md`/`AGENTS.md`, `docs/GLOSSARY.md` content, `docs/WHY.md`, `docs/PROCESSES.md`, `docs/ARCHITECTURE.md`, `docs/decisions/ADR-*`, `docs/milestones/M*`, `docs/tasks/**`, `docs/design/*`, CI workflows (`.github/`), and your build system (`.moon/`, `package.json`, …).
