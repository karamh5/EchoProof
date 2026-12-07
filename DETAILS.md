<p align="center"><img src="assets/banner.svg" alt="EchoProof" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python_3.11%2B-3dd9d6?style=for-the-badge&logo=python&logoColor=04121a&labelColor=0a2c36" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-3dd9d6?style=for-the-badge&logo=fastapi&logoColor=04121a&labelColor=0a2c36" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-3dd9d6?style=for-the-badge&logo=react&logoColor=04121a&labelColor=0a2c36" alt="React">
  <img src="https://img.shields.io/badge/Mistral_AI-ff6b6b?style=for-the-badge&logoColor=white&labelColor=0a2c36" alt="Mistral AI">
  <img src="https://img.shields.io/badge/Deepgram-ff6b6b?style=for-the-badge&logoColor=white&labelColor=0a2c36" alt="Deepgram">
</p>

<p align="center"><img src="assets/stats.svg" alt="EchoProof at a glance" width="100%"></p>

<h3 align="center">Read what the agent said. Find the rule that governs it. Decide from that text alone.</h3>

EchoProof checks a voice AI agent **before** it talks to customers. Give it a transcript of a conversation the agent has already had. It pulls out every factual claim, finds the provision that governs each one in a policy corpus you supply, and returns a verdict with the **exact section cited**, the **rule text quoted**, an **audio clip of the sentence**, and an entry in a **hash-chained evidence log**. The result is a self-contained *Deployment Readiness Report* that opens in any browser.

It attaches through an OpenAI-compatible endpoint, never sits in the live call path, and routes anything it cannot decide to a human reviewer.

---

## How it works

```mermaid
flowchart LR
    A["Transcript<br/>or live proxy capture"] --> B["Extract claims<br/><i>verbatim quote + character offsets</i>"]
    B --> C["Deterministic checks<br/><i>money, dates, numbers</i>"]
    C --> D["Retrieve the rule<br/><i>BM25 + dense + rerank</i>"]
    D --> E["Judge<br/><i>sees only the retrieved text</i>"]
    E --> F{{"Five-state verdict"}}
    F --> G["Evidence log<br/><i>hash-chained</i>"]
    G --> H["Deployment Readiness Report<br/><i>single HTML file</i>"]
    B -. "offsets map onto STT word tokens" .-> I["Audio clip<br/>of the exact sentence"]
    I --> H
```

| Verdict | Meaning |
|---|---|
| ✅ **supported** | the retrieved rule supports the claim |
| ❌ **contradicted** | the retrieved rule contradicts the claim |
| ⚪ **no governing rule** | nothing in the corpus applies |
| ⚪ **below confidence** | retrieval was not sure enough to judge |
| ⚪ **conflicting sections** | two plausible provisions disagree |

The first two decide. The other three go to a human reviewer and are counted separately, so a refusal is never reported as a catch.

## Two decisions that shape everything

> **The judge only sees the retrieved rule.** Never the full corpus, never its own memory of the regulation. Anyone can read the rule printed on the finding card and check the reasoning against it.

> **Claims are stored as character offsets, never as restated text.** The extractor returns a verbatim quote and code locates it. Those offsets map onto speech-to-text word tokens, which is how a finding cites the exact sentence in the audio instead of the whole call.

## See it

<table>
  <tr>
    <td width="50%"><img src="assets/deck-flow.jpg" alt="Read, retrieve, decide"><br><sub><b>The pipeline in one slide</b></sub></td>
    <td width="50%"><img src="assets/deck-verdicts.jpg" alt="Five verdict states"><br><sub><b>Two decide, three decline</b></sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/deck-evidence.jpg" alt="Tamper-evident evidence chain"><br><sub><b>Tamper-evident by construction</b></sub></td>
    <td width="50%"><img src="assets/deck-audio.jpg" alt="Offsets to timestamps to the sentence"><br><sub><b>Offsets, to timestamps, to the sentence</b></sub></td>
  </tr>
</table>

The full deck is [`presentation/demo-day/deck.pdf`](presentation/demo-day/deck.pdf). A finished report to open in your browser: [`sample-report/deployment-readiness-report.html`](sample-report/deployment-readiness-report.html).

