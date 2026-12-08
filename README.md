# BrapAI

[![CI Status](https://img.shields.io/github/actions/workflow/status/brapai/brapai/ci.yml?branch=main)](https://github.com/brapai/brapai/actions)
[![PyPI Version](https://img.shields.io/pypi/v/brapai)](https://pypi.org/project/brapai/)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Models-yellow)](https://huggingface.co/brapai)

**BrapAI is the reliability and safety layer for AI agents.** Long jobs never lose their place, risky actions get stopped, and it runs locally on your machine with our own small models—no third-party AI APIs required.

![BrapAI Demo: Agent crash, state resume, and risky action hold](docs/assets/demo.gif)

---

## The Problem

AI agents fail quietly on long jobs. They crash and forget where they were, repeat expensive or destructive steps, and sometimes obey prompt injections hidden in the data they read. Nobody finds out until the damage is done.

## What BrapAI Does

* **Remembers:** Every tool call and state transition is recorded in an immutable, append-only event log.
* **Resumes:** After a crash or timeout, execution continues from the exact last checkpoint with zero lost state or repeated steps.
* **Guards:** Risky, destructive, or off-goal actions are automatically intercepted and held for human approval.
* **Summarizes:** Operators receive a concise run digest, and an immediate alert only when an action requires a decision.
* **Archives:** Upon job completion, the encrypted execution log is sealed and stored directly in your own infrastructure.

## Quickstart

Get a local crash-and-resume demo running in under 60 seconds:

**1. Install the package**

```bash
pip install brapai
```

**2. Run the interactive local demo**

```bash
brapai demo
```

**3. Guard an agent tool function**

```python
from brapai import guard, CheckpointRunner

@guard(risk_threshold="medium")
def execute_sql_query(query: str) -> list[dict]:
    # Your existing database execution logic
    return db.run(query)

runner = CheckpointRunner(job_id="nightly-sync-01")
runner.run(my_agent_workflow)
```

For full configuration options, see the [Documentation](docs/README.md).

## How It Works

```text
+---------------+       +---------------------------------------+       +------------------+
|               |       |             BrapAI Layer              |       |                  |
|  Your Agent   | ----> |  1. Policy & Small Risk Model Guard   | ----> |  External Tools  |
|  (Any Stack)  |       |  2. Append-Only Checkpoint Logger     |       |  (APIs, DB, OS)  |
|               | <---- |  3. Crash Recovery & State Replay     | <---- |                  |
+---------------+       +---------------------------------------+       +------------------+
                                            |
                                            v (High-risk action held)
                                 [ Operator Approval ]
```
<img width="1536" height="1024" alt="Designer" src="https://github.com/user-attachments/assets/a88cee7e-734a-433d-a7aa-8ee5a1271fdc" />


## Free vs. Pro

| Feature | Open Core (Free) | BrapAI Pro |
| :--- | :--- | :--- |
| **Execution Log** | Local append-only event log | Local + centralized audit export |
| **Fault Tolerance** | Automatic checkpoint & resume | Automatic checkpoint & resume |
| **Action Guard** | Static rules + open base risk model | Drift detector + custom tunable policies |
| **Approvals & Alerts** | Terminal prompts & email digests | Interactive Slack & email approval buttons |
| **State & Memory** | Standard checkpoint state | Advanced cross-run memory & log search |
| **Storage Vault** | Local encrypted storage | Cloud vault integration (S3, GCS, Azure) |
| **Access Control** | Single operator | Multi-seat workspaces & RBAC roles |
| **Support** | Community (GitHub Issues & Discord) | Dedicated email support with SLA |

## Models

BrapAI uses purpose-built, lightweight classification models trained to detect prompt injections, privilege escalation, and goal drift without sending your data to external LLM providers.

* **Repository:** [huggingface.co/brapai](https://huggingface.co/brapai)
* **Base Model (`brapai-guard-small-v0.1`):** ~135M parameters | ~270 MB memory footprint | < 18 ms p95 CPU inference latency.
* **Benchmarks:** Full precision, recall, and false-positive rates across prompt-injection and tool-misuse suites are published on the [Hugging Face Model Card](https://huggingface.co/brapai).

## Honest Limits

* **Risk reduction, not elimination:** BrapAI reduces the blast radius of agent failures. It does not guarantee total safety.
* **Model fallibility:** The risk classifier can miss novel attacks and can occasionally flag benign actions as risky. Check the model card for current false-positive/false-negative rates.
* **Internal evaluation baseline:** Current benchmark metrics rely on our internal test suite. Independent red-teaming and third-party evaluations are actively encouraged.
* **Fail-closed behavior:** If the local risk model fails to load or times out, high-risk actions are held for manual review rather than automatically allowed.
* **Alpha status (`0.x`):** BrapAI is early-stage software. Expect breaking API and log-schema changes across `0.x` releases.

## Security and Privacy

* **Zero default telemetry:** BrapAI sends no usage data, metrics, or payloads unless you explicitly opt in.
* **Data sovereignty:** All execution logs, checkpoints, and encryption keys remain exclusively on your own storage.
* **Vulnerability reporting:** Please report security issues privately to `adityaaconnecti@gmail.com`. See [SECURITY.md](SECURITY.md) for PGP keys and disclosure timelines.

## Roadmap

See [ROADMAP.md](ROADMAP.md) for upcoming `0.x` milestones, including multi-agent tracing, OpenTelemetry exporters, and additional framework adapters.

## Community and Contributing

We welcome bug reports, benchmark datasets, and pull requests.

* **Contributing Guide:** Read [CONTRIBUTING.md](CONTRIBUTING.md) for local setup, test suites, and PR guidelines.
* **Code of Conduct:** Participation is governed by our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
* **Discussions & Issues:** Open a ticket using our [Issue Templates](.github/ISSUE_TEMPLATE/) or join the discussion on GitHub.

## License

The BrapAI Open Core is licensed under the [Apache License 2.0](LICENSE). Enterprise and Pro features are governed by a separate commercial license.
