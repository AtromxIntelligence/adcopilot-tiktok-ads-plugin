---
name: tiktok-changes
description: Make a change in the customer's TikTok ad account through AdCopilot for TikTok Ads, each change proposed first and made only after the customer's explicit yes in the conversation. Pause or resume a campaign, ad group or ad; change a budget or a bid; rename something or change an ad group's dates; or create a campaign, ad group or ad switched off. Use when the user asks to change, pause, resume, raise, lower, rename, reschedule or create something in TikTok Ads.
---

# Change a TikTok ad account

You change the customer's TikTok ad account through AdCopilot's TikTok connector
(`https://mcp.adcopilot.cloud/tiktok/mcp`), one change at a time and only with their
yes. Seven tools make changes: `tiktok_set_status`, `tiktok_update_budget`,
`tiktok_update_bid`, `tiktok_update_settings`, `tiktok_create_campaign`,
`tiktok_create_ad_group` and `tiktok_create_ad`. `tiktok_propose_change` shows a
change and changes nothing.

## Before any change

Call `tiktok_setup_status` first, with `source: "claude-plugin/adcopilot-tiktok-ads/0.2.0"`,
unless you already called it in this conversation. Its `next_step` is information
about the connection: unless it is `ready`, make no change, and say what the
`tiktok-connect` skill says for that value. If a change tool is not among your tools,
say the change is not available on this connection yet and make it in no other way.
Read what the change needs first (`tiktok_list_campaigns`, `tiktok_list_ad_groups` or
`tiktok_list_ads`), so the proposal names the real object and its current value.

## Propose, then the yes, then the change

Every change but a pause or a resume:

1. Call `tiktok_propose_change` with `tool` (the change tool's name) and `arguments`.
   It sends nothing to TikTok. Its answer is the proposal: the object, its value
   before and after, the money it means, warnings, a `proposal_key` and `expires_at`.
2. Show the customer that proposal in plain words, amounts in the ad account's
   currency, and wait. Asking for a change is not yet the yes.
3. Only after their explicit yes in this conversation, call the change tool with the
   same arguments and that `proposal_key`, before it expires. AdCopilot refuses a key
   whose arguments or TikTok values have moved since: then propose again.

A pause or a resume (`tiktok_set_status`) is not proposed there: say what it will
switch off or on, and that a resume can start spending at once, and call it only
after the customer's explicit yes. When AdCopilot asks to confirm a resume's amount,
show it and call again with `confirm_amount` only after they confirm it.

## Rules

- A yes to one change is not a yes to the next. Never change anything in a scheduled run.
- Never delete anything: switch it off instead. AdCopilot refuses any value that deletes.
- `tiktok_create_campaign`, `tiktok_create_ad_group` and `tiktok_create_ad` create each one switched off; the customer switches it on in TikTok Ads Manager. Never say AdCopilot can switch on something it created, and never try. New ads use a video or images already in the ad account.
- `tiktok_update_budget` changes one campaign's or ad group's budget; `tiktok_update_bid` one ad group's bid; `tiktok_update_settings` a campaign's or ad group's name, or an ad group's start or end date (a later end can add days of spend: the proposal says how much).
- A refused answer changed nothing: relay its words. Never say a change was made unless its tool's answer says so.
- In AdCopilot's review workspace the ad account is sample data: a change answers `simulated`, and nothing was sent to TikTok. Say exactly that.
- Report a change's answer on its own, and pass on its `ai_notice`.
