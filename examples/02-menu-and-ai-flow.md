# Example 2: Interactive Button/List Menu + AI Handoff

## Prompt
> "Build a WhatsApp welcome flow for my clinic:
> - Welcome message with 3 buttons: `Book Visit`, `Locations`, `Ask AI`
> - `Locations` sends our clinic addresses and loops back to Main menu or Ask AI
> - `Book Visit` shows a 4-city list (`Karachi`, `Lahore`, `Islamabad`, `Multan`), saves `city`, asks for the patient's name, saves `name`, tags `qualified`, and assigns to our front-desk team
> - `Ask AI` routes to an AI Conversation branch
> Validate and simulate the flow first, then save as a draft."

## Tools Used
- `wetarseel_list_teams_and_agents`
- `wetarseel_validate_flow`
- `wetarseel_simulate_flow`
- `wetarseel_create_flow`
