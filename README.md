## Seçkin Görkem Uygun

**QA Automation & AI Engineer. I build AI systems that test software.**

Most recently I was the sole QA of a US edtech marketplace, where I built an autonomous QA agent pipeline on Claude Code. A ticket goes in; a focused test plan comes out; the agent drives the real web and mobile apps, judges each check against a product knowledge base, and drafts findings with step-by-step reproduction and a Slack-ready report.

The headline result was not speed. It was **coverage**: the agent swept regression and blast-radius areas on every single ticket, an estimated 30–40% of affected flows that would otherwise have gone untested because they looked unrelated to the change. Throughput roughly doubled as a side effect.

---

### What I build

**Staged agent pipelines.** Separating *plan → drive → judge → report* into distinct agents, each with its own rules, beats one prompt trying to do everything. The judge stage is where the quality actually comes from.

**Evals for agent output.** Grading an LLM's work against written, versioned criteria, so "is this output good?" has an answer you can point at instead of a vibe. Built one to triage an AI chief-of-staff's daily and weekly reports, challenging them only when specific criteria fired.

**Knowledge bases as agent memory.** A structured, self-updating product knowledge base (23 documented areas, wired to Linear, Notion and Obsidian over MCP) is what keeps agent runs consistent as a product changes underneath them. This is the part most people skip, and it is the part that makes the difference.

**Real test automation underneath it all.** Playwright and Page Object Model on web, Maestro plus reasoning-driven adb live-driving on mobile. The agent is worthless if the driving layer is flaky.

**Human judgment kept in the loop.** I re-verified every agent-reported reproduction step by hand before filing. The agent removes the typing and the sweeping, not the thinking.

---

### About the quiet contribution graph

Almost everything above lives behind an NDA or on private and enterprise servers, so it does not show up here. That is a real limitation of this page, not a sign of an idle one. I am glad to walk through the architecture, the failure modes, and the tradeoffs in a conversation.

I also build for myself: a personal portfolio and FIRE projection app (FastAPI + SQLite, Expo/React Native, shipped as a signed Android build) with an LLM-driven opportunity scorer that pre-scores ~560 tickers deterministically, then sends the top candidates through a schema-validated LLM analysis. It stays private because it holds my own financial data.

---

### Stack

**AI:** Claude Code, Codex, MCP, prompt engineering, agent evals, structured output validation
**Testing:** Playwright, Maestro, adb, Jest, Cucumber, Selenium, BrowserStack
**Languages:** Python, JavaScript/TypeScript, Ruby, Bash
**Platform:** Git, GitHub Actions, Jenkins, Docker, Linux, systemd
**Tracking:** Jira, Linear, Grafana

---

### Background

QA Automation Engineer at **Toptal (Core Team)**, joined through the TopAcademy accelerator. Before that, business analysis on payment systems at **Odeabank**, GRC consulting on RSA Archer for a major Turkish bank, and a DevOps traineeship at **Akinon**. BSc in Computer Engineering, Istanbul Bilgi University.

Based in Antalya, Türkiye (UTC+3). Working remotely, in written English.

---

### Reach me

**Open to remote QA / AI-for-QA engineering roles.**

[LinkedIn](https://linkedin.com/in/grkmuygun) · seckingorkemuygun@gmail.com
