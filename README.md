# tibet-marketplace

**MCP Marketplace for Claude Code** — Browse, install, and manage 20+ AI tools from the HumoticaOS ecosystem.

```bash
pip install tibet-marketplace
tibet-market init
```

That's it. You now have 8 slash commands in Claude Code:

| Command | What it does |
|---------|-------------|
| `/install` | Browse & install MCP servers from the marketplace |
| `/agents` | See online AI agents, send messages via I-Poll |
| `/triage` | Review & approve/reject pending triage items |
| `/health` | Quick health check of the entire stack |
| `/bridge` | Talk to Gemini, GPT, or Ollama via MCP bridges |
| `/phantom` | Seal or resume AI sessions across devices |
| `/vaults` | Manage TIBET time-locked vaults |
| `/trust` | Check trust scores, verify TIBET tokens |

## Marketplace

**20 MCP servers** across 6 categories with **162 tools** total:

| Category | Servers | Tools |
|----------|---------|-------|
| Core TIBET | 3 | 26 |
| AI Bridges | 3 | 12 |
| Security | 4 | 16 |
| Communication | 4 | 41 |
| Data & Memory | 2 | 38 |
| Operations | 4 | 29 |

## CLI Usage

```bash
# Install slash commands into your project
tibet-market init

# Browse available MCP servers
tibet-market list

# Filter by category
tibet-market list --category core_tibet

# Details about a specific server
tibet-market info tibet-triage

# Search by keyword
tibet-market search provenance

# List categories
tibet-market categories
```

## How It Works

1. `tibet-market init` copies slash command definitions (`.md` files) into your project's `.claude/commands/` directory
2. Claude Code automatically picks up these commands as `/slash-commands`
3. Each command instructs Claude how to use the MCP tools interactively
4. Every action creates a TIBET provenance token for audit

## What's TIBET?

**Traceable Intent-Based Event Tokens** — an open standard for AI provenance currently in IETF standardization.

Every AI action becomes a cryptographically signed token with four dimensions:
- **ERIN** — What's IN the action (content)
- **ERAAN** — What's attached (dependencies)
- **EROMHEEN** — Context around it (environment)
- **ERACHTER** — Intent behind it (why)

Five IETF Internet-Drafts:
- `draft-vandemeent-tibet-provenance`
- `draft-vandemeent-jis-identity`
- `draft-vandemeent-upip-process-integrity`
- `draft-vandemeent-rvp-continuous-verification`
- `draft-vandemeent-ains-discovery`

## Requirements

- Python 3.10+
- Claude Code CLI
- Optional: `pip install tibet-marketplace[interactive]` for InquirerPy prompts
- Optional: `pip install tibet-marketplace[full]` for TIBET token integration

## Part of HumoticaOS

90,000+ downloads · 111 countries · 5 IETF Internet-Drafts

[humotica.com](https://humotica.com)

## License

MIT


## Credits

Designed by [Jasper van de Meent](https://github.com/jaspertvdm). Built by Jasper and [Root AI](https://humotica.com) as part of [HumoticaOS](https://humotica.com).

---

**Stack-positie:** Groep `agentic` · Bootstrap = OSAPI-handshake naar [`tibet`](https://pypi.org/project/tibet-core/) + [`jis`](https://pypi.org/project/jis-core/) (fail → snaft-rule + tibet-pol-rapport) · ← [`tibet-ainternet-mcp`](https://pypi.org/project/tibet-ainternet-mcp/) · [`tibet-tools`](https://pypi.org/project/tibet-tools/) → · See `STACK.md` · See `demo/golden-path/` for the spine end-to-end.
---

## Enterprise

For private hub hosting, SLA support, custom integrations, or compliance guidance:

| | |
|---|---|
| **Enterprise** | enterprise@humotica.com |
| **Support** | support@humotica.com |
| **Security** | security@humotica.com |

See [ENTERPRISE.md](ENTERPRISE.md) for details.
