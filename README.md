# PharmaX

**Spot medicine shortages early. Get essential supplies where they're needed.**

PharmaX combines manufacturer evidence with hospital inventory data to forecast shortages and evaluate redistribution options. Every proposal links back to its supporting evidence and remains subject to human review.

Built for the **Open Agent Hackathon 2026 · Reasoning Architecture**.

[Watch the demo](https://drive.google.com/file/d/1VFFi75TyhqL5BRMRR5xzzoeVcUlHfIXi/view?usp=sharing) · [Presentation](PharmaX_Hackathon_Submission_Deck_Final.pdf) · [PowerPoint](PharmaX_Hackathon_Submission_Deck_Final.pptx)

## What it does

- Matches medicine identities across manufacturer and hospital records.
- Forecasts shortages using inventory, demand, and supported supply assumptions.
- Evaluates transfers against stock, timing, and donor-hospital constraints.
- Provides a dashboard and offline chat with source citations and what-if calculations.

| Geographic overview | Situation and product matching |
| --- | --- |
| ![PharmaX geographic overview](docs/assets/overview.png) | ![Situation and product matching](docs/assets/situation.png) |

| Agent activity | Mitigation decisions |
| --- | --- |
| ![Recorded specialist activity](docs/assets/agents.png) | ![Proposed transfers and alternatives](docs/assets/decisions.png) |

<details>
<summary>View evidence-backed chat</summary>

![Chat response with a source citation and hypothetical calculation](docs/assets/chat.png)

</details>

## Quickstart

Requires **Python 3.12**, **uv**, and **Node 24**. The local demo needs no GPU or paid inference credentials.

```sh
git clone https://github.com/Yuvraj-Agarwal-101/PharmaX.git
cd PharmaX
uv sync --locked --all-groups
uv run python scripts/prepare_demo.py --fetch-sources
uv run python scripts/pharmax_demo.py --serve --port 8898 --output-dir .runtime/demo
```

The first setup downloads and verifies the demo's manufacturer documents. Subsequent sample execution and chat use local evidence.

In a second terminal, from the repository root:

```sh
cd phases/phase_01_foundation/dashboard_design
npm ci
PHARMAX_API_TARGET=http://127.0.0.1:8898 npm run dev -- --port 5195 --strictPort
```

Open [localhost:5195](http://127.0.0.1:5195) to explore **Investigation, Situation, Agent activity, Decisions, and Chat**.

Windows setup, version checks, and troubleshooting are in the [technical guide](docs/TECHNICAL_GUIDE.md#quickstart).

## Case study

The Hurricane Helene demo pairs historical Baxter North Cove notices with a **synthetic three-hospital network**.

| 14-day network projection | Bags |
| --- | ---: |
| Unmet demand before mitigation | 342 |
| Unmet demand after evaluated mitigation | 6 |

These are modeled results, not executed transfers or clinical outcomes. Pharmacy and logistics teams must review and authorize any real action. [Case details and assumptions](docs/TECHNICAL_GUIDE.md#measured-hurricane-helene-case-study).

The demo also includes three editable inventory scenarios: baseline central unmet demand is **172 bags**, adding 100 synthetic bags reduces it to **72**, and adding 300 reduces it to **0**. [Reproduce the scenarios](docs/TECHNICAL_GUIDE.md#three-reproducible-inputs).

## How it works

Source evidence and inventory records feed identity reconciliation and shortage forecasts. Specialist findings are validated before they inform mitigation proposals. Operators can inspect accepted findings, rejected alternatives, and source citations.

- **Backend:** Python, Pydantic, SQLite, deterministic FEFO forecasting, local HTTP API.
- **Frontend:** React, TypeScript, Vite, Three.js.
- **Recorded integrations:** Zetaris, Meterless Nightshift, NVIDIA Nemotron, and H-MEM.

The saved specialist run contains **12 roles and 11 accepted findings**. Current demo chat uses deterministic tools; it does not start new model inference.

[Architecture and integration details](docs/TECHNICAL_GUIDE.md#system-architecture) · [Execution evidence](docs/TECHNICAL_GUIDE.md#real-execution-evidence)

## Development

```sh
uv run pytest -q phases/phase_06_helene/tests/test_chat.py
uv run ruff check contracts phases scripts/verify.py
```

See [release checks](docs/RELEASE_CHECKS.md) for recorded verification, and the [technical guide](docs/TECHNICAL_GUIDE.md#tests-and-troubleshooting) for frontend checks and troubleshooting.

The project is a local development demo. Hospital operations are simulated, and outputs are proposals for review. [Data provenance and boundaries](docs/PROVENANCE.md).

## Team

Developed jointly by **Sidhant S Jha** and **Yuvraj Agarwal**. Sidhant is the submitting maintainer. [Upstream repository](https://github.com/sidhantjha/PharmaX).

[MIT License](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
