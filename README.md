# Hi, I'm Rick

**AI-Native Software Engineer · Agents · Evals · Performance Engineering**

I build AI-native systems that show their work — pairing LLMs and coding agents with deterministic checks, verifiable outputs, and real release gates. My background is four years in senior quality engineering signing off macOS, Windows, iOS, and Android releases and building diagnostic tooling across 81K+ endpoints, which shapes how I design agent harnesses today: passing a demo isn't the same as being safe to ship.

**Recent:** Top 10 on the community leaderboard for Anthropic's original performance take-home: 864 cycles, within 0.5% of #1, in 6 submissions. ([leaderboard](https://www.paradigm.xyz/puzzles/anthropic-challenge) · [toolkit](https://github.com/rick-learns/r-kernel-lab))

### What I work on

- **Agentic systems & harnesses:** tool boundaries, human-in-the-loop approvals, structured handoffs, and code-enforced guardrails
- **Evals & verification:** behavior evals graded from tool-call logs, held-out checks, and CI scorecards instead of vibes
- **Performance engineering:** proving lower bounds before optimizing, then checking results in a verifier that runs separately from the code it scores

### Selected public projects

| Project | What you'll find |
| --- | --- |
| [r-kernel-lab](https://github.com/rick-learns/r-kernel-lab) | Toolkit behind my top-10 finish (864 cycles) on Anthropic's performance take-home: proves lower bounds on cycle count (each checked against a brute-force optimal solver), schedules the program, then verifies it in a separate process |
| [triagewright](https://github.com/rick-learns/triagewright) | Local-first AI support agent with MCP tools, RAG, code-enforced refund guardrails, and trace-based evals (`50/54` passing, `0` unsafe actions) |
| [cyclorama-sdk](https://github.com/rick-learns/cyclorama-sdk) | Spec-first 16-bit fantasy console toolchain built and validated against 15 conformance ROMs |

### How I approach AI engineering

> Models can interpret intent and do the legwork. Code enforces the rules, checks the receipts, and gates the release.

See the Lookout demo, more projects, and contact info at **[rick-learns.dev](https://rick-learns.dev)** or connect on **[LinkedIn](https://www.linkedin.com/in/rickykcohen/)**.

<sub>Most of my earlier production work lives in private employer repositories, and active prototypes stay private until ready to publish; public repos here are independent projects using synthetic data.</sub>
