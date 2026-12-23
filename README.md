# Trakshan Mishra

**AI engineer. I build retrieval and evaluation tooling for LLM agents, and I fix the open-source tools those agents run on.**

India, open to relocation and remote · [Email](mailto:trakshanmishra477@gmail.com) · [LinkedIn](https://www.linkedin.com/in/trakshan-mishra-100b08206/) · [PyPI](https://pypi.org/project/diffcontext/)

| Result | Where to check it |
|---|---|
| Co-author of a **PostgreSQL core** use-after-free fix, back-patched to version 14 | [postgres/postgres `e5f6a7a28`](https://github.com/postgres/postgres/commit/e5f6a7a28) |
| LLM pass@1 went from **5.5% to 25.8%** when my retrieval engine supplied the context | [DiffContext results](https://github.com/trakshan-mishra/Diffcontext/blob/main/benchmarks/contextbench/RESULTS.md) |
| Correctness fix merged into a code-intelligence engine with 49k stars (**+1,607 lines, tests included**) | [GitNexus #4169](https://github.com/abhigyanpatwari/GitNexus/pull/4169) |
| Moved Kubeflow's MCP server to FastMCP 4 and MCP SDK v2 | [kubeflow/mcp-server #292](https://github.com/kubeflow/mcp-server/pull/292) |
| Personal-data detector with **zero findings on 1,956 clean documents** | [leakmap benchmark](https://github.com/trakshan-mishra/leakmap/blob/main/benchmark/independent.md) |

## PostgreSQL core

**Co-author of [`e5f6a7a28`: Don't free a cached RI plan that may be in use](https://github.com/postgres/postgres/commit/e5f6a7a28)**, committed November 2026 and back-patched to version 14.

- **The bug:** a foreign-key check can run user code, such as a trigger, that starts a second check on the same constraint. If the cached plan is invalidated in between, the inner check frees it while the outer one is still executing it, and the backend reads freed memory.
- **The fix:** PostgreSQL now keeps a stack of the plans being executed. An invalid plan that is still in use is set aside and freed only when the last check using it finishes.
- **Credits:** Lucas Jeffrey is the lead author, and Amit Langote is a co-author and the committer. Discussion and patch history are in [CommitFest #6825](https://commitfest.postgresql.org/patch/6825/).

I also review patches as `trakshanm`:

- [#7345](https://commitfest.postgresql.org/patch/7345/): clear `FatalError` earlier during crash restart. Committed.
- [#7296](https://commitfest.postgresql.org/patch/7296/): assertion failure in a parallel plan with a sort. Ready for Committer.
- [#7556](https://commitfest.postgresql.org/patch/7556/): uncancellable infinite loop in `xpath()`. Ready for Committer.

## DiffContext: a context compiler for coding agents

[Code](https://github.com/trakshan-mishra/Diffcontext) · `pip install diffcontext` · Python, zero runtime dependencies, CLI and MCP server

An agent about to change a function needs the callers that will break, the subclasses that override it and the tests that cover it. DiffContext finds them and packs them into a token budget.

```mermaid
flowchart LR
  A[git diff] --> B[Changed functions]
  B --> C[Dependency graph]
  B --> D[BM25]
  C --> E[Fused ranking]
  D --> E
  E --> F[Token budget]
  F --> G[LLM-ready context]
```

- **Does the model do better?** On 128 ContextBench tasks scored by each repository's own tests, pass@1 rose from 5.5% to 25.8% (exact McNemar p < 0.0001).
- **Is retrieval better than grep?** Over 701 real commits in 9 repositories, recall at 8k tokens is 0.576, against 0.215 for grep.
- **What does that not prove?** Every arm was given the correct edit location, 121 of the 128 tasks are Django, and precision is below 0.1 by default.
- **Did I check my own numbers?** Yes, and three published claims failed. I corrected them and [wrote up what went wrong](https://github.com/trakshan-mishra/Diffcontext/blob/main/docs/auditing-my-own-benchmark.md).

## Merged open-source work

I have 21 pull requests merged into repositories I don't own: 12 in open-source projects and 9 in a client's production codebase.

| Project | The problem | What I changed |
|---|---|---|
| **GitNexus** [#4169](https://github.com/abhigyanpatwari/GitNexus/pull/4169) | Impact analysis said "0 callers, exact" when it had silently dropped a call behind a `try/except ImportError` fallback | It records each dropped call and reports the count as a lower bound, so an agent no longer trusts a false zero |
| **Kubeflow MCP Server** [#292](https://github.com/kubeflow/mcp-server/pull/292) | It had to support the sessionless 2026-07-28 MCP protocol without breaking older clients | Upgraded to FastMCP 4 and SDK v2, restored tool tags that v2 dropped, and kept stray prints out of the stdio stream |
| **Comet Opik** [#7981](https://github.com/comet-ml/opik/pull/7981) | A `return` inside `finally` swallowed exceptions, so failing Anthropic streams ended silently | Errors now reach the caller |
| **Apache Superset** [#44773](https://github.com/apache/superset/pull/44773) | Legacy charts with an ad hoc time column crashed with `unhashable type: 'dict'` | Matches the column by its SQL expression |
| **Meta Astryx** [#5681](https://github.com/meta/astryx/pull/5681) | A focus trap restored focus it never held, leaving Typeahead inputs stuck closed | Restores focus only if it entered the trap |
| **OpenArm Dataset** [#75](https://github.com/enactic/openarm_dataset/pull/75) | The validator accepted invalid robot poses | Rejects non-finite and zero-norm quaternions |

**Also merged:** [Arize Phoenix #16802](https://github.com/Arize-ai/phoenix/pull/16802), [AgentBus Cockpit #71](https://github.com/StaysUp/agentbus-cockpit/pull/71), [Lamatic AgentKit #369](https://github.com/Lamatic/AgentKit/pull/369), [Meshery #26209](https://github.com/meshery/meshery/pull/26209), [Darnit #1073](https://github.com/darnitdevorg/darnit/pull/1073). Co-author of timelock tests in [bdk_wallet](https://github.com/bitcoindevkit/bdk_wallet/commit/2e3a2a3b9) (Rust, Bitcoin).

**In review:** Katib `list_jobs` failure in [kubeflow/sdk #826](https://github.com/kubeflow/sdk/pull/826), evaluator revisions across the Python SDK and Java backend in [comet-ml/opik #8064](https://github.com/comet-ml/opik/pull/8064).

## More projects

- **[leakmap](https://github.com/trakshan-mishra/leakmap)**: runs your tests behind a proxy, finds personal data leaving for third parties, and fails CI when a new flow appears. It decodes JSON, base64 and OpenTelemetry protobuf, and was tested on 133,194 public documents with the rules frozen first.
- **[stepfix](https://github.com/trakshan-mishra/stepfix)**: AI tech support on open-weight models. The model can only pick steps from a reviewed script library and never writes a command itself.
- **[TradeTrack Pro](https://github.com/trakshan-mishra/tradetrack-pro)**: market dashboard and finance tracker with FastAPI, MongoDB, React and live prices over WebSocket. [Live site](https://tradetrack-pro.pages.dev).

## Experience

| Role | When | What I did |
|---|---|---|
| **AI Engineer (Contract)**, UK healthtech startup | Oct 2026 to present | Merged 9 pull requests into a production TypeScript and PostgreSQL platform, covering bug fixes, tests and safer message handling |
| **Software Engineer (Contract)**, Turing | Aug to Nov 2026 | Built Python connectors and test environments for AI agents with Docker and Kubernetes |
| **Independent developer** | Feb 2025 to Aug 2026 | Built DiffContext and TradeTrack Pro, and contributed upstream |
| **Software Engineer**, NextGen Invent | Sep 2024 to Jan 2025 | Cut API response times 35% by redesigning PostgreSQL schemas and REST APIs |
| **AI Engineer Intern**, Modern Monk Labs | Jun to Sep 2024 | Served deep-learning models at 150 concurrent requests per second with FastAPI |

## Skills

- **AI:** LLM agents, RAG, MCP, LangChain, LangGraph, BM25, embeddings, LLM evaluation
- **Backend:** Python, TypeScript, SQL, FastAPI, Django REST, PostgreSQL, MongoDB, React
- **Infrastructure:** Docker, Kubernetes, GitHub Actions, OpenTelemetry, Sentry, Linux

**Certification:** [SAP Certified - SAP Generative AI Developer](https://www.credly.com/badges/1d833307-8bec-47b2-b02b-e68c2c60503f), March 2026<br>
**Education:** B.Tech, Electronics and Communication Engineering, Jaypee Institute of Information Technology, 2020 to 2024
