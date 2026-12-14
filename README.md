# Hi, I'm Rick

**Senior Quality Engineer | SDET | AI Agent Reliability & Test Infrastructure**

I build automated tests for APIs, web apps, and endpoint software. At DNSFilter, I owned macOS release readiness and built an AI testing agent that cut macOS regression testing time by roughly 40%.

I'm open to remote US roles in quality engineering, test automation, and AI agent reliability. [LinkedIn](https://www.linkedin.com/in/rickykcohen/) · [Portfolio](https://rick-learns.dev)

### What I've built

- **Test automation** · 150+ Pytest API and integration tests and 30+ Playwright end-to-end tests. The Playwright suite stayed below a 4% flake rate in CI.
- **Endpoint diagnostics** · A Go tool that customer IT teams deployed across 81K+ macOS endpoints.
- **Agent evaluations** · A 54-case suite for triagewright that checks the agent's tool calls. The agent requires human approval for refunds.

### Selected projects

| Project | What you'll find |
| --- | --- |
| [OrderProof](https://github.com/rick-learns/orderproof) | Runs eight Android checkout scenarios and checks the payment ledger with SQL. It catches a duplicate charge the screen never shows. [Test results](https://github.com/rick-learns/orderproof/blob/main/docs/results.md) |
| [Lookout](https://rick-learns.dev/lookout/) | AI testing agent that checks whether a bug fix meets the acceptance criteria in its ticket. On 19 real bugs from SQLGlot, ESLint, and Prettier it passed `0` of `57` planted wrong fixes. The demo and results are public. The code is private. |
| [triagewright](https://github.com/rick-learns/triagewright) | Local-first AI support agent with MCP tools, RAG, code-enforced refund guardrails, and trace-based evals (`50/54` passing, `0` unsafe actions) |
| [r-kernel-lab](https://github.com/rick-learns/r-kernel-lab) | Checks cycle count bounds against a brute-force solver, schedules the program, and verifies it in a separate process. |
| [cyclorama-sdk](https://github.com/rick-learns/cyclorama-sdk) | Spec-first 16-bit fantasy console toolchain built and validated against 15 conformance ROMs |

### Performance engineering

AI agents wrote the kernel for my run at Anthropic's original performance take-home. I built the grader, set the rules, and audited the result. At 864 cycles, it ranked #10 on the community leaderboard on Dec 5, 2026, within 0.5% of #1. [Write-up](https://rick-learns.dev/writing/864-cycles/) · [Leaderboard](https://www.paradigm.xyz/puzzles/anthropic-challenge)

<sub>These are independent projects. My production work at DNSFilter lives in private repositories.</sub>
