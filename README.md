# LowCodePowerfulAiAgentBuilder
#Flow Forge
<div align="center">

# ⚡ FlowForge — AI-Native Workflow Automation

**The low-code automation platform built for the AI era.**  
Connect apps, orchestrate AI agents, and automate your entire business — visually.

[![Status](https://img.shields.io/badge/status-in%20development-orange?style=flat-square)](https://github.com/your-username/flowforge)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

---

</div>

> 🚧 **FlowForge is currently under active development.** Core features are being built — contributions, feedback, and stars are greatly appreciated as we shape what this becomes.

---

## What is FlowForge?

FlowForge is a **visual workflow automation platform** — think n8n or Zapier, but designed from the ground up with AI agents as first-class citizens. You drag, drop, and connect nodes on an infinite canvas to build powerful automations that span apps, data transformations, and AI models.

No backend engineers required. No boilerplate. Just build.

The long-term vision goes further: instead of manually assembling workflows, you'll simply **describe what you need in plain language** — and an embedded AI agent will analyze your business context, design the workflow, wire up the integrations, and deploy it for you. Automation that builds itself.

---

## ✨ Features (Current & Planned)

### ✅ Available Now (UI / Canvas Engine)
- **Infinite canvas** with pan, zoom, and dot-grid layout
- **Visual node editor** — drag, drop, connect, and delete nodes
- **Smart trigger system** — workflows always start from a trigger node; action nodes follow
- **Node picker** with categorized search across Triggers, AI, Apps, and Data transforms
- **Auto-connect** — nodes auto-wire as you build your flow downward
- **Manual port connections** — drag from any output port to any input port for custom wiring
- **Bezier curve connectors** — clean SVG paths between nodes
- **Workflow execution button** — one-click to run your workflow
- **Active/inactive toggle** — enable or disable workflows without deleting them
- **Tab-based workspace** — rename, close, and manage multiple workflow files
- **Diagram view, history, and share** — UI scaffolding in place

### 🔧 Supported Node Types (UI)

**Triggers**
- Manual — run on demand
- Webhook — receive HTTP requests
- Schedule — cron-based triggers
- Email — trigger on incoming mail
- Form — trigger on form submissions

**AI Nodes**
- AI Agent — autonomous execution with tools
- Anthropic (Claude)
- Google Gemini
- Other AI Nodes (expandable)

**App Integrations**
- Airtable, Bubble, Calendly *(more coming)*

---

### 🔮 Roadmap

The following is where FlowForge is heading:

#### Phase 1 — Core Engine
- [ ] Node configuration panels (per-node settings UI)
- [ ] Real workflow execution engine (run nodes in sequence)
- [ ] Data passing between nodes (payload / output mapping)
- [ ] Error handling and retry logic
- [ ] Workflow save/load (JSON export & import)
- [ ] Version history

#### Phase 2 — Integrations
- [ ] OAuth connection manager (connect your accounts)
- [ ] Full Airtable, Slack, Gmail, Notion, Google Sheets support
- [ ] REST API node (call any endpoint)
- [ ] Webhook receiver with live event inspector
- [ ] Database nodes (Postgres, MySQL, Supabase)

#### Phase 3 — AI-Native Power
- [ ] AI Agent node with tool-calling (web search, code execution, file access)
- [ ] Multi-agent workflows (agents that spawn sub-agents)
- [ ] Memory & context persistence across workflow runs
- [ ] RAG-powered nodes (query your own documents mid-workflow)

#### Phase 4 — 🌟 Prompt-to-Workflow (The Big One)
> *Describe your business process in plain English. The AI designs your workflow for you.*

- [ ] **Natural language workflow generation** — type what you want to automate, and the AI agent builds the entire flow: selects triggers, picks nodes, connects integrations, and configures everything
- [ ] **Business context analysis** — the AI asks targeted questions to deeply understand your use case before generating
- [ ] **One-click deploy** — from prompt to running automation in under 60 seconds
- [ ] **Iterative refinement** — chat with the AI to adjust, expand, or simplify generated workflows

---

## 🏗️ Architecture Overview

```
flowforge/
├── canvas/           # Infinite canvas engine (pan, zoom, node rendering)
├── nodes/            # Node type definitions, configs, and icons
│   ├── triggers/
│   ├── ai/
│   └── apps/
├── connections/      # SVG connector rendering and port logic
├── picker/           # Node search and selection UI
├── execution/        # Workflow runtime engine (WIP)
├── integrations/     # Third-party app connectors (WIP)
└── ai-agent/         # Prompt-to-workflow AI layer (planned)
```

---

## 🚀 Getting Started

> **Note:** FlowForge is in early development. The current version is a fully functional UI prototype — the execution engine is being built next.

### Try the UI now

Clone the repo and open `index.html` directly in your browser — no build step required:

```bash
git clone https://github.com/your-username/flowforge.git
cd flowforge
open index.html
```

### What you can do today
1. Open the canvas and click **"Add trigger"** to start a workflow
2. Choose a trigger type (Webhook, Schedule, Email, etc.)
3. Click **"Add action"** to chain AI nodes and app integrations
4. Drag nodes to reposition — connections follow automatically
5. Click the **Execute workflow** button (logs to console for now)

---

## 🧠 Philosophy

Most automation tools treat AI as an add-on — a node you drag in alongside your other steps. FlowForge treats AI as the **foundation**.

Every design decision is made with the following in mind:

- **Power without complexity** — deeper than Zapier, simpler than writing code
- **AI as infrastructure, not decoration** — agents aren't a feature; they're how the platform thinks
- **Built for businesses, not just developers** — if you can describe a process, you can automate it
- **Extensible by design** — open node system so anyone can build and publish integrations

---

## 🤝 Contributing

FlowForge is in early development and contributions are very welcome — whether that's a bug report, a feature idea, a new integration, or a pull request.

```bash
# Fork the repo, then:
git checkout -b feature/your-feature-name
git commit -m "feat: add your feature"
git push origin feature/your-feature-name
# Open a Pull Request
```

Please open an issue first for significant changes so we can discuss the direction.

---

## 📄 License

MIT — free to use, fork, and build on.

---

<div align="center">

**Built with ♥ — automation should be as smart as the people who use it.**

⭐ Star this repo if FlowForge excites you — it helps more than you think.

</div>
