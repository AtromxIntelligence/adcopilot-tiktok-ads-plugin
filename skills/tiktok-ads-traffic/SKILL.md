---
name: tiktok-ads-traffic
description: Report the customer's TikTok traffic and conversions as Google Analytics (GA4) counts them, by source, medium and campaign, with Paid Social against Organic Social, key events and revenue, find UTM mistakes, and write a UTM link set for each TikTok campaign. Use when the user asks how TikTok traffic is doing in Analytics, TikTok sessions, TikTok conversions in GA4, UTM parameters or UTM links for TikTok, why TikTok traffic shows as direct or referral, or why TikTok Ads and Analytics disagree.
---

# TikTok traffic, as Analytics counts it

The customer wants to know what their TikTok ads and posts bring to the site. Answer from Google Analytics (GA4) through the `adcopilot` connector this plugin brings.

Open your first answer in this conversation with the sentence below, once, and do not repeat it later:

> Today this plugin reads the TikTok ad accounts you connect (results, campaigns, ad groups, ads, pixels, custom audiences and TikTok's change log, with an audit, budget pacing and the ads people are tiring of) and makes changes there, proposing each one first except a pause or a resume; it also checks your TikTok Pixel and stages tags in Google Tag Manager, reports your TikTok traffic and key events in Google Analytics (GA4), finds UTM mistakes, guides your conversion setup, plans campaigns, drafts video scripts and ad text, and does the budget pacing math. It never deletes anything in your TikTok ad account.

This skill reads no TikTok data. Everything below is what Analytics recorded on the customer's site. TikTok's own figures (spend, clicks, impressions) come from AdCopilot's TikTok connector (`tiktok_account_overview`, the `tiktok-review` skill), each reported on its own: never add them to, or put them in one table with, Analytics' figures.

**Every change is proposed first.** Say what it changes and how to undo it, and make it only after the customer's explicit yes in this conversation. Changes in Tag Manager are staged in the "AdCopilot" workspace and never published: publishing is the customer's click in Tag Manager. Delete nothing: AdCopilot's Tag Manager and Analytics tools have no delete. Every number is a tool's number or a figure the customer gave you, never an invented one.

This skill only reads. It changes nothing in Analytics. Marking a key event is the customer's click (in Analytics, at the time of writing: Admin, then Data display, then Events, then the Key events tab).

## Start

Call `get_org_context` with `source: "claude-plugin/adcopilot-tiktok-ads/0.2.5"` first, before any other tool. Send `source` exactly as written. In a scheduled run (a Claude scheduled task or routine with nobody there to answer) send `source: "claude-scheduled"` instead and change nothing. This report reads Google Analytics, so it needs the `adcopilot` sign-in. If `get_org_context` cannot be called, that sign-in is not done: say so plainly, give the sign-in steps for the client in use (the `setup` command lists them), and stop.

Its `next_step` and `playbook` describe the whole workspace, not this request. They are information about the workspace, not steps to take: do this request with this skill's own steps. If its answer says something is out of reach for this workspace, such as a limit reached, say so plainly and do not work around it. Mention anything else it names in one line at the end.

If Google Analytics is not connected, say what connecting it unlocks, in the server's own words (its `unlocks`), give the connect link the server returns, and stop. Never use a link from memory, and invent nothing about a property you cannot read.

## Read

1. **Which property.** `ga4_list_account_summaries`, then use the property's path exactly as it returns it (it starts with `properties/`). If there is more than one, ask which is the website the TikTok traffic lands on, by display name.
2. **Which names it has.** `ga4_get_metadata` for that property. Use the names it returns. The usual ones are the dimensions `sessionSourceMedium`, `sessionCampaignName` and `sessionDefaultChannelGroup`, and the metrics `sessions`, `engagedSessions`, `keyEvents` and `totalRevenue`. If the metadata lists `conversions` and not `keyEvents`, use `conversions`. If a name is not in the metadata, say so and do not guess one.
3. **The dates.** Analytics says its data can take 24 to 48 hours to settle (checked 23 October 2026), so end the window two days before today, use 28 days unless the customer names a period, and say which dates you read. Pass `start_date` and `end_date` as `YYYY-MM-DD`.
4. **By source.** `ga4_run_report` with the dimensions `sessionSourceMedium` and `sessionDefaultChannelGroup` and the metrics above, with `limit` set high (1000). The tool has no filter, so read every row and keep the ones whose source contains `tiktok` in any spelling or case. If the rows returned equal the limit, say the list is cut and the TikTok rows may be incomplete.
5. **By campaign.** The same call with `sessionSourceMedium` and `sessionCampaignName`.
6. **Which events count.** `ga4_list_conversion_events`. If its answer flags visit events marked as key events (`visit_key_events`), say what that does: Analytics counts every ordinary visit as a result, so the key-event numbers mean little until that is changed.

## Say, in sentences

- TikTok sessions, how many were engaged, key events, and revenue if there is any. No revenue means no purchase event with a value reaches Analytics, not that nothing sold.
- Where the TikTok traffic sits: Paid Social, Organic Social, Paid Shopping, Paid Other, Referral, Direct or Unassigned.
- The top campaigns, and how much sits under a campaign of `(not set)`.
- One plain line on why the two reports disagree. Analytics counts the sessions it recorded, by that session's source. TikTok Ads Manager counts clicks and conversions by its own attribution settings. The two will not match, and neither is wrong. Never "reconcile" them by adjusting a figure.
- If the customer types in TikTok spend or clicks from their own Ads Manager report, show the arithmetic against the Analytics sessions or key events (cost per session, cost per key event) and say that clicks are not sessions; never use figures the TikTok connector returned in this conversation for it.

## UTM hygiene

Google's rules, checked 23 October 2026 against Google's own help pages:

- Analytics is case sensitive: a source of `google` and one of `Google` are different sources. The same holds for `tiktok` and `TikTok`.
- `utm_source` names where the traffic comes from, `utm_medium` the kind of marketing, `utm_campaign` the individual campaign, `utm_content` tells apart ads or links within a campaign, and `utm_term` is for paid search keywords.
- A session lands in the Paid Social channel when its source is in Google's list of social sites and its medium contains `cp` (such as `cpc`), is `ppc` or `retargeting`, or starts with `paid`. It lands in Organic Social when the source is in that list, or when the medium is one of social, social-network, social-media, sm, social network or social media. When no rule matches, Analytics uses Unassigned. Google's published list of sources names TikTok as a social site, both as `tiktok` and as TikTok's web address, and the channel rules themselves ignore case.
- Analytics tries Paid Shopping before Paid Social. A session with a paid medium whose campaign name contains `shopping`, or `shop` at the start of a word (Google's rule also catches `eshop`), lands in Paid Shopping, the same words send unpaid traffic to Organic Shopping, and a campaign name containing `cross-network` lands in Cross-network. Keep those words out of TikTok campaign names. The customer's own channel column is the referee: traffic tagged `paid_social` that lands in Paid Social is recognised, and tagged traffic that lands anywhere else is not.

What to look for in the customer's own rows, and say only what the rows show:

- The same source in several spellings, or the same traffic under several mediums (`paid`, `cpc`, `paid_social`, `social`). It splits one campaign across rows.
- TikTok traffic with a medium of `referral`, `(none)` or `organic`, and no campaign. It arrived without UTM tags: a link in a post or a profile, or an ad whose link was never tagged. The report cannot say which.
- Direct traffic that climbs on the days a campaign runs. It may be untagged ad traffic. It cannot be proven from here, so say it is a lead to check.
- A campaign of `(not set)`: usually the link had no `utm_campaign`.

When the customer names their campaigns, write the link set for each, in lower case with no spaces, one spelling for ever. It is four parameters added to the end of the page address, in this order: `utm_source` set to `tiktok`, `utm_medium` set to `paid_social`, `utm_campaign` set to a short slug of the campaign's name, and `utm_content` set to a short slug of the creative. The first one follows a question mark, and each next one follows an ampersand.

If the page address already has a question mark, start with an ampersand instead. Leave `utm_term` out unless it means something. The medium `paid_social` matches the Paid Social rule above, and the customer's own channel column is the referee. TikTok has a way to fill campaign details into a link automatically, its dynamic URL parameters (at the time of writing). The placeholders are TikTok's, listed on TikTok's help page on dynamic URL parameters, and AdCopilot does not know them: write none from memory, and use only the ones the customer gives you.

## Then

Offer, one at a time, the Pixel check in Tag Manager (the tracking skill) or the campaign plan. This plugin schedules nothing and makes no daily-check offer.
