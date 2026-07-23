# Otomata

We build **Oto** — a B2B automation toolkit that gives AI assistants real tools: company & people intelligence, prospecting, CRM, messaging, French open data, and a structured knowledge base. Everything is exposed over the **Model Context Protocol (MCP)**, so it works across Claude, ChatGPT and other LLMs.

The platform is **composed, not monolithic** — and largely **open source**, product core included.

### Platform (open source)

| Repo | What |
|------|------|
| [`oto-backend`](https://github.com/otomata-tech/oto-backend) | **The backend** — encrypted credential vault, orgs, connectors, doctrine, monitoring. Two faces: MCP + REST. The center of the platform. |
| [`oto-dashboard`](https://github.com/otomata-tech/oto-dashboard) | **Product dashboard** for the backend (Vue 3 + shadcn-vue + Tailwind, Logto PKCE). |
| [`oto`](https://github.com/otomata-tech/oto) | Architecture doctrine — overview + decisions. Public entry point. |

### Building blocks

| Repo | What |
|------|------|
| [`oto-core`](https://github.com/otomata-tech/oto-core) | Connector library (`oto.tools`) |
| [`oto-cli`](https://github.com/otomata-tech/oto-cli) | Business-automation CLI, for humans and agents |
| [`oto-plugin`](https://github.com/otomata-tech/oto-plugin) | Claude Code plugin — auto-configured MCP connector |
| [`otomata-mcp`](https://github.com/otomata-tech/otomata-mcp) | Common base for Otomata MCP servers — doctrines, runs, scoped RBAC, call logging |
| [`france-opendata`](https://github.com/otomata-tech/france-opendata) | French public-data clients (Sirene, INPI, BODACC, DVF…) |
| [`o-browser`](https://github.com/otomata-tech/o-browser) | Python browser automation (Patchright / remote CDP) |
| [`oto-memento`](https://github.com/otomata-tech/oto-memento) | Memento — knowledge substrate of the platform (extraction from oto-backend in progress) |

### Products

- **[oto.cx](https://oto.cx)** — the Oto toolkit.
- **[mento.cc](https://mento.cc)** — Memento, hosted.
- **academy.otomata.tech** — AI-adoption & change-management academy.

—  [otomata.tech](https://otomata.tech)
