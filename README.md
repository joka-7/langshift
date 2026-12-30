# langshift 🔄

Translate an entire code repository from one programming language to another using Claude AI.

The agent:
1. **Translates** dependency manifests (`package.json` → `requirements.txt` etc.)
2. **Translates** every source file via Claude
3. **Runs** the translated code to check it works — opt-in via `--run`
4. **Auto-fixes** runtime errors — up to 3 attempts per file
5. **Saves** a detailed Markdown + JSON report

---

> ### ⚠️ `--run` executes the code the model wrote
>
> Auto-fixing works by running each translated file and feeding the error back,
> unsandboxed and as you. **Off by default** — without `--run` (or `--run-tests`,
> which implies it) nothing generated is executed. Turn it on only for code you
> trust, or inside a container; it markedly improves output, since nothing else
> checks the translation actually runs.
>
> [SECURITY.md](SECURITY.md) has the full threat model.

## Supported languages

| Language | Aliases | Auto-run |
|---|---|---|
| TypeScript | `ts` | ✗ |
| JavaScript | `js` | ✓ (node) |
| Python | `py` | ✓ (python3) |
| Java | — | ✗ |
| Go | — | ✓ (go run) |
| Rust | `rs` | ✗ |
| Ruby | `rb` | ✓ (ruby) |
| C# | `cs`, `c#` | ✗ |
| PHP | — | ✓ (php) |
| Kotlin | `kt` | ✗ |
| Swift | — | ✗ |
| C++ | `c++` | ✗ |
| C | — | ✗ |

---

## Quickstart (new user, 2 minutes)

```bash
git clone https://github.com/joka-7/langshift
cd langshift
pip install -e .

# Try it immediately with no API key — uses the free rule-based offline provider
mkdir demo && echo 'function add(a, b) { return a + b; } console.log(add(2, 3));' > demo/main.ts
repo-translate --input ./demo --from ts --to python --provider offline
cat demo_python/main.py    # → def add(a, b): return a + b
python demo_python/main.py # → 5
```

That's the whole loop. Once you're ready to use a real LLM for higher-quality output, pick a provider below and set its API key.

---

## Providers

| Provider | Flag value | Needs API key | Models |
|---|---|---|---|
| Claude (Anthropic) | `claude` (default) | `ANTHROPIC_API_KEY` | `haiku`, `sonnet`, `opus` |
| OpenAI | `openai` | `OPENAI_API_KEY` | `gpt-4-turbo`, `gpt-4o`, `gpt-4o-mini` |
| Gemini | `gemini` | `GEMINI_API_KEY` (or `GOOGLE_API_KEY`) | `gemini-1.5-flash`, `gemini-1.5-pro`, `gemini-2.0-flash` |
| Groq | `groq` | `GROQ_API_KEY` | any Groq-hosted model id, free tier |
| Ollama | `ollama` | none (local) | any locally pulled model |
| OpenAI-compatible | `openai-compat` | varies | any model, requires `--base-url` |
| Offline (rule-based) | `offline` | none | n/a — free, no network calls |

> **Offline provider scope:** translates `typescript`/`javascript` → `python` and `c`/`c++` → `python` source files.
> It does not translate dependency manifests (`package.json`, etc.) — use a real LLM provider
> for those, or pass `--no-manifest`.

```bash
export ANTHROPIC_API_KEY=sk-ant-...
repo-translate --input ./my-repo --from ts --to python --provider claude --model sonnet
```

Install the SDK for the provider(s) you use: `pip install -e ".[all-providers]"` pulls in all of them, or `pip install -e ".[webui]"` for just the web UI's deps.

### Backend: native vs. model-dispatcher

By default (`--backend native`), `claude`/`openai`/`gemini`/`groq` call the vendor SDK directly
and this repo's own `repo_translator/providers/retry.py` handles rate-limit backoff — nothing
here changes unless you opt in.

`--backend model-dispatcher` (or `$LANGSHIFT_BACKEND=model-dispatcher`) routes those same four
providers through [ModelDispatcher](https://github.com/joka-7/ModelDispatcher) instead — the
shared gateway this project's other apps (AppMyTrip, HighFive, JobFlowTracker, KanDOne,
StepByLearn) are standardising their own LLM calls on, so retry/backoff behaviour stays
identical across all of them instead of drifting in separate implementations. `ollama`,
`openai-compat`, and `offline` always run natively — ModelDispatcher has no equivalent for
any of them yet.

