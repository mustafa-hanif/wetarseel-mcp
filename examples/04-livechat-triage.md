# Example 4: Morning Live Chat Digest & Triage

## Prompt
> "Give me a summary of our open and unread WhatsApp chats today, list the top unassigned conversations, show me the last 10 messages from the most urgent one, and assign it to Sarah."

## Tools Used
- `wetarseel_get_livechat_summary`
- `wetarseel_list_conversations` (`filter: "unassigned"`)
- `wetarseel_list_teams_and_agents`
- `wetarseel_get_conversation_messages`
- `wetarseel_update_conversation`
