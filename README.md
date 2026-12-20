**ML & Systems Engineer · M.S. CS at Cal Poly**

I build ML classifiers, transactional data systems, and evaluation tools, mostly in Python and TypeScript. Every public repo below keeps its baselines, tradeoffs, and failure modes open to inspect, alongside a couple of detours into Final Fantasy XIV chocobo math and an apothecary ledger watched over by my two miniature dachshunds.

**Interactive apps, case studies, and essays:** [krutledge.com](https://krutledge.com)

### Selected work

- **[krutledge.com](https://github.com/kevinrutledge/krutledge.com)**: Static Next.js portfolio with live browser evaluation tools, case study slide decks, and technical essays on Cloudflare Pages.
- **[job-posting-classifier](https://github.com/kevinrutledge/job-posting-classifier)**: Filters misleading job titles by distilling LLM labels into a small CPU ONNX encoder served via FastAPI on Kubernetes (`0.955` test / `0.950` future F1), plus a monotonicity audit that caught teacher label noise.
- **[drive-fleet-reliability](https://github.com/kevinrutledge/drive-fleet-reliability)**: Prioritizes failing hard drives across 10 quarters of Backblaze telemetry under a 0.1% monthly review budget (`1.65×` recall over counter sums with zero failure labels) and documents why proactive retirements distort Weibull wear models.
- **[agent-patch-features](https://github.com/kevinrutledge/agent-patch-features)**: Tests whether syntax and edit features beat simple line churn at catching coding agent patches that break hidden tests across 877 SWE-bench Verified patches, showing where extra features hurt small sample precision.
- **[tagmeme](https://github.com/kevinrutledge/tagmeme)**: Deterministic spaCy prose analyzer running in ~4.1 ms over a local stdio MCP server with zero LLM calls, built to catch surface punctuation edits that leave stiff prose unchanged.
- **[rey-and-finn-apothecary](https://github.com/kevinrutledge/rey-and-finn-apothecary)**: Fantasy potion shop workbench featuring my two dachshunds, backed by an integer copper SQLite WAL ledger, five concurrency stress tests, a Bronze, Silver, and Gold pipeline, and an online ML seasonal drift benchmark.
- **[ffxiv-chocobo-racing-calculator](https://github.com/kevinrutledge/ffxiv-chocobo-racing-calculator)**: Exact Markov decision process solver in browser TypeScript ([live app](https://kevinrutledge.github.io/ffxiv-chocobo-racing-calculator/)) that collapses a 100 billion state feeding problem under 100,000 states and corrects longstanding community odds from 6.17% to 2.30%.
- **[prfc-outreach](https://github.com/hack4impact-calpoly/prfc-outreach)**: Member referral, event, and email outreach platform built with a Hack4Impact team of 12 students in Next.js, TypeScript, Prisma, and MariaDB for Paso Robles Food Co-op (376+ members).

**Primary stack:** Python · TypeScript · PyTorch · ONNX · FastAPI · Next.js · React · SQLite · PostgreSQL · Kubernetes · Docker · Nix

[krutledge.com](https://krutledge.com) · [LinkedIn](https://www.linkedin.com/in/kevin-s-rutledge)
