<div align="center">

**🌐 English** · [Português](README.pt.md) · [Español](README.es.md)

<img src="assets/banner.svg" alt="Documentação para Estruturação de Projetos em Vibe Coding — Matheus Mello" width="100%">

*Eight documents to write before asking an AI for a single line of code, so your agent builds what you decided instead of inventing what it guessed: product, design, architecture, data, security, code style, tests and how the AI works with you.*

<a href="https://www.linkedin.com/in/matheusmello00/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:m.mello00@outlook.com"><img src="https://img.shields.io/badge/Email-Say%20hello-6D1A36?style=for-the-badge&logo=microsoftoutlook&logoColor=white" alt="Email"></a>
<a href="https://wa.me/351920102358"><img src="https://img.shields.io/badge/WhatsApp-Chat-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>

<img src="https://img.shields.io/github/stars/matheusmello00/docs-for-webapps?label=Stars&style=flat-square&color=6B7B3A" alt="Stars">

</div>

---

## 🧭 Start before the first line of code

When an AI "invents" things while coding, it is usually because nobody told it what to build. A longer prompt does not fix that: the prompt disappears in the next session. What fixes it is writing down, in files the agent reads before touching anything, everything it should not have to guess.

| # | Document | It defines | Fill it when |
|---|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Product: what you build, for whom, and what stays out | First, always |
| 2 | [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) | Design: colors, fonts, spacing and components | Right after the PRD |
| 3 | [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Architecture: what it is made of and where each thing lives | With the PRD in hand |
| 4 | [`docs/DATABASE.md`](docs/DATABASE.md) | Data: what is stored and how it relates | Before any screen that saves data |
| 5 | [`docs/SECURITY.md`](docs/SECURITY.md) | Security: who gets in and what each role may touch | From day one |
| 6 | [`docs/CODE_STYLE.md`](docs/CODE_STYLE.md) | Code style: everything looks written by the same person | With the stack chosen |
| 7 | [`docs/TESTING.md`](docs/TESTING.md) | Tests: what must never fail | Derived from the PRD journeys |
| 8 | [`AGENTS.md`](AGENTS.md) | How the AI agent works with you | Last: it summarizes the package |

> **When the project grows**, add the six extras in `docs/`: `UX_FLOWS.md` (user journeys), `API.md` (routes), `DECISIONS.md` (what was already decided), `ROADMAP.md` (what comes first), `DEPLOYMENT.md` (how to ship and roll back) and `CHANGELOG.md` (what changed per version).

Each template is generic, written in Brazilian Portuguese, with `[PREENCHER]` fields, clear rules for the agent and a **fill-in prompt** at the end of the file, ready to paste into an AI to generate that document from a short description of your project. File names stay in English so every tool recognizes them; write the content in your own language.

## 🧱 How the package is built

```
your-project/
├── AGENTS.md        # Read first by Codex, Cursor and most agents
├── CLAUDE.md        # Claude Code entry point: points to AGENTS.md
├── docs/
│   ├── PRD.md
│   ├── DESIGN_SYSTEM.md
│   ├── ARCHITECTURE.md
│   ├── DATABASE.md
│   ├── SECURITY.md
│   ├── CODE_STYLE.md
│   ├── TESTING.md
│   ├── UX_FLOWS.md      # extra: user journeys
│   ├── API.md           # extra: API contract
│   ├── DECISIONS.md     # extra: decision log
│   ├── ROADMAP.md       # extra: what comes first
│   ├── DEPLOYMENT.md    # extra: shipping and rollback
│   └── CHANGELOG.md     # extra: changes per version
└── src/
```

Every document opens with its guardrail ("what is not here does not get built without asking"), defines its fields, and closes with the rules the agent must follow plus its fill-in prompt. `AGENTS.md` adds the working method: a kickoff prompt that fills every document question by question, a 4-step loop for every task (read → plan → build in slices → verify and record) and a review prompt to run before calling anything done.

## 🔌 Works with

Claude Code, Cursor, Codex and any agent that reads `AGENTS.md` or `CLAUDE.md` from the project root. With browser-based builders such as Lovable, the documents work as the specification you paste into prompts; the full agent workflow applies in code tools. No API key or external service is needed: the package is plain Markdown.

## 📦 Use it

### Copy into a new project

```bash
git clone https://github.com/matheusmello00/docs-for-webapps.git
cp -R docs-for-webapps/AGENTS.md docs-for-webapps/CLAUDE.md docs-for-webapps/docs your-project/
```

### Fill the documents with your AI

Paste the kickoff prompt from `AGENTS.md` into your agent, describe your idea in two or three sentences, and answer one question at a time. Review each document before moving to the next. Ask for code only when all eight are reviewed.

### Then work in the 4-step loop

1. **Read first** — the agent reads `AGENTS.md` and the relevant docs, and flags conflicts.
2. **Plan** — files touched, data/API changes, tests added, what could break. You approve.
3. **Build in slices** — one step at a time, shown to you before the next.
4. **Verify and record** — tests, linter, types and build green; docs updated in the same change.

## 🚀 I built my web apps with this model

I used this documentation model to structure my own web apps — product tools such as **Smart Prioritizer**, **Product Builder Canvas**, **Planner Docs** and **Agent.MD**, published in my portfolio at [matheusmello.lovable.app](https://matheusmello.lovable.app). Writing the eight documents first is what kept each app coherent from the first screen to the last: the agent stopped guessing the product, the data model and the visual identity, because all of it was already decided in files it reads before coding.

## 🙏 Credits

The 8-document framework was popularized by [Diego García (@diegoeldemarketing)](https://www.instagram.com/diegoeldemarketing/) in his vibe-coding content. This repository is my own expanded, Brazilian Portuguese edition of that framework: rewritten templates, fill-in prompts inside every file, and extra guardrails (derived fields, user-isolation tests, RGPD/GDPR, design tokens and dark mode, git conventions and a decision log).

## 📄 License

MIT — copy it, adapt it, use it in your projects. See [LICENSE](LICENSE).

## 👤 Author

Built by [Matheus Mello](https://github.com/matheusmello00)
