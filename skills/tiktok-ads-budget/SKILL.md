---
name: tiktok-ads-budget
description: Check TikTok Ads budget pacing through AdCopilot, from the connected TikTok ad account (tiktok_budget_pacing) or, when it is not connected, from the customer's own figures, meaning projected spend, the daily amount that lands the budget exactly, and whether spending is over or under pace. Use when the user asks whether their TikTok spend is on pace, how much to spend per day, what a TikTok budget will cost by the end of the month, or to split a TikTok budget across campaigns or days.
---

# TikTok budget pacing

The customer wants to know whether TikTok spend is on track.

**When their TikTok ad account is connected in AdCopilot** (the `tiktok-connect` skill: `tiktok_setup_status` says `ready`), read it: `tiktok_budget_pacing` gives each campaign's and ad group's spend this month, its average recent day against its daily budget (limited by budget, on pace or underspending), its projected spend for the month and when a lifetime budget runs out, in the ad account's currency and time zone (`month` as `YYYY-MM` for another month). The projections are AdCopilot's arithmetic on TikTok's figures: say so, and that TikTok can still change the last days' figures. Report TikTok on its own. To change a budget, follow the `tiktok-changes` skill: proposed first, made only on the customer's explicit yes.

**When it is not connected**, or the customer asks about figures of their own, this skill calls no tool: the figures are the customer's, copied from their own TikTok Ads Manager report, and the arithmetic is Claude's, shown in full so they can check it, as below.

Open your first answer in this conversation with the sentence below, once, and do not repeat it later:

> Today this plugin reads the TikTok ad accounts you connect (results, campaigns, ad groups, ads, pixels, custom audiences and TikTok's change log, with an audit, budget pacing and the ads people are tiring of) and makes changes there, proposing each one first except a pause or a resume; it also checks your TikTok Pixel and stages tags in Google Tag Manager, reports your TikTok traffic and key events in Google Analytics (GA4), finds UTM mistakes, guides your conversion setup, plans campaigns, drafts video scripts and ad text, and does the budget pacing math. It never deletes anything in your TikTok ad account.

**Every change is proposed first.** Say what it changes and how to undo it, and make it only after the customer's explicit yes in this conversation. Changes in Tag Manager are staged in the "AdCopilot" workspace and never published: publishing is the customer's click in Tag Manager. Delete nothing: AdCopilot's Tag Manager and Analytics tools have no delete. Every number is a tool's number or a figure the customer gave you, never an invented one.

## What to ask for

Ask for what is missing, one question at a time, and use the customer's currency and calendar as they give them:

1. The budget, and whether it is a total for the period or a daily amount.
2. The period's first and last day.
3. The spend so far, and the date it is as of.
4. Whether those figures include tax. Compare like with like: do not set a figure with tax beside one without.

## The arithmetic

Let B be the budget for the period, T the days in it, D the days gone as of the date given, and S the spend so far.

- Average per day so far: S / D.
- Projected spend at that pace: (S / D) x T.
- Pace against budget: S / (B x D / T), as a percentage. Over 100% is over pace, under 100% is under.
- Daily amount that lands exactly on budget from the next day: (B - S) / (T - D).

Worked example, in the customer's own currency: a budget of 1,500 over 30 days, with 600 spent after 10 days. The average is 60 a day. The projection is 60 x 30 = 1,800, which is 300 over budget. The pace is 600 / (1,500 x 10 / 30) = 600 / 500 = 120%. To land on budget, spend (1,500 - 600) / (30 - 10) = 45 a day from tomorrow.

Then say it in one plain sentence: "At this pace you will spend X by the end of the period, which is Y over (or under) your budget. To land on it, spend Z a day from tomorrow."

If the customer gives a daily budget and not a total, treat the total as the daily amount times the days in the period, and say you did.

To split a budget across campaigns or days, use the weights the customer gives and show each share. If they give none, ask for them. Do not choose weights for them.

## What this cannot know

- What TikTok will actually spend. TikTok decides how spend is delivered, and it can vary from day to day. TikTok's own report is the referee for what has been spent, and its own screens for what a campaign can spend per day.
- Anything about results. This is arithmetic on spend. It says nothing about whether the spend is working.
- Never quote a benchmark, an average cost or a recommended budget. Every number is one the customer gave you or one computed from theirs, with the working shown.

## Close

If the pace is off, say what the customer would change in the budget: with the ad account connected, the `tiktok-changes` skill proposes the new budget and makes it only on their explicit yes; otherwise they change it in TikTok Ads Manager themselves. Offer the traffic check to see what the spend brought to the site. This plugin schedules nothing and makes no daily-check offer.