```bash
pip install -e ".[model-dispatcher]"   # requires Python >=3.11 — see note below
repo-translate --input ./my-repo --from ts --to python --provider claude --backend model-dispatcher
```

> **Requires Python ≥3.11.** ModelDispatcher itself needs it, which is newer than this repo's
> own minimum (3.10) — though it's the same version this repo's own CI already runs on.
> `pip install ".[model-dispatcher]"` fails clearly with a Python-version error if you're on
> 3.10 — everything else in this repo still works fine either way.

### When a file's translation fails: a free external-AI fallback

If a file exhausts every retry (rate limit, API outage, no API key configured, etc.), it's
marked `failed` — but the run doesn't just leave you with an error message. The report also
includes deep links straight into free public AI chat products (ChatGPT, Claude, Gemini's
Google AI Mode, Groq), each pre-filled with a plain-English version of that file's translation
request, so there's still a concrete next step even when every configured provider is down.

This is the CLI analogue of the `openExternalChat` escape hatch in
`@joka-7/modeldispatcher-browser-agent`, the shared package this project's browser-based sibling
apps use for the same purpose — reimplemented here in `repo_translator/providers/external_chat.py`
since LangShift is a terminal tool, not a browser page: with `--verbose`, the links are printed
straight to the terminal (most modern terminals turn a printed `http(s)` URL into something
clickable on their own); either way they're saved into `translation_report.json`
(`files[].external_chat_urls`) and `translation_report.md` for every failed file.

---

## Installation

```bash
# Clone
git clone https://github.com/joka-7/langshift
cd langshift

# Install (core CLI only)
pip install -e .

# ...or with everything needed for development, the web UI, and all providers
pip install -e ".[dev,webui,all-providers]"
```

---

## Usage

```bash
# Basic (defaults to the claude provider)
repo-translate --input ./my-ts-repo --from ts --to python

# Choose a provider / model
repo-translate --input ./my-repo --from go --to python --provider openai --model gpt-4o
repo-translate --input ./my-repo --from ts --to python --provider offline   # free, no API key

# Custom output directory
repo-translate --input ./my-repo --from go --to python --output ./translated

# In place: write translated files beside their sources, in the same folders
# (src/main.ts → src/main.py). Off by default — without it, output goes to a
# sibling directory (./my-repo → ./my-repo_python)
repo-translate --input ./my-repo --from ts --to python --in-place

# Skip manifest translation
repo-translate --input ./my-repo --from ts --to python --no-manifest

# Skip report
repo-translate --input ./my-repo --from ts --to python --no-report

# Run each translated file to check it works, feeding errors back for up to
# 3 auto-fix attempts. OFF by default — nothing is executed without this
# (or --run-tests, which implies it). --no-run is the explicit opposite.
repo-translate --input ./my-repo --from ts --to python --run

# Also run the translated test suite
repo-translate --input ./my-repo --from ts --to python --run-tests

# Resume an interrupted run — skips files already completed last time
# (reads .translation_state.json from the output dir; on by default, use --no-resume to disable)
repo-translate --input ./my-repo --from ts --to python --resume

# Give every file's prompt a read-only map of the other files' top-level symbols,
# to help keep cross-file imports/calls consistent (off by default — bigger prompts)
repo-translate --input ./my-repo --from ts --to python --cross-file-context

# Most flags at once. Not literally every flag: --no-run contradicts --run-tests
# and --in-place contradicts --output, so no single command can show them all
# (langshift exits 1 rather than silently picking one). `repo-translate --help`
# is the authoritative list.
repo-translate \
  --input     ./my-repo   \
  --from      ts          \
  --to        python      \
  --output    ./out       \
  --provider  claude      \
  --model     sonnet      \
  --backend   native      \
  --base-url  https://... \
  --api-key   sk-ant-...  \
  --run-tests             \
  --no-manifest           \
  --no-confidence         \
  --no-report             \
  --no-resume             \
  --cross-file-context    \
  --quiet
```

Defaults worth knowing: the translated code is **not executed** (`--run`, or
`--run-tests` which implies it), output goes to a **sibling directory**
(`--in-place` to write beside the sources), `--resume` is **on**, and
`--run-tests` and `--cross-file-context` are **off**.

---

### Translating in place

