# Hi, I'm Rick

**AI-Native Software Engineer · Agents · Evals · Performance Engineering**

I build AI-native systems that show their work — pairing LLMs and coding agents with deterministic checks, verifiable outputs, and real release gates. My background is four years in senior quality engineering signing off macOS, Windows, iOS, Android, and ChromeOS releases and building diagnostic tooling across 81K+ endpoints, which shapes how I design agent harnesses today: passing a demo isn't the same as being safe to ship.

**Recent:** #10 on the community leaderboard for Anthropic's original performance take-home (864 cycles, within 0.5% of #1, as of Dec 5, 2026). AI agents wrote the kernel; I built the grader, set the rules, and audited what they produced. ([write-up](https://rick-learns.dev/writing/864-cycles/) · [leaderboard](https://www.paradigm.xyz/puzzles/anthropic-challenge) · [toolkit](https://github.com/rick-learns/r-kernel-lab))

### What I work on

- **Agentic systems & harnesses:** tool boundaries, human-in-the-loop approvals, structured handoffs, and code-enforced guardrails
- **Evals & verification:** behavior evals graded from tool-call logs, held-out checks, and CI scorecards instead of vibes
- **Performance engineering:** proving lower bounds before optimizing, then checking results in a verifier that runs separately from the code it scores

### Selected public projects

| Project | What you'll find |
| --- | --- |
| [Lookout](https://rick-learns.dev/lookout/) | AI testing agent that checks whether a bug fix does what its ticket asked, not just whether tests pass. On 19 real bugs from SQLGlot, ESLint, and Prettier it passed `0` of `57` planted wrong fixes. Code is private; demo, method, and limits are public |
| [r-kernel-lab](https://github.com/rick-learns/r-kernel-lab) | Reusable toolkit from the harness my AI agents worked in for the 864-cycle result on Anthropic's performance take-home: proves lower bounds on cycle count (each checked against a brute-force optimal solver), schedules the program, then verifies it in a separate process |
| [triagewright](https://github.com/rick-learns/triagewright) | Local-first AI support agent with MCP tools, RAG, code-enforced refund guardrails, and trace-based evals (`50/54` passing, `0` unsafe actions) |
| [cyclorama-sdk](https://github.com/rick-learns/cyclorama-sdk) | Spec-first 16-bit fantasy console toolchain built and validated against 15 conformance ROMs |

### How I approach AI engineering

> Models can interpret intent and do the legwork. Code enforces the rules, checks the receipts, and gates the release.

See the Lookout demo, more projects, and contact info at **[rick-learns.dev](https://rick-learns.dev)** or connect on **[LinkedIn](https://www.linkedin.com/in/rickykcohen/)**.

<sub>Most of my earlier production work lives in private employer repositories, and active prototypes stay private until ready to publish; public repos here are independent projects using synthetic data.</sub>
