# Jakub Janžo

**AI Solution Architect & AI Security Engineer** · Slovakia

I design, build and secure AI systems for organisations in regulated sectors, from agents and RAG to the tenant architecture and controls around them. I also build AI market intelligence for a stock fund, autonomous research agents and local AI tooling.

## What I do

- **AI architecture:** agents, RAG, and tenant and workspace design
- **AI security:** hardening, access control, secure data processing and agent evaluation
- **Admin automation:** configuration and audit tooling for enterprise AI platforms
- **AI for investment research:** long-running agents, financial analysis and quantitative modelling
- **Local AI:** private chat, coding and document workflows on local models

**Platforms:** Azure, Microsoft Foundry, Copilot Studio, Microsoft 365, Google Workspace and Gemini, ChatGPT Enterprise, NVIDIA DGX Spark

## AI market intelligence for a stock fund

My main ongoing project, built with a small team: a platform that connects what people follow, search for and buy online with listed companies, to show which stocks deserve attention, when and why.

- **Connected data:** brings together social media, search, e-commerce and other online data, and links it to brands, listed companies, share prices and earnings.
- **Signal research:** tests which unusual changes, alone or in combination, came before strong earnings or share-price moves, and turns them into candidate entry and exit rules.
- **Agentic analysis:** code calculates and ranks the changes. AI agents then work in parallel to interpret the evidence, research the news and pick the companies worth a closer look.
- **Brand detection in social video:** AI agents identify the brands appearing in videos, match them to listed companies and track their share of attention over time.
- **Machine learning and validation:** gradient boosting and large-scale rule searches with a Rust core, checked against synthetic data with planted signals and placebo runs to separate real effects from luck.

I lead the signal research, agentic analysis and brand detection, and contribute to the data collection and dashboard. The output supports human decisions and does not place trades.

## Independent quant research

- **Autonomous research agents:** long-running agents that find academic papers, read them in full, challenge the evidence and turn it into testable trading theses, including new ideas of their own. They save their progress, so work can stop and resume at any point. So far they have covered 280+ papers and produced around 500 theses.
- **Backtesting engines:** a Rust engine for order-book simulation, and a Python engine for daily strategies and portfolios.

## Selected work

Most of my work is private, so these are general descriptions.

- **AI workspace audit toolkit:** a terminal app that reviews enterprise and education AI workspaces across identity, roles, governance, automations and logs. It is read-only towards the audited system and keeps evidence local.
- **Repeatable AI environment setup:** scripts that configure non-production AI workspaces from a written design, so the setup is documented and testable.
- **Agent evaluation framework:** runs adaptive multi-turn conversations against a fixed agent version, has a separate judge model assess them, and writes a diagnostic report. A person approves every proposed change.
- **Local AI workspace:** private chat, coding and document work on a laptop. A tuned setup processed a 250,000-token context on a 24 GB MacBook, with model memory peaking at 14 GB.
- **Software factory:** turns written plans into pull requests using a sandboxed coding agent and automated quality gates.

## Public projects

- [Trading Journal](https://github.com/janzofx/Trading_Journal): cross-platform Java desktop app with MT5 import and performance analytics
- [OpenCode & Claude Code Monitor](https://github.com/janzofx/vscode-extension-opencode-claude-code-monitor): VS Code dashboard for monitoring AI coding sessions

**Built with:** Python, Rust, TypeScript, Java

## Contact

[LinkedIn](https://www.linkedin.com/in/jakub-jan%C5%BEo-431199296/) · [Email](mailto:janzo.fx@gmail.com)
