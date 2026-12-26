# Hi, I'm Rick

**Senior Quality Engineer | SDET | AI Agent Reliability & Test Infrastructure**

I build automated tests for APIs, web apps, and endpoint software. At DNSFilter, I owned macOS release readiness and built an AI testing agent that cut macOS regression testing time by roughly 40%.

I'm open to remote US roles in quality engineering, test automation, and AI agent reliability. [LinkedIn](https://www.linkedin.com/in/rickykcohen/) · [Portfolio](https://rick-learns.dev)

### What I've built

- **Test automation** · 150+ Pytest API and integration tests and 30+ Playwright end-to-end tests. The Playwright suite stayed below a 4% flake rate in CI.
- **Endpoint diagnostics** · A Go tool that customer IT teams deployed across 81K+ macOS endpoints.
- **Agent evaluations** · A 54-case suite for triagewright that checks the agent's tool calls. The agent requires human approval for refunds.

### Selected projects

**[T3 RayNeo Lens](https://github.com/rick-learns/t3-rayneo-lens) · Hands-free coding with smart glasses**

I can ask my coding agent a question and read the answer on my RayNeo iO glasses with my phone still in my pocket. The Android app transcribes my voice locally with Whisper. A Node.js bridge forwards the text to T3 Code. If the connection drops, the app retries with the same request ID so the agent only gets asked once.

[App screenshots and rendered HUD](https://github.com/rick-learns/t3-rayneo-lens#preview) · [Tests for interrupted conversations](https://github.com/rick-learns/t3-rayneo-lens/blob/main/app/src/test/java/com/ricklearns/neon/VoiceAssistantTest.kt)

| Project | What you'll find |
| --- | --- |
| [OrderProof](https://github.com/rick-learns/orderproof) | Runs eight Android checkout scenarios and checks the payment ledger with SQL. It catches a duplicate charge the screen never shows. [Test results](https://github.com/rick-learns/orderproof/blob/main/docs/results.md) |
| [Lookout](https://rick-learns.dev/lookout/) | AI testing agent that checks whether a bug fix meets the acceptance criteria in its ticket. On 19 real bugs from SQLGlot, ESLint, and Prettier it passed `0` of `57` planted wrong fixes. The demo and results are public. The code is private. |
| [triagewright](https://github.com/rick-learns/triagewright) | Local-first AI support agent with MCP tools, RAG, code-enforced refund guardrails, and trace-based evals (`50/54` passing, `0` unsafe actions) |

### Performance engineering

AI agents wrote the kernel for my run at Anthropic's original performance take-home. I built the grader, set the rules, and audited the result. At 864 cycles, it ranked #10 on the community leaderboard on Dec 5, 2026, within 0.5% of #1.

[r-kernel-lab toolkit](https://github.com/rick-learns/r-kernel-lab) · [Write-up](https://rick-learns.dev/writing/864-cycles/) · [Leaderboard](https://www.paradigm.xyz/puzzles/anthropic-challenge)

<sub>These are independent projects. My production work at DNSFilter lives in private repositories.</sub>
