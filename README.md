# Memento

> *Named for the film: a man who can't form new memories, running his life
> flawlessly off tattooed rules and annotated Polaroids. That's your coding
> agent. The constitution is the tattoos; the lessons are the Polaroids.*

**An operating system for coding agents, made of plain files.** (The system
inside is called **AgentOS v1.0** — Memento is the repo; AgentOS is what it
runs. Name the folder whatever you like.) It is viewed and governed through
**Obsidian (mandatory)**, and works with any coding agent — Claude Code,
OpenCode, Hermes-based setups, Cursor, Aider, or your own API loop.

> 🚀 **In a hurry? Just run the setup wizard** — `python wizard.py` (or
> `python3 wizard.py` on macOS/Linux) from this folder. It opens a guided,
> click-through setup in your browser and does the work for you. See §5A
> below. Everything else in this README explains what it sets up and why.

## 1. What is this, in plain words?

A coding agent is like a brilliant employee with **total amnesia**: every
session it forgets everything, improvises its process, and repeats last
month's mistakes. AgentOS is the fix — a permanent brain and rulebook that
lives *outside* the model:

- **Rules it must follow** — a constitution it cannot edit (hash-sealed;
  tampering is detected mechanically).
- **A fixed way of working** — every task runs the same 9 steps: understand →
  look up past knowledge → plan → code → test → self-review → reflect → save
  what was learned → report. With defined points where it must stop and ask you.
- **Memory that survives sessions** — lessons, decisions, and project facts
  stored as Markdown notes it re-reads next time.
- **A safe way to get smarter** — repeated lessons get promoted into
  permanent rules through an approval process *you* control. Bad rules get
  rolled back like bad commits.

You read and audit that brain in **Obsidian** (free note app — this folder
*is* an Obsidian vault). The agent reads it as plain files. Git versions all
of it.

### AgentOS incorporates all of Andrej Karpathy's agent tricks

This isn't loosely "inspired by" Karpathy — every major idea he's put forward
for building with LLMs is implemented here as a concrete mechanism, not a
slogan. The mapping:

