# Hi, I'm Trakshan

I find bugs in tools that developers and AI agents depend on, and I get the fixes merged.

## Merged upstream

| | Project | What was broken, and what I fixed | Change |
|---|---|---|---|
| <img src="https://avatars.githubusercontent.com/u/177543?s=64" width="32" alt=""> | **PostgreSQL**<br>![stars](https://img.shields.io/github/stars/postgres/postgres?style=flat-square&label=%E2%98%85&color=555) | Nested foreign-key checks could free a query plan that was still running. Co-authored the fix, back-patched to version 14 | [`e5f6a7a28`](https://github.com/postgres/postgres/commit/e5f6a7a28) |
| <img src="https://avatars.githubusercontent.com/u/126312502?s=64" width="32" alt=""> | **GitNexus**<br>![stars](https://img.shields.io/github/stars/abhigyanpatwari/GitNexus?style=flat-square&label=%E2%98%85&color=555) | Impact analysis told agents a function had exactly 0 callers after silently dropping one | [#4169](https://github.com/abhigyanpatwari/GitNexus/pull/4169) |
| <img src="https://avatars.githubusercontent.com/u/33164907?s=64" width="32" alt=""> | **Kubeflow MCP Server**<br>![stars](https://img.shields.io/github/stars/kubeflow/mcp-server?style=flat-square&label=%E2%98%85&color=555) | Moved the server to FastMCP 4 and MCP SDK v2, serving the new sessionless protocol and the older one together | [#292](https://github.com/kubeflow/mcp-server/pull/292) |
| <img src="https://avatars.githubusercontent.com/u/31487821?s=64" width="32" alt=""> | **Comet Opik**<br>![stars](https://img.shields.io/github/stars/comet-ml/opik?style=flat-square&label=%E2%98%85&color=555) | Failing Anthropic streams ended silently because tracing swallowed the exception | [#7981](https://github.com/comet-ml/opik/pull/7981) |
| <img src="https://avatars.githubusercontent.com/u/47359?s=64" width="32" alt=""> | **Apache Superset**<br>![stars](https://img.shields.io/github/stars/apache/superset?style=flat-square&label=%E2%98%85&color=555) | Legacy charts with an ad hoc time column crashed with `unhashable type: 'dict'` | [#44773](https://github.com/apache/superset/pull/44773) |
| <img src="https://avatars.githubusercontent.com/u/69631?s=64" width="32" alt=""> | **Meta Astryx**<br>![stars](https://img.shields.io/github/stars/meta/astryx?style=flat-square&label=%E2%98%85&color=555) | A focus trap restored focus it never held, leaving Typeahead inputs stuck closed | [#5681](https://github.com/meta/astryx/pull/5681) |
| <img src="https://avatars.githubusercontent.com/u/211921481?s=64" width="32" alt=""> | **OpenArm Dataset**<br>![stars](https://img.shields.io/github/stars/enactic/openarm_dataset?style=flat-square&label=%E2%98%85&color=555) | The validator accepted robot poses with non-finite or zero-norm quaternions | [#75](https://github.com/enactic/openarm_dataset/pull/75) |

**Also merged:** [Arize Phoenix #16802](https://github.com/Arize-ai/phoenix/pull/16802) · [AgentBus Cockpit #71](https://github.com/StaysUp/agentbus-cockpit/pull/71) · [Lamatic AgentKit #369](https://github.com/Lamatic/AgentKit/pull/369) · [Meshery #26209](https://github.com/meshery/meshery/pull/26209) · [Darnit #1073](https://github.com/darnitdevorg/darnit/pull/1073) · co-authored timelock tests in [bdk_wallet](https://github.com/bitcoindevkit/bdk_wallet/commit/2e3a2a3b9)

**In review:** [kubeflow/sdk #826](https://github.com/kubeflow/sdk/pull/826) · [comet-ml/opik #8064](https://github.com/comet-ml/opik/pull/8064) · [BerriAI/litellm #38212](https://github.com/BerriAI/litellm/pull/38212)

## Three fixes up close

### PostgreSQL: a plan freed while it was still running

```text
outer foreign-key check   runs a cached plan
  └─ a trigger fires      invalidates that plan
       └─ inner check     sees an invalid plan and frees it
outer check continues     reads freed memory
```

PostgreSQL now keeps a stack of the plans being executed. An invalid plan that is still on the stack is set aside and freed only when the last check using it finishes.

Lucas Jeffrey is the lead author, and Amit Langote is a co-author and the committer. [Commit](https://github.com/postgres/postgres/commit/e5f6a7a28) · [Patch history](https://commitfest.postgresql.org/patch/6825/)

### GitNexus: "0 callers" that wasn't true

```python
try:
    from pkg.fast import speedy
except ImportError:
    speedy = None

def run():
    return speedy()   # this call was dropped, and nothing said so
```

```diff
- impactedCount: 0   epistemic: "exact"
+ epistemic: "lower-bound"   1 call site was dropped, actual impact may be higher
```

An agent that trusts the first answer could delete a function that is still in use. [Pull request](https://github.com/abhigyanpatwari/GitNexus/pull/4169)

### Comet Opik: one `return` that hid every error

```diff
  finally:
-     if not hasattr(self, "opik_tracked_instance"):
-         return            # discards the exception in flight
-     delattr(self, "opik_tracked_instance")
+     if hasattr(self, "opik_tracked_instance"):
+         delattr(self, "opik_tracked_instance")
```

A maintainer then fixed the same pattern in the Bedrock and Mistral integrations, [with credit](https://github.com/comet-ml/opik/pull/8023). In Bedrock it could make unrelated boto3 reads return `None`. [Pull request](https://github.com/comet-ml/opik/pull/7981)

## PostgreSQL patch reviews

I review and test other people's patches as `trakshanm`.

- [#7345](https://commitfest.postgresql.org/patch/7345/): clear `FatalError` earlier during crash restart. **Committed.**
- [#7296](https://commitfest.postgresql.org/patch/7296/): assertion failure in a parallel plan with a sort. Ready for Committer.
- [#7556](https://commitfest.postgresql.org/patch/7556/): uncancellable infinite loop in `xpath()`. Ready for Committer.

## What I build

**[DiffContext](https://github.com/trakshan-mishra/Diffcontext)** gives a coding agent only the callers, overrides and tests that a change can break. On 128 benchmark tasks it took pass@1 from **5.5% to 25.8%**, with the edit location given. I also [audited my own benchmark](https://github.com/trakshan-mishra/Diffcontext/blob/main/docs/auditing-my-own-benchmark.md) and corrected three claims that failed.

**[leakmap](https://github.com/trakshan-mishra/leakmap)** shows what personal data your app sends to third parties and fails CI when a new flow appears. It gave **zero false alarms on 1,956 clean documents**.

**[stepfix](https://github.com/trakshan-mishra/stepfix)** is AI tech support in which the model can never write a command itself.

---

Open to AI and backend engineering roles, remote or with relocation: [LinkedIn](https://www.linkedin.com/in/trakshan-mishra-100b08206/) · [trakshanmishra477@gmail.com](mailto:trakshanmishra477@gmail.com)
