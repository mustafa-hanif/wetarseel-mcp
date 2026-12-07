# Example 3: Create Template, Organize List & Run Campaign

## Prompt
> "Create a list called `Ramadan VIPs`, add `+923001234567` (Ali) and `+923219876543` (Sara) with tag `vip`, check our approved templates, and do a dry run of a campaign using our approved promo template."

## Tools Used
- `wetarseel_create_list`
- `wetarseel_upsert_contact`
- `wetarseel_list_templates`
- `wetarseel_run_campaign` (`dry_run: true` first, then `dry_run: false` after confirmation)
- `wetarseel_get_campaign_report`
