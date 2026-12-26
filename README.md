# Hi, I'm Trakshan

I work on developer tools, AI agents and backend software.

## Open source

- **PostgreSQL**: co-author of a committed fix (lead author Lucas Jeffrey, committer Amit Langote), backpatched to 14. Nested foreign-key checks could free a query plan still in use. [`e5f6a7a28`](https://github.com/postgres/postgres/commit/e5f6a7a28) · [Patch history](https://commitfest.postgresql.org/patch/6825/)
- **vLLM**: Fixed the DeepSeek V4/V3.2 tool-call parsers dropping a self-closing invoke tag, in both the Python and Rust parsers. [#77958](https://github.com/vllm-project/vllm/pull/77958) (in review)
- **GitNexus**: Fixed impact analysis reporting exactly 0 callers when it had dropped a call site. [#4169](https://github.com/abhigyanpatwari/GitNexus/pull/4169)
- **Comet Opik**: Fixed tracing that suppressed exceptions in Anthropic streams. [#7981](https://github.com/comet-ml/opik/pull/7981)


I also review and test PostgreSQL patches as `trakshanm`. [#7345](https://commitfest.postgresql.org/patch/7345/) committed, [#7296](https://commitfest.postgresql.org/patch/7296/), [#7556](https://commitfest.postgresql.org/patch/7556/) and [#7716](https://commitfest.postgresql.org/patch/7716/) ready for committer.

## Projects

[DiffContext](https://github.com/trakshan-mishra/Diffcontext) ([PyPI](https://pypi.org/project/diffcontext/)) finds callers, overrides and tests that a code change could break. On 128 benchmark tasks with the edit location given, pass@1 went from 5.5% to 25.8%.

[leakmap](https://github.com/trakshan-mishra/leakmap) tracks personal data sent to third parties and fails CI on new flows. Zero false alarms on 1,956 clean documents.

[stepfix](https://github.com/trakshan-mishra/stepfix) is an AI assistant for service centres.

Open to AI and backend engineering roles, remote or with relocation.

 [trakshanmishra477@gmail.com](mailto:trakshanmishra477@gmail.com)
