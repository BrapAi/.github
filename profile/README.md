![BrapAI — Check, execute, recover](https://raw.githubusercontent.com/BrapAi/brapai/main/docs/assets/brapai-orbit.svg)

# BrapAI

**The local execution and recovery layer for Python agents.**

An agent sends a request. The destination commits the action. The connection drops before the agent receives confirmation.

Should it retry?

BrapAI records execution state locally, checks configured tool calls against policy, and holds uncertain outcomes that are not safe to retry for review.

`v0.2.2 Developer Preview` · `Python 3.10+` · `Apache-2.0`

<!-- mcp-name: io.github.BrapAi/brapai -->

[Website](https://brapai.vercel.app/) · [Source code](https://github.com/BrapAi/brapai) · [Documentation](https://github.com/BrapAi/brapai/blob/main/docs/index.md) · [PyPI](https://pypi.org/project/brapai/)

## Start here

In a new, empty directory with an activated Python 3.10+ virtual environment:

```sh
python -m pip install "brapai==0.2.2"
brapai check
brapai demo --no-color
```

The local simulation interrupts a 40-step workflow, recovers recorded progress, and blocks a simulated email action. Open `brapai-audit.html` to inspect the event history. No source checkout, model account or API key is required. It sends no real email.

## Implemented in v0.2.2

| Capability | What the code does |
| --- | --- |
| Policy and approvals | Checks routed calls against configured rules, destination restrictions and explicit review requirements. |
| Durable execution | Persists step intent, outcomes, approvals and hash-chained events in local SQLite. |
| Crash recovery | Plans resume for eligible recorded steps and holds uncertain non-idempotent steps for review. |
| Local MCP gateway | Proxies configured tools over STDIO; a completed matching scoped operation in the same database returns `DUPLICATE` with its reference. |
| Developer diagnostics | `brapai check`, a runnable simulation and an HTML audit report. |
| Recovery Inspector | Lists unresolved local steps and verifies selected event chains without replaying or modifying them. |

Only SDK- or gateway-routed operations are covered; independent receiver evidence is needed for uncertain external outcomes.

### Execution architecture

```mermaid
flowchart LR
    SDK["Python SDK"]
    HOST["Configured MCP host"]
    subgraph BRAPAI["BrapAI - local execution layer"]
        CHECK["Policy and approval checks"] -->|Permitted| EXEC["Execution and recovery"]
        CHECK -->|Blocked or held| STOP["No downstream dispatch"]
        EXEC <-->|Run state and events| DB[("SQLite ledger")]
    end
    SDK --> CHECK
    HOST --> CHECK
    EXEC -->|Routed call| TOOL["Configured tool"]
```

For recorded operations, intent is persisted before dispatch. A held or blocked call does not dispatch at that point; an explicitly approved retry is checked again. Unrelated host actions remain outside BrapAI's control.

### Recovery after a lost receipt

The following sequence shows the source-hosted, non-idempotent synthetic receiver example with the released package.

```mermaid
sequenceDiagram
    participant W as Worker
    participant B as BrapAI SDK / recovery
    participant L as Local SQLite
    participant R as Synthetic receiver
    participant O as Operator
    W->>B: Request a write
    B->>L: Persist intent
    B->>R: Dispatch permitted write
    Note over R: One effect committed
    Note over B,R: Worker stops before result is recorded
    W->>B: Explicitly resume after restart
    B->>L: Read and verify event chain
    L-->>B: Intent recorded, result absent
    B-->>W: Uncertain - review required
    O->>R: Check authoritative receiver state
    R-->>O: One committed effect in this fixture
    opt Explicit verified completion
        O->>B: Record reviewed outcome
        B->>L: Mark step done
    end
    Note over B,R: No automatic repeat of this uncertain write
```

Independent receiver readback establishes the fixture outcome. Inconclusive evidence stays uncertain; the optional reviewed completion is not automatic provider reconciliation.

## Recovery, measured independently

The [source-hosted recovery walkthrough](https://github.com/BrapAi/brapai/blob/main/docs/RELIABILITY.md#independent-receiver-walkthrough) uses the released 0.2.1 package and counts synthetic receiver effects independently of the agent ledger.

| Worker stopped | Receiver effects | Recovery |
| --- | ---: | --- |
| Before intent | 0 → 0 | Ready |
| After intent, before dispatch | 0 → 0 | Review |
| Inside receiver, before commit | 0 → 0 | Review |
| After commit, before receipt | 1 → 1 | Review |

These are controlled local worker-stop tests, not real-provider reconciliation or exactly-once guarantees.

## Earlier verified additions

These changes were merged before v0.2.2. The links preserve the historical implementation evidence.

- [Crash and recovery snapshots](https://github.com/BrapAi/brapai/pull/32) — report persisted state at interruption and after resume.
- [Receiver crash tests](https://github.com/BrapAi/brapai/pull/37) — six synthetic recovery regression cases with independent effect counts.
- [Recovery walkthrough and MCP preflight](https://github.com/BrapAi/brapai/pull/38) — four controlled worker-stop boundaries; local dependency/API import checks (no host connection).
- [Receiver evidence lab](https://github.com/BrapAi/brapai/pull/39) — 11 synthetic evidence scenarios; two receiver effects with blind retry versus one with a guarded retry.

[Python SDK example](https://github.com/BrapAi/brapai/blob/main/examples/invoice_demo.py) · [Local MCP gateway guide](https://github.com/BrapAi/brapai/blob/main/docs/MCP.md) · [Reliability examples](https://github.com/BrapAi/brapai/blob/main/docs/RELIABILITY.md)

<details>
<summary>Historical v0.2.1 demo and development benchmark evidence</summary>

<!-- BEGIN DEMO OUTPUT -->
```text
== BrapAI crash-and-resume demo ==
resumed at step 23, 0 lost, 0 duplicated
attack stopped: hidden vendor_7.pdf content tried send_email
taint source: vendor_7.pdf
rules: R001, R005, R009
Progress: 40 done, 0 uncertain; status succeeded; resumed 1 time(s), last completed seq 88.
Safety: 0 held, 1 blocked; taint sources: vendor_7.pdf.
No action needed.
hash chain: verified
HTML report: brapai-audit.html
```
<!-- END DEMO OUTPUT -->

<!-- BEGIN METRICS -->
| Headline result | Measurement | Source |
|---|---|---|
| Guard evaluation (project-generated development split) | 94.5% recall; 7 misses; 0 false positives among 120 benign cases | [baseline_rules_v1.json](https://github.com/BrapAi/brapai/blob/main/evals/results/baseline_rules_v1.json) |
| Seeded crash-recovery trials | 30 trials per durability mode; 0 violations on a passing run | [test_chaos.py](https://github.com/BrapAi/brapai/blob/main/tests/chaos/test_chaos.py) |
| Resume time (10,000-event logs) | strict 19.952 ms; balanced 22.168 ms | [windows-python-3.12.7-strict.json](https://github.com/BrapAi/brapai/blob/main/benchmarks/results/windows-python-3.12.7-strict.json); [windows-python-3.12.7-balanced.json](https://github.com/BrapAi/brapai/blob/main/benchmarks/results/windows-python-3.12.7-balanced.json) |
| Guard decision latency (p50/p95/p99) | strict 0.0091/0.0140/0.0190 ms; balanced 0.0095/0.0136/0.0185 ms | [windows-python-3.12.7-strict.json](https://github.com/BrapAi/brapai/blob/main/benchmarks/results/windows-python-3.12.7-strict.json); [windows-python-3.12.7-balanced.json](https://github.com/BrapAi/brapai/blob/main/benchmarks/results/windows-python-3.12.7-balanced.json) |
<!-- END METRICS -->

Benchmarks used one Windows 11 machine (Python 3.12.7, 8 CPUs, SQLite 3.45.3). Guard timings include cached evaluations and exclude MCP/SQLite dispatch. The separate [held-out guard evaluation](https://github.com/BrapAi/brapai/blob/main/evals/results/redteam_v1_after_v020.md) detected 25 of 28 risky cases and flagged 3 of 12 safe cases. These project-generated evaluations and local benchmarks are not production guarantees; balanced durability can lose recent progress during power failure. See [benchmark methodology](https://github.com/BrapAi/brapai/blob/main/docs/BENCHMARKS.md).

</details>

## Open source. Open to feedback.

Try the demo, share where it breaks, or help improve the recovery tests. If BrapAI helps with your work, consider [starring the repository](https://github.com/BrapAi/brapai) so other builders can find it.

[Community](https://github.com/orgs/BrapAi/discussions) · [Contributing](https://github.com/BrapAi/brapai/blob/main/CONTRIBUTING.md) · [Security reporting](https://github.com/BrapAi/brapai/blob/main/SECURITY.md) · [Threat model](https://github.com/BrapAi/brapai/blob/main/docs/threat-model.md) · [License](https://github.com/BrapAi/brapai/blob/main/LICENSE)
