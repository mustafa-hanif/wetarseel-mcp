# Example 1: AI Sales Agent + FAQ Knowledge Base (`ragSearch`)

## Prompt
> "Set up a WhatsApp AI sales assistant for my business on WeTarseel:
> 1. Add these FAQs for `ragSearch`:
>    - Pricing: Basic plan is \$49/mo, Pro plan is \$99/mo.
>    - Hours: Mon–Sat, 9 AM to 7 PM PKT.
>    - Support: Email support@example.com or ask for a human agent.
> 2. Create a draft catch-all AI flow that answers questions from the FAQs and collects the customer's `city` and `name`.
> 3. Simulate a 3-turn conversation ('hi', 'what is the price?', 'I am in Karachi') and show me the result before activating."

## Tools Used
- `wetarseel_list_businesses`
- `wetarseel_upsert_faqs`
- `wetarseel_create_ai_flow`
- `wetarseel_simulate_flow`
- `wetarseel_set_flow_active` (after your confirmation)