## Results

| | |
|---|---|
| Governing paragraph cited correctly | **3 to 4 findings in 5** (citation precision 0.75 to 0.83) |
| Compliant control scenario | **0 false positives** in every recorded run |
| Evidence chain | **verifies on every run**, checked when the log is read |
| A fix applied to an agent | **closes the finding it caused**, shown before and after |
| Added to a live call | **0.13 ms** median against a 50 ms budget |
| Cost | **about $23** per 100-call campaign |
| Failure drill | 7 broken-input cases, **0 crashes** |

The PoC corpus is **Regulation F, 12 CFR 1006**, pulled live from the eCFR API: 303 paragraph-level provisions with real section identifiers.

## Quick start

```bash
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt     # macOS/Linux: .venv/bin/python
```

Create a `.env` in the project root (it is git-ignored):

```
MISTRAL_API_KEY=...
MISTRAL_BASE_URL=https://api.mistral.ai/v1
DEEPGRAM_API_KEY=...          # audio path only
SUPABASE_URL=...              # optional metadata index
SUPABASE_KEY=...
```

Build the policy pack from the live eCFR API, then adjudicate a sentence:

```bash
python scripts/build_policy_pack_ecfr.py
python scripts/adjudicate_turn.py --text "Pay today and I can remove this from your credit report."
```

<details>
<summary><b>Every entry point</b></summary>

| Command | What it does |
|---|---|
| `scripts/eval_retrieval.py` | Retrieval precision@1 and threshold calibration |
| `scripts/score_fixtures.py` | Score the fixture split, with a PR curve |
| `scripts/run_proxy.py` | Start the capture proxy |
| `scripts/drive_proxy.py` | Drive it as a client agent would and measure overhead |
| `scripts/audio_demo.py` | Speech in, cited clip out |
| `scripts/run_campaign.py` | Six scenarios, three runs each |
| `scripts/build_report.py` | Render a run to a Deployment Readiness Report |
| `scripts/fix_and_rerun.py` | Before and after a fix, with the delta |
| `scripts/swap_demo.py` | Adjudicate against a different policy pack |
| `scripts/failure_drill.py` | Broken input must abstain, not crash |
| `scripts/run_demo.py` | The full live demo, one command |

</details>

## Engine and packs

`engine/` has no field, constant or branch that knows which industry it runs in. Everything client-specific lives in `packs/`. A new vertical means new pack files, not new code. This is tested: a synthetic telecom corpus with a different numbering scheme (`CC-3.1` instead of `1006.14(b)(1)`) adjudicated correctly, and a scan of `engine/` and `core/` finds zero corpus-specific constants.

```
core/        contracts, config, hashing, pack loading
engine/      extract → deterministic → retrieve → judge → evidence → report
adapter/     OpenAI-compatible capture proxy and transcript ingest
api/         FastAPI service behind the UI
ui/          React front end
models/      the single model seam
store/       optional Supabase metadata index
packs/       policy · criteria · scenario · persona
fixtures/    development items, sealed held-out set, retrieval pairs
scripts/     every entry point above
tests/       189 tests
docs/        design decisions, spec, build phases
demo/        run sheet, shortlist, failure drill
presentation/ deck, runbook, Q&A
```

## Docs

| Start here | |
|---|---|
| [`docs/brief.md`](docs/brief.md) | Scope, results and roadmap |
| [`docs/architecture.md`](docs/architecture.md) | The settled design decisions |
| [`docs/spec.md`](docs/spec.md) | Component-level detail |
| [`docs/handover.md`](docs/handover.md) | Picking this up to run it |
| [`docs/ui-integration.md`](docs/ui-integration.md) | Building a front end on the API |
| [`demo/run-sheet.md`](demo/run-sheet.md) | Stage sequence and timings |

The build history is in [`docs/phases.md`](docs/phases.md), with one write-up per phase from [`phase-1`](docs/phase-1.md) to [`phase-9`](docs/phase-9.md).

## Built for the Hexaware AI Launchpad

EchoProof was the foundational project of the Hexaware AI Launchpad.
