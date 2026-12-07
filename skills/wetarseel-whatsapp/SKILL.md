---
name: wetarseel-whatsapp
description: >-
  Connect WhatsApp Business, build & simulate traditional and AI flows, manage
  FAQs (ragSearch), submit templates, run campaigns, organize lists/contacts,
  manage agents, and triage live chat using WeTarseel MCP tools.
---

# WeTarseel WhatsApp MCP Skill

## 1. Onboarding a Business
1. Call `wetarseel_list_businesses` to find an existing `account_id` (or `wetarseel_create_business` to create one).
2. If WhatsApp is not connected, call `wetarseel_start_whatsapp_connect` and have the user open the returned `connect_url` to complete Meta Embedded Signup.
3. Poll `wetarseel_get_whatsapp_status` until `status === "connected"`.

## 2. Building Flows (WhatsApp Rules)
- **One live catch-all (`*`)** per account/channel. Put menus and "Ask AI" as branches in the same flow.
- **WhatsApp interactive limits:**
  - `1–3` options → Reply Buttons, label **≤ 20 chars**
  - `4–10` options → List Menu, row title **≤ 24 chars**
- **One `Save Data` per customer reply:** FlowBot clears `userMessage` after the first `Save Data` in a turn.
- **Handoff:** `Assign Tag` only tags; use `Assign agent` (with IDs from `wetarseel_list_teams_and_agents`) to assign a human.
- **Always draft → validate/simulate → confirm → activate:**
  1. Populate FAQs with `wetarseel_upsert_faqs` if the AI needs factual business knowledge (`ragSearch` turns on automatically).
  2. Validate `graph_spec` with `wetarseel_validate_flow`.
  3. Save draft with `wetarseel_create_flow` or `wetarseel_create_ai_flow` (`is_active: false`).
  4. Test multi-turn behavior with `wetarseel_simulate_flow`.
  5. Share `editor_url` and ask the user before calling `wetarseel_set_flow_active`.

## 3. Templates & Broadcast Campaigns
- Template names must match `^[a-z0-9_]+$` (lowercase alphanumeric + underscores).
- Always run `wetarseel_run_campaign` with `dry_run: true` first to report the exact `eligible_leads` count and `template_name`, and confirm with the user before setting `dry_run: false`.

## 4. Live Chat & Triage
- Use `wetarseel_get_livechat_summary` for a fast overview of open/unread/unassigned chats and `urgent_chats`.
- Use `wetarseel_get_conversation_messages` before updating or assigning a conversation with `wetarseel_update_conversation`.
