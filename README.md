<p align="center"><img src="assets/banner.svg" alt="ECHOPROOF" width="100%"></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3dd9d6?style=for-the-badge&logo=python&logoColor=white&labelColor=14181d" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-3dd9d6?style=for-the-badge&logo=fastapi&logoColor=white&labelColor=14181d" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-3dd9d6?style=for-the-badge&logo=react&logoColor=white&labelColor=14181d" alt="React">
  <img src="https://img.shields.io/badge/MIT-3dd9d6?style=for-the-badge&labelColor=14181d" alt="MIT">
</p>

<h3 align="center">Read what the agent said. Find the rule that governs it. Decide from that text alone.</h3>

<p align="center"><img src="assets/ui-claim.jpg" alt="A finding in EchoProof: the agent's words, the governing rule and why it failed" width="100%"></p>

EchoProof checks a voice AI agent **before** it talks to customers. Give it a transcript. It pulls out every factual claim, finds the rule that governs each one in a policy corpus you supply, and returns a verdict that points at the exact text it rests on. Anything it cannot decide goes to a human.

It attaches through an OpenAI-compatible endpoint and never sits in the live call path.

## Why it holds up

- **The judge only sees the retrieved rule.** Never the whole corpus, never its own memory of the regulation. Anyone can read the rule on the finding card and check the reasoning.
- **It declines instead of guessing.** Two verdicts decide, three abstain, and an abstention is never counted as a finding.
- **The evidence chain is tamper-evident.** Every run is a hash-chained log that is verified whenever it is read.
- **New industry, new files, same code.** Everything client-specific lives in `packs/`.

## See it

<table>
  <tr>
    <td width="50%"><img src="assets/ui-trace.jpg" alt="The evidence trace and retrieval field"><br><sub><b>Retrieval to verdict.</b> The rule field, the judge and the sealed result.</sub></td>
    <td width="50%"><img src="assets/ui-evidence.jpg" alt="Proof hashes and the evidence trace"><br><sub><b>The proof.</b> Hashes, model and thresholds behind the decision, then the trace.</sub></td>
  </tr>
</table>

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cd ui && npm ci && npm run build && cd ..
python scripts/run_ui.py                              # http://127.0.0.1:8077
```

Stored runs and the corpus are browsable with no API key. Live adjudication needs a `MISTRAL_API_KEY` in `.env`.

## Go deeper

[Full technical README](DETAILS.md) · [Architecture](docs/architecture.md) · [Limits](docs/limits.md) · [Sample report](sample-report/deployment-readiness-report.html) · [Demo deck](presentation/demo-day/deck.pdf)

Built for the Hexaware AI Launchpad. MIT licensed.
