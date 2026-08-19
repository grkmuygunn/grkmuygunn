## Seçkin Görkem Uygun

### QA Automation & AI Engineer — I build AI systems that test software.

Most recently the **sole QA** of a US edtech marketplace, where I built an autonomous QA agent pipeline on Claude Code:

`ticket → test plan → agent drives the real web & mobile apps → findings with repro steps → Slack report`

> The headline result was not speed. It was **coverage**. The agent swept regression and blast-radius areas on *every* ticket — an estimated 30–40% of affected flows that would otherwise have gone untested because they looked unrelated to the change.
>
> Throughput roughly doubled as a side effect.

---

## What I build

**🔁 Staged agent pipelines.**
Split *plan → drive → judge → report* into separate agents with their own rules. One prompt doing all four is where quality goes to die. The judge stage is where it actually comes from.

**📊 Evals for agent output.**
Grading LLM work against written, versioned criteria, so "is this good?" has an answer you can point at instead of a vibe. Built one to triage an AI chief-of-staff's daily and weekly reports, firing only when specific criteria tripped.

**🧠 Knowledge bases as agent memory.**
A structured, self-updating product knowledge base (23 documented areas, wired to Linear, Notion and Obsidian over MCP) is what keeps agent runs consistent as the product shifts underneath them. Most people skip this part. It is the part that makes the difference.

**🎯 Real automation underneath.**
Playwright and Page Object Model on web; Maestro plus reasoning-driven adb live-driving on mobile. The agent is worthless if the driving layer is flaky.

**✋ Human judgment in the loop.**
I re-verified every agent-reported repro step by hand before filing. The agent removes the typing and the sweeping, not the thinking.

---

## Stack

| | |
|---|---|
| **AI** | Claude Code, Codex, MCP, prompt engineering, agent evals, structured output validation |
| **Testing** | Playwright, Maestro, adb, Jest, Cucumber, Selenium, BrowserStack |
| **Languages** | Python, JavaScript / TypeScript, Ruby, Bash |
| **Platform** | Git, GitHub Actions, Jenkins, Docker, Linux, systemd |
| **Tracking** | Jira, Linear, Grafana |

---

## On the quiet contribution graph

Almost everything above sits behind an NDA or on private servers, so it does not show up here. That is a real limitation of this page, not a sign of an idle one — happy to walk through the architecture, the failure modes and the tradeoffs in a conversation.

I also build for myself: a portfolio and FIRE projection app (FastAPI + SQLite, Expo / React Native, shipped as a signed Android build) with an LLM-driven opportunity scorer that pre-scores ~560 tickers deterministically, then sends the top candidates through a schema-validated LLM analysis. Private, because it holds my own financial data.

---

## Background

**QA Automation Engineer** at Toptal (Core Team), joined via the TopAcademy accelerator. Earlier: business analysis on payment systems at **Odeabank**, GRC consulting on RSA Archer for a major Turkish bank, and a DevOps traineeship at **Akinon**.

**BSc Computer Engineering**, Istanbul Bilgi University · Based in Antalya, Türkiye (UTC+3)

---

### Open to remote QA / AI-for-QA engineering roles

[LinkedIn](https://linkedin.com/in/grkmuygun) · seckingorkemuygun@gmail.com
