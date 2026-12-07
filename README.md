# WeTarseel MCP — WhatsApp Business & AI Automation for AI Agents

Connect **WhatsApp Business**, design and simulate **AI & button flows**, populate **FAQ knowledge bases (`ragSearch`)**, submit **WhatsApp templates**, launch **broadcast campaigns**, organize **lists & contacts**, manage **human agents**, and summarize **live chat** — directly from Claude, Cursor, ChatGPT, Gemini, or VS Code.

- **Endpoint:** `https://bun.dubai.wetarseel.ai/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 with PKCE (sign in to WeTarseel in your browser, no static API keys)
- **Tools:** 40 tenant-scoped tools with MCP tool annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`)

---

## Quick Connect

### Claude Code
```bash
claude mcp add --transport http wetarseel https://bun.dubai.wetarseel.ai/mcp
```
Then run `/mcp`, select `wetarseel`, and complete OAuth sign-in in your browser.

### Cursor / Antigravity / Gemini
Add to `~/.cursor/mcp.json` (or your client's MCP config):
```json
{
  "mcpServers": {
    "wetarseel": {
      "url": "https://bun.dubai.wetarseel.ai/mcp"
    }
  }
}
```

### VS Code (Copilot)
Add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "wetarseel": {
      "type": "http",
      "url": "https://bun.dubai.wetarseel.ai/mcp"
    }
  }
}
```

### ChatGPT / Codex
Add a remote **Streamable HTTP** connector with URL `https://bun.dubai.wetarseel.ai/mcp` and **OAuth** enabled.

### Fallback for stdio-only clients (`mcp-remote`)
```json
{
  "mcpServers": {
    "wetarseel": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://bun.dubai.wetarseel.ai/mcp"]
    }
  }
}
```

---

## Install the Agent Skill

Give your coding/AI agent WeTarseel's WhatsApp platform rules (20-char buttons, 24-char lists, single catch-all `*`, draft-first & simulation workflow):
```bash
npx skills add mustafa-hanif/wetarseel-mcp
```
Or copy [`skills/wetarseel-whatsapp/SKILL.md`](./skills/wetarseel-whatsapp/SKILL.md).

---

## Tool Catalog (40 Tools)

### 1. Business & WhatsApp Onboarding
| Tool | Description |
|---|---|
| `wetarseel_list_businesses` | List accessible businesses and WhatsApp connection status |
| `wetarseel_create_business` | Create a new WeTarseel business tenant |
| `wetarseel_start_whatsapp_connect` | Mint a short-lived Meta Embedded Signup URL |
| `wetarseel_get_whatsapp_status` | Poll WhatsApp linking status (`pending` / `connected` / `needs_phone_pick`) |
| `wetarseel_cancel_whatsapp_connect` | Cancel an in-progress connect session |

### 2. Traditional & AI Flows
| Tool | Description |
|---|---|
| `wetarseel_list_flows` | List flows for an account (active, catch-all `*`, AI, editor URL) |
| `wetarseel_get_flow` | Inspect flow summary, lint findings, and optional raw graph |
| `wetarseel_list_teams_and_agents` | List valid teams and active human agents for `Assign agent` |
| `wetarseel_validate_flow` | Dry-run compile `graph_spec` or lint `raw_flow` without saving |
| `wetarseel_create_flow` | Create a linear or branching WhatsApp flow (saved as inactive draft) |
| `wetarseel_create_ai_flow` | Create an `On Message` → `AI Conversation` flow (saved as draft) |
| `wetarseel_update_flow` | Update name, description, or graph (appends `flow_history`) |
| `wetarseel_set_flow_active` | Activate or pause a flow (guards against duplicate `*` catch-alls) |
| `wetarseel_simulate_flow` | Multi-turn dry-run simulator with `ragSearch` FAQ preview |

### 3. Knowledge Base / FAQs (`ragSearch`)
| Tool | Description |
|---|---|
| `wetarseel_list_faqs` | List knowledge-base FAQ rows for an account |
| `wetarseel_upsert_faqs` | Insert, update, or delete FAQ rows for `ragSearch` |

### 4. WhatsApp Templates & Campaigns
| Tool | Description |
|---|---|
| `wetarseel_list_templates` | List WhatsApp templates and approval statuses |
| `wetarseel_create_template` | Submit a new template to Meta / Karix BSP |
| `wetarseel_delete_template` | Delete a template from Meta / Karix BSP and WeTarseel |
| `wetarseel_list_campaigns` | List broadcast campaigns and delivery counts |
| `wetarseel_get_campaign` | Get detailed metrics for a campaign |
| `wetarseel_run_campaign` | Preview (`dry_run: true`) or launch/schedule a broadcast |
| `wetarseel_get_campaign_report` | Single-campaign error/delivery/reply report or N-day summary |

### 5. Lists & Contacts
| Tool | Description |
|---|---|
| `wetarseel_list_lists` | List contact lists with contact counts |
| `wetarseel_create_list` | Create a new contact list |
| `wetarseel_update_list` | Rename a contact list |
| `wetarseel_delete_list` | Delete a contact list and unlink from leads |
| `wetarseel_list_contacts` | Search/filter contacts by name, phone, email, list, or tag |
| `wetarseel_upsert_contact` | Create or update a contact by phone number |
| `wetarseel_manage_list_contacts` | Add or remove contacts from a list |
| `wetarseel_tag_contacts` | Add or remove tags on contacts |

### 6. Live Chat & Triage
| Tool | Description |
|---|---|
| `wetarseel_get_livechat_summary` | Open/unread/unassigned counts, channel & agent breakdown, urgent chats |
| `wetarseel_list_conversations` | List or search conversations by filter, agent, or keyword |
| `wetarseel_get_conversation_messages` | Read recent inbound/outbound transcript by `convo_id` or phone |
| `wetarseel_update_conversation` | Assign agent, mark read, archive/unarchive, or update notes |

### 7. Agents, Teams & Settings
| Tool | Description |
|---|---|
| `wetarseel_create_agent` | Create a human agent user and link to the account |
| `wetarseel_remove_agent` | Disable (revokes JWTs) or unlink an agent |
| `wetarseel_manage_team` | Create/delete teams or assign agents to a team |
| `wetarseel_get_settings` | Read business profile and sanitized account settings |
| `wetarseel_update_settings` | Update business profile, AI model/provider defaults, and safe meta keys |

---

## Examples

See [`examples/`](./examples/README.md) for copy-paste prompts:
- [01 — AI Sales Agent + FAQ Knowledge Base](./examples/01-ai-sales-agent.md)
- [02 — Interactive Button/List Menu + AI Handoff](./examples/02-menu-and-ai-flow.md)
- [03 — Create Template, Organize List & Run Campaign](./examples/03-broadcast-campaign.md)
- [04 — Morning Live Chat Digest & Triage](./examples/04-livechat-triage.md)

## Security
- **OAuth 2.1 + PKCE:** Tokens are scoped per authenticated WeTarseel user; every tool enforces tenant access checks.
- **Draft-first & Dry-run:** Flows are created inactive (`isActive: false`), `wetarseel_simulate_flow` tests multi-turn conversations before publishing, and `wetarseel_run_campaign` supports `dry_run: true`.
- **Sanitized settings:** Secrets, tokens, and billing/BSP credentials are never returned or writable via MCP.

## License
[MIT](./LICENSE)