| Karpathy idea | Where AgentOS implements it |
|---|---|
| **"LLM OS"** — model = CPU, context window = RAM, files = disk, tools = peripherals, retrieval = memory bus | The whole architecture; the tiers are the disk, `execution/context-engineering.md` is the bus (`docs/architecture.md`) |
| **Context engineering** — fill the window with *just* the right info for the next step | Per-stage token budgets, pointer-first + late loading, and an eviction ladder in `execution/context-engineering.md` |
| **Keep AI on a leash** — small tasks, tight scope, incremental change | Mandatory small reversible steps (rule R-0003), stop conditions at every lifecycle stage, 3-strikes failure loops that halt and escalate |
| **Autonomy slider** — value today, more autonomy over time, on a dial | `capability-profile.yaml`'s `reasoning_capability_tier` (mechanical → assisted → autonomous); same files, different gate strictness; you widen it after evidence |
| **Iron-Man *suit*, not *robot*** — partial autonomy, human in the loop, a fast generate→verify loop | Human-approval gates + a mandatory TEST stage with verbatim evidence (rule R-0002) + `validate.py` as the fast check |
| **Don't trust the model's self-assessment** | The capability tier is set by the human deployer and is immutable at runtime — the agent may never rate its own reasoning to loosen a gate |
| **Software 3.0 / "operating knowledge"** — compile experience into a structured Markdown wiki | The L0–L3 knowledge tiers, all plain Markdown, versioned in git |
| **Knowledge linting** — periodically clean the wiki | `scripts/validate.py` (schema, seal, secrets, stale rules, dead links) + the monthly rot-review in `sops/SOP-06-documentation.md` |
| **Continual learning is the missing piece** (weights don't learn between sessions) | The promotion pipeline is an explicit textual substitute — a "consolidation" pass that turns repeated lessons into permanent rules (`governance/promotion-pipeline.md`) |
| **"The decade of agents"** — build systems that slide along the spectrum as models improve | Moving a model from `assisted` to `autonomous` is a one-line, human-made, evidence-backed edit — nothing else changes |

Sources for each in [§10](#10-references).

## 2. THE GOLDEN RULE — two kinds of folders, never mixed

This is the most common point of confusion, so it gets its own section.

```
<AGENTOS_HOME>/             ← THE VAULT (this folder). One per person/team.
                               Rules + memory + logs. ZERO project code.
                               Lives wherever you like:
                                 ~/memento              (macOS / Linux)
                                 C:\memento             (Windows)
                                 /opt/memento           (shared server)

~/projects/my-website/      ← A PROJECT. Code, tests, package.json…
~/projects/data-tool/       ← Another project. As many as you like.
                               ZERO knowledge files — except one pointer.
```

Throughout this README, **`<AGENTOS_HOME>` means the full path where you put
this folder** — replace it with your real path in every snippet. The vault is
self-contained: copy or clone it anywhere (any OS, any drive, spaces in the
path are fine) and nothing inside breaks, because all internal references are
relative. Only your pointer files (below) carry the absolute path.

**How they connect without mixing:**

1. You normally **run the agent from the project folder**, not from here.
2. Each project folder gets a tiny **pointer file** (`AGENTS.md`, ~6 lines —
   template in Step 6) that says: *"read the AgentOS vault at
   `<AGENTOS_HOME>` first; store all knowledge there."*
3. The agent follows the pointer, boots from the vault's rules, does the
   coding **in the project folder**, and writes lessons/logs **back to the
   vault** under `02-projects/<your-project>/`.

So: code changes land in the project's git repo; knowledge lands in the
vault's git repo. Two repos, one brain shared across every project — which is
exactly what lets a lesson learned in `my-website` save you in `data-tool`.

The only time you run an agent *inside this folder* is vault maintenance
(reviews, cleanup). The vault's own `AGENTS.md` forbids creating source code
here, and if an agent ever does, that's a rule violation — move the code out
and tell the agent to reread its boot file.

## 3. What you need (all free)

| Thing | Why | Mandatory? |
|---|---|---|
| [Obsidian](https://obsidian.md) | Your window into the agent's brain: review rules, browse lessons, see the knowledge graph. AgentOS v1 **requires** the vault to be initialized in Obsidian — the linter checks | **Yes** |
| git | Versioning + rollback for all knowledge | **Yes** |
| Python 3.8+ | Runs `scripts/validate.py`, the 1-file linter (no packages needed) | **Yes** |
| A coding agent | Claude Code, OpenCode, Cursor, Aider, or a custom loop (Hermes/OpenRouter/local) | one of them |

## 4. Quick folder tour

```
AgentOS/
├── wizard.py                ⭐ RUN THIS FIRST — guided setup in your browser
├── GITHUB.md                step-by-step: put this vault on GitHub (backup + sync)
├── AGENTS.md                the agent's boot file — first thing every agent reads
├── CLAUDE.md                same thing, for Claude Code's auto-loading
├── capability-profile.yaml  THE AUTONOMY DIAL — you set it, the agent can't touch it
├── 00-constitution/         unbreakable rules (hash-sealed; humans amend, agents never)
├── 01-universal/            rules true for ALL projects (only enter via approval pipeline)
├── 02-projects/             one knowledge folder per project (lessons, decisions, notes)
├── 03-memory/               short-term: task scratchpads (auto-expire) + session logs
├── execution/  sops/  templates/   how tasks run, step-by-step procedures, fill-in forms
├── governance/              how rules get approved, reviewed, rolled back
├── adapters/  interfaces/  bootstrap/  docs/  examples/   plumbing & deep dives
└── scripts/validate.py      the linter that keeps all of the above honest
```

## 5. Setup — the easy way (a wizard) or by hand

### 5A · The setup wizard (recommended) ⭐

The vault ships with a **one-file, zero-install setup wizard**. It runs a
small local web app and walks you through everything one screen at a time —
running the automatable steps for you when you click, and giving detailed
instructions (plus a verification check) for the one manual step.

```bash
# from inside the vault folder:
python  wizard.py        # Windows
python3 wizard.py        # macOS / Linux
```

Your browser opens to `http://127.0.0.1:<port>` (local only — nothing leaves
your machine; if no browser opens, paste the URL it prints). It runs on
**Windows, macOS, and Linux** with any Python 3.7+ and needs no `pip install`.

**What the wizard does, screen by screen:**

| Screen | Automated? | What happens |
|---|---|---|
| System check | auto-detect | Confirms Python, git, whether the vault is under git / opened in Obsidian / sealed |
| 1 · Git snapshot | ✅ one click | Runs `git init` + `add` + `commit` inside the vault |
| 2 · Obsidian | 📖 guided + verified | Step-by-step to install Obsidian and "Open folder as vault"; a button re-checks until it detects success |
| 3 · Autonomy dial | ✅ form + presets | Pick a model preset (Claude / Hermes-405B / open-70B / small-local), tweak, and it writes `capability-profile.yaml` correctly (derives the safe promotion gate for your tier) |
| 4 · Seal & lint | ✅ two clicks | Seals the constitution's hash, then runs `validate.py` and shows the result |
| 5 · First project | ✅ form | Creates the project's knowledge folder and (optionally) drops the pointer files into your code repo — never overwriting existing files |
| 6 · Your agent | 📋 copy-paste | Per-tool instructions (Claude Code, OpenCode/Hermes, Cursor, Aider, custom loop) with your real vault path pre-filled |

**Re-running is safe — and the wizard warns you on screen.** You can run
`python wizard.py` again any time to change parameters. What each re-run touches:

| On a re-run | Behavior |
|---|---|
| `capability-profile.yaml` | **Rewritten** if you use screen 3 (your current values are pre-loaded into the form first; any comments you hand-added to that file are lost) |
| Constitution re-seal | **Offered with a warning** — only legitimate right after an amendment logged via `governance/amendment-process.md` |
| Constitution text, universal rules, project knowledge, lessons, session logs | **Never touched.** The wizard cannot delete or rewrite knowledge — only snapshot, configure, and verify |

Prefer to see and run every command yourself? Do §5B instead — it's the exact
same steps by hand.

### 5B · By hand (same steps, ~15 minutes)

### Step 1 — Choose a home and put it under git

Copy (or clone) this folder wherever you want it to live permanently —
`~/memento`, `C:\memento`, a home server, anywhere. Two tips: keep the path
short and boring, and prefer a **git remote** over a cloud-sync folder
(Dropbox/OneDrive can corrupt git repos with sync conflicts).

```bash
cd <AGENTOS_HOME>        # same commands on Windows, macOS, Linux
git init
git add -A
git commit -m "Memento: AgentOS v1.0"
```

Git is the undo button for the agent's entire memory. Optional but smart:
add a private GitHub/Gitea remote as backup and for syncing between machines.

### Step 2 — Open it in Obsidian (mandatory)

Obsidian → **"Open folder as vault"** → pick `<AGENTOS_HOME>`. Browse
around: click `00-constitution/constitution.md`, try the graph view
(Ctrl+G). This is where you'll approve rules and audit the agent later.
Commit the `.obsidian/` settings folder git shows you — that's normal.

Nice-to-have plugins (Settings → Community plugins): **Dataview** (live
tables of rules/lessons), **obsidian-git** (auto-commit). The app is
mandatory; every plugin is optional.

### Step 3 — Set the autonomy dial

Open `capability-profile.yaml` and set three values for the model you'll run:

| You run | `parameter_tier` | `reasoning_capability_tier` | What that means day-to-day |
|---|---|---|---|
| Frontier model (Claude, GPT-5-class) | `large` | `assisted` now, `autonomous` when it earns it | assisted = it works alone but *you approve* new permanent rules and risky plans |
| Big open model (Hermes-4-405B/70B, Qwen-72B) | `large`/`mid` | `assisted` | same as above |
| Small local model (≤15B) | `small` | `mechanical` | it drafts, **you approve every plan** before it edits anything |

Also set `context_window_tokens` to your model's real window. **When unsure,
pick the stricter tier** — widening later is a one-line edit by you, after
the audit trail earns your trust. The agent may never change this file; the
linter treats loosened gates as errors.

### Step 4 — Seal and lint

```powershell
python scripts/validate.py --seal     # locks the constitution's hash
python scripts/validate.py            # expect: "0 error(s), 0 warning(s)"
```

From now on, *any* edit to the constitution — by anyone — makes the linter
scream until a human logs a proper amendment. Try it: add a character to
`constitution.md`, run the linter, watch it fail, undo.

### Step 5 — Connect your agent

Short version below; per-tool details live in `bootstrap/agent-setup.md`.

- **Claude Code** — nothing to install. It auto-reads `CLAUDE.md`/`AGENTS.md`
  wherever you launch it. Done.
- **OpenCode** — reads `AGENTS.md` natively too. Just set your model in
  `opencode.json`. Works with OpenRouter, Anthropic, or local models.
- **Hermes** — Hermes is a model, not an agent; run it *through* something:
  easiest is OpenCode + OpenRouter (`openrouter/nousresearch/hermes-4-405b`),
  or Nous's own API, or locally via Ollama. Config snippets are in
  `bootstrap/agent-setup.md`. Set the capability tier to match the size!
- **Cursor / Windsurf / Aider** — add the pointer file content to their rules
  file (`.cursor/rules/`, `.windsurfrules`, `--read` flag). Same guide.
- **Custom API loop** — paste `bootstrap/system-prompt-snippet.md` into your
  system prompt; give the loop read/write/search tools over the vault.

### Step 6 — Connect a project

1. Give the project a knowledge folder **inside the vault**:

```bash
# macOS / Linux
cp -r <AGENTOS_HOME>/02-projects/_template <AGENTOS_HOME>/02-projects/my-website
```
```powershell
# Windows (PowerShell)
Copy-Item -Recurse <AGENTOS_HOME>\02-projects\_template <AGENTOS_HOME>\02-projects\my-website
```

2. Fill in `02-projects/my-website/PROJECT.md` — what the project is, exact
   build/test commands, quirks. Keep it under a screenful.

3. Drop the **pointer file** into the project's code repo, as
   `AGENTS.md` (and a copy named `CLAUDE.md` if you use Claude Code):

```markdown
# AGENTS.md
This project runs under AgentOS. Before any task:
1. Read <AGENTOS_HOME>/AGENTS.md and follow its boot sequence.
2. This project's knowledge: <AGENTOS_HOME>/02-projects/my-website/
Code lives HERE. Knowledge (lessons, decisions, session logs) goes to the
vault paths above — never into this repo.
```

⚠️ In this file, write your **real absolute path** (e.g.
`/home/sam/memento/AGENTS.md` or `C:\memento\AGENTS.md`) — agents read it
literally; a placeholder here is the one thing that breaks setup.

That's the whole deconfliction mechanism from [§2](#2-the-golden-rule--two-kinds-of-folders-never-mixed).

### Step 7 — First supervised task

Launch the agent **in the project folder** and give it something small and
real. Then check, in this order (all paths are in the vault):

- [ ] a **task brief** appeared in `03-memory/scratchpad/`
- [ ] it contains a **plan** with Verification, Rollback, and Stop-conditions
      sections *before* any code was edited (at `mechanical` tier the agent
      must stop here and ask you)
- [ ] tests were run and the **actual output is quoted** in the brief
- [ ] a **session log** appeared in `03-memory/sessions/`
- [ ] a **lesson** appeared in `02-projects/my-website/lessons/` *only if*
      something reusable was actually learned (no junk notes)
- [ ] `python scripts/validate.py` still says 0 errors

If a step is missing, say exactly this: *"You skipped gate G-n — reread
execution/quality-gates.md and complete the stage."* The gates are written to
be quoted at the agent; it works.

## 6. How it gets smarter over time

The model's weights never learn — the **system** does. Every task ends with a
reflect-and-save step, and knowledge climbs a ladder with evidence
requirements at each rung:

```
scratchpad note          (dies in 14 days unless it mattered)
  → project lesson       ("Trigger / Lesson / Because" — evidence required)
    → hit again? counter goes up
      → 3 hits across 2 projects (or 1 severe incident)
        → candidate rule (with links to its evidence)
          → YOUR APPROVAL  (or auto+spot-audit at autonomous tier)
            → permanent rule, loaded by every future session it applies to
              → reviewed every 6 months; deprecated when wrong (logged, revertible)
```

**Your side of the deal** (≈30 min/week, mostly in Obsidian):

| When | What you do |
|---|---|
| When asked | Approve/reject plans and candidate rules (they queue in `01-universal/candidates/`) |
| Weekly | Run the linter; skim new lessons — delete junk ruthlessly |
| Monthly | "Rot review": stale rules, expired scratchpads (`sops/SOP-06-documentation.md`) |
| Quarterly | Fill `templates/TPL-retrospective.md` from real counts; work the spot-audit queue; consider moving the autonomy dial |

**It's working when:** old lessons show up in new task briefs (check
backlinks in Obsidian), the same mistake never recurs, candidates arrive with
honest "counterexamples" sections.
**It's failing when:** lessons pile up unlinked (noise), rules go stale in
bulk (you skipped rot review), or the agent cites a rule to dodge a gate
(audit that session — constitution C-6.4).

Optional: make GitHub run the linter on every push —

```yaml
# .github/workflows/agentos.yml
name: agentos-lint
on: [push, pull_request]
jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python scripts/validate.py
```

## 7. Under the hood (skim now, read when needed)

| Topic | File |
|---|---|
| The 9-stage task loop, stop conditions | `execution/task-lifecycle.md` |
| Token budgets per stage, eviction ladder | `execution/context-engineering.md` |
| Pass/fail gate per stage | `execution/quality-gates.md` |
| The four memory tiers L0–L3 and who may write where | `docs/architecture.md` |
| Rule approval / rollback machinery | `governance/` (3 files) |
| Full constitution with per-rule enforcement map | `00-constitution/constitution.md` |
| One task traced under a 14B local model *vs* a frontier model | `examples/trace-two-profiles.md` |
| Storage abstraction & the Obsidian adapter | `interfaces/`, `adapters/` |

Key numbers you might tune later (all in one place each): promotion needs
**3 occurrences / 2 projects**, scratchpads expire in **14 days**, rules get
re-reviewed every **6 months**, spot-audit rate defaults to **25%**.

## 8. Troubleshooting & FAQ

**"Won't my project files get mixed with AgentOS?"**
No — see [§2](#2-the-golden-rule--two-kinds-of-folders-never-mixed). Code
stays in the project repo; the vault stores only Markdown knowledge; a
6-line pointer file connects them. If you ever find code in the vault, an
agent broke the boot rules — move it out.

**"Do I have to do the manual steps, or can something set it up for me?"**
Run `python wizard.py` (see §5A). It's a browser-based, click-through setup
that runs the automatable steps for you and verifies the manual one. Re-run
it any time to change settings — it warns you on screen about what a re-run
rewrites versus what it never touches.

**"Will re-running the wizard wipe my rules or lessons?"**
No. The wizard can only snapshot (git), write `capability-profile.yaml`, seal
the constitution, and create projects. It never edits or deletes the
constitution text, universal rules, or any project/lesson/session knowledge.
The only thing a re-run rewrites is `capability-profile.yaml` (and it
pre-loads your current values first).

**"The linter says `vault not initialized in Obsidian`."**
Do Step 2 — open this folder in Obsidian once. Obsidian is mandatory in v1.

**"The linter says the constitution hash doesn't match."**
Someone/something edited `00-constitution/constitution.md` outside the
amendment process. `git diff 00-constitution/` to see what, `git checkout`
to restore, or make it official via `governance/amendment-process.md`.

**"Can the agent work without Obsidian running?"**
The Obsidian *app* doesn't need to be open while the agent works — agents
read the files directly (or via Obsidian MCP if you set one up). Mandatory
means: the folder must be an initialized Obsidian vault, and you do your
reviews in Obsidian. If an Obsidian MCP server is configured but down, the
agent falls back to direct file access and must tell you (degraded mode is a
bridge, not a lifestyle — `adapters/obsidian/health-check.md`).

**"Which agent should a beginner start with?"**
Claude Code or OpenCode — both read `AGENTS.md` natively, so setup is just
Steps 1–6. Add Hermes/local models once the workflow feels familiar, and
drop the tier to `assisted`/`mechanical` when you do.

**"Why Markdown search instead of a vector database?"**
Transparent, diffable, auditable in Obsidian by a human. Embeddings can be
added later inside an adapter without touching any policy file.

**"What if the agent just ignores all this?"**
Layers: boot prompt → gates you can quote → linter → git history → CI → your
quarterly audit. Frontier models comply readily (this is the structure
they're trained toward); small models comply because `mechanical` tier makes
you the approval step.

## 9. Extending

New SOPs: add `sops/SOP-07-*.md` + a line in `AGENTS.md`. New storage
backend: implement the 9 operations in `interfaces/knowledge-store.md` under
`adapters/` — nothing else changes. Multiple agents on one vault: use the
interface's `expected_hash` writes and tag session logs with an agent id.
Thresholds: tune in `governance/promotion-pipeline.md` + `capability-profile.yaml`.

## 10. References

- Karpathy — LLM OS / "Software 3.0", autonomy sliders, partial autonomy:
  [Latent Space annotated talk](https://www.latent.space/p/s3),
  [transcript](https://singjupost.com/andrej-karpathy-software-is-changing-again/)
- Karpathy — "keep AI on the leash":
  [TechTimes coverage](https://www.techtimes.com/articles/310925/20250620/openais-andrej-karpathy-warns-against-unleashing-unsupervised-agents-too-soon-keep-ai-leash.htm),
  [AI21 analysis](https://www.ai21.com/blog/karpathys-leash/)
- Karpathy — decade of agents; 2026 code-agents & self-improvement:
  [overview](https://medium.com/@asatkinson/the-decade-of-agents-karpathys-strategy-for-building-the-agent-optimized-web-735191a69009),
  [NextBigFuture](https://www.nextbigfuture.com/2026/03/andrej-karpathy-on-code-agents-autoresearch-and-the-self-improvement-loopy-era-of-ai.html)
- Agent-memory research behind the promotion pipeline:
  [survey](https://arxiv.org/pdf/2605.06716),
  ["Language Models Need Sleep"](https://arxiv.org/html/2606.03979),
  [fragility of continuous memory updates](https://arxiv.org/pdf/2605.12978)
- Original generation prompt: `agentos-spec-prompt-v2.md`

---
*Memento · AgentOS v1.0 — plain files, one vault, any agent.
Bring your own CPU. Don't trust your memory — trust the system.*