By default the output goes to a sibling directory (`./my-repo` → `./my-repo_python`).
`--in-place` writes each translated file next to the file it came from instead, keeping
your existing folder layout:

```
src/main.ts          →  src/main.py
src/utils/helper.ts  →  src/utils/helper.py
```

**A file is never overwritten unless langshift wrote it.** If `src/main.py` already
exists and langshift didn't create it, that file is skipped, listed in the report with
the reason, and the source is left untranslated — so pointing this at a working tree
can't destroy hand-written code. Re-running is still free to replace langshift's own
earlier output.

The bookkeeping files land in the source tree too: `.translation_state.json` (the
`--resume` checkpoint) and, unless you pass `--no-report`, `translation_report.json`
and `.md`. Add them to `.gitignore` if you translate in place regularly.

---

## Modes

`--mode` picks what the agent does with the repo. `translate` (the default, described above)
is the only mode that changes language — `comment` and `diagram` both work on the repo **in its
own language** (`--from` only, no `--to`), and neither is supported with `--provider offline`
(its rule-based transformer is a translation-pair registry — it has nothing to say about
annotating a file in its own language or describing a repo's architecture).

### `--mode comment` — annotate a repo with doc-comments

Adds a doc-comment (docstring / JSDoc / Javadoc / `///` / etc., whichever is idiomatic for the
language) to every class and function, plus brief inline comments on non-obvious logic — logic,
structure, formatting, and imports are left untouched. Reuses the whole translate pipeline
(chunking for large files, auto-run verification + auto-fix retries where the language has a
runner, checkpoint/resume, `--in-place`), since annotating in the same language means every one
of those already works unmodified.

```bash
repo-translate --input ./my-repo --from ts --mode comment                 # → ./my-repo_commented
repo-translate --input ./my-repo --from ts --mode comment --in-place --run  # comment beside sources, verify they still run
```

### `--mode diagram` — generate architecture diagrams

Analyzes the repo's structure (files + their top-level symbols, the same regex-based heuristic
`--cross-file-context` uses) and asks the provider for diagrams at four levels: `static` (module/
class structure), `dynamic` (a key runtime flow), `hld` (high-level component boundaries), and
`lld` (detailed class/method contracts for the most central components). Narrow the set with
`--diagram-types`. Each diagram is written as **both** a mermaid `.md` (renders natively on
GitHub) and a draw.io `.drawio` XML file (open at [diagrams.net](https://app.diagrams.net) →
File → Open, or drag the file onto the canvas).

```bash
repo-translate --input ./my-repo --from ts --mode diagram                        # all four levels
repo-translate --input ./my-repo --from ts --mode diagram --diagram-types static,hld
```

```
my-repo_diagrams/
├── diagrams/
│   ├── static.md   static.drawio
│   ├── dynamic.md  dynamic.drawio
│   ├── hld.md      hld.drawio
│   └── lld.md      lld.drawio
└── diagram_report.json
```

---

## Output structure

```
my-repo_python/
├── src/
│   ├── index.py
│   └── utils/
│       └── parser.py
├── requirements.txt          ← translated from package.json
├── translation_report.md     ← human-readable summary
└── translation_report.json   ← machine-readable report
```

`--mode comment` uses the same layout (default output dir `<input>_commented`) with
`translation_report.*` describing comments added rather than files translated. `--mode diagram`
uses the `diagrams/` layout shown above (default output dir `<input>_diagrams`).

---

## GitHub Actions

Run translations automatically via the **Actions** tab → **Translate Repository** → **Run workflow**.

Required secret: `ANTHROPIC_API_KEY`

The translated code is pushed to the branch you specify (default: `translated`), and the report is uploaded as a workflow artifact.

---

## Web UI

A local single-user web UI is available as an alternative to the CLI: pick a repo, an
offline/online provider, see a cost estimate, kick off a translation, and watch progress
live, then browse the translated output side-by-side with the original.

```bash
pip install -e ".[webui]"
repo-translate-ui   # serves the API on http://127.0.0.1:8765
```

For frontend development:

```bash
cd frontend
npm install
npm run dev   # http://localhost:5173, proxies /api to the backend above
```

To serve the built frontend from the same process as the API:

```bash
cd frontend && npm run build   # outputs to frontend/dist
repo-translate-ui               # now also serves the built UI at /
```

### Screenshots

The screenshots below walk through a real run — translating the sample fixture
under `frontend/e2e/fixtures/ts_repo` from TypeScript to Python with the free
`offline` provider, no API key involved.

**Translate form** — pick the repo, language pair, provider/model, and options
(translate manifests, score confidence, run tests after, resume, cross-file
context):

![Translate form with input path, language pair, provider, and options](docs/screenshots/translate-form.png)

**Cost estimate** — file/manifest counts and an approximate token count before
you commit to a run; free and instant for the offline provider:

![Cost estimate showing token counts and price](docs/screenshots/cost-estimate.png)

**Report** — per-run totals (translated/failed/skipped/needs-review) and the
output file tree:

![Translation report with totals and an output file tree](docs/screenshots/report.png)

**Output browser** — source and translated code side by side for any file in
the run:

![Output browser showing TypeScript source next to translated Python](docs/screenshots/output-browser.png)

**History** — every past run, with a link back into its report:

![History table listing a past translation run](docs/screenshots/history.png)

To regenerate these images locally:

```bash
cd frontend
npx playwright test e2e/screenshots.spec.ts
```

---

## Testing

```bash
pip install -e ".[dev,webui]"

pytest                          # full suite (unit + integration), no network/API key needed
pytest -m "not integration"     # fast unit tests only (Claude/provider calls mocked)
pytest -m integration           # real CLI subprocess + webui tests, offline provider

cd frontend
npm run lint                    # ESLint, incl. eslint-plugin-security
npm run build
npm run test:e2e                # Playwright, drives a real browser against the built SPA
```

Every PR runs the same checks in CI (`.github/workflows/ci.yml`) plus a security gate
(`.github/workflows/security.yml`): `pip-audit`, `npm audit`, `bandit`, ESLint security
rules, `gitleaks`, and CodeQL.

---

## Repo structure

<!-- BEGIN GENERATED TREE (depth=1 entries=all) -->
```text
langshift/
├── .github/
├── .idea/
├── docs/
├── frontend/            # React + Vite + TypeScript web UI, talking to repo_translator/webui's API
├── repo_translator/     # The CLI/agent package — providers, offline mode, report generation
├── tests/               # Pytest suite for repo_translator (agent, CLI, providers, offline mode)
├── .ai                  # Ogen-ai submodule — the shared source of rules, skills and the ai-sync…
├── .ai-sync-state.json  # Which generated files ai-sync owns, so a re-run never overwrites a…
├── .gitignore
├── .gitmodules
├── AGENTS.md            # The compiled coding rules every AI assistant reads — generated, do not…
├── CLAUDE.md            # Claude Code's copy of AGENTS.md (generated)
├── CONTRIBUTING.md      # Setup, the exact checks CI runs, and the house rules for a PR
├── GEMINI.md            # Gemini CLI's copy of AGENTS.md (generated)
├── LICENSE              # MIT — the licence pyproject.toml's [project] table declares
├── README.md            # Langshift 🔄
├── SECURITY.md          # Threat model (it executes generated code) and how to report a vulnerability
├── ai-config.local.md   # Project-specific rules appended verbatim to the generated AGENTS.md
├── ai-config.toml       # Which rule fragments and target tools ai-sync compiles for this repo
├── pyproject.toml
└── uv.lock
```
<!-- END GENERATED TREE -->

Full annotated tree, every file: [`docs/STRUCTURE.md`](docs/STRUCTURE.md). Generated —
regenerate after adding/renaming a file with:
```bash
python .ai/skills/repo-tree/gen_tree.py --project . --output docs/STRUCTURE.md
python .ai/skills/repo-tree/gen_tree.py --project . --output README.md --max-depth 1
```

---

## Example report

```
  ══════════════════════════════════════════════
   ✅  Translation Report
  ══════════════════════════════════════════════
   From      : typescript
   To        : python
   Duration  : 47.3s

   Files     : 12 / 12 translated
   Auto-fixed: 2 (needed retries)
   Manifests : 1 translated

   📁 Output : /home/user/my-ts-app_python
  ══════════════════════════════════════════════

  📄 Report saved → translation_report.md  +  translation_report.json
```

---

## Contributing

PRs welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for setup and the exact
checks CI runs (none of them need an API key).

Ideas for next steps:
- Test runners for the remaining compiled languages — Java, Kotlin and C# still
  have `test_runner: None`, and so does plain `c`
- Interactive mode with confirmation per file
- Support for monorepos with mixed languages (`collect_files()` handles one
  source language at a time)
