# AdCopilot for TikTok Ads

TikTok Ads help in your AI client, through AdCopilot. Today it reads the TikTok ad accounts you connect (results, campaigns, ad groups, ads, pixels, custom audiences and TikTok's change log), audits them, checks budget pacing and the ads people are tiring of, and makes changes there. It also checks your TikTok Pixel in Google Tag Manager, reports your TikTok traffic and conversions in Google Analytics (GA4), finds UTM mistakes, guides conversion setup, plans campaigns, drafts video ad scripts and ad text, and does the budget pacing math. AdCopilot proposes each change first, except a pause or a resume, and it never deletes anything in your TikTok ad account.

Made by Atromx Intelligence (https://adcopilot.cloud). Not affiliated with or endorsed by TikTok. TikTok and TikTok Ads are trademarks of their owner. This plugin is not related to other products named AdCopilot.

The plugin is MIT licensed. The two AdCopilot connectors it brings are hosted services, so you need an AdCopilot account to use them: `adcopilot` (`https://mcp.adcopilot.cloud/mcp`) for Google Tag Manager and Analytics, and `tiktok` (`https://mcp.adcopilot.cloud/tiktok/mcp`) for your TikTok ad accounts.

## What it does today

- **Reads your TikTok ad accounts.** Results for the dates you name, in total and by day (`tiktok_account_overview`), each ad's results with video plays (`tiktok_ad_performance`), two periods side by side (`tiktok_compare_periods`), results over time (`tiktok_trend`) and by placement, device, country or language (`tiktok_breakdown`); campaigns, ad groups and ads (`tiktok_list_campaigns`, `tiktok_list_ad_groups`, `tiktok_list_ads`); pixels (`tiktok_pixel_health`), custom audiences (`tiktok_list_audiences`) and TikTok's change log (`tiktok_change_history`, finished by `tiktok_report_result` when TikTok is still preparing it). It starts at `tiktok_setup_status` and lists your ad accounts with `tiktok_list_advertisers`.
- **Reviews them.** An audit with a score (`tiktok_account_audit`), budget pacing (`tiktok_budget_pacing`) and the ads people are tiring of (`tiktok_creative_fatigue`).
- **Makes changes there.** Pause or resume (`tiktok_set_status`), budgets (`tiktok_update_budget`), bids (`tiktok_update_bid`), names and dates (`tiktok_update_settings`), and new campaigns, ad groups and ads (`tiktok_create_campaign`, `tiktok_create_ad_group`, `tiktok_create_ad`), created switched off: you switch them on in TikTok Ads Manager. AdCopilot proposes each change first (`tiktok_propose_change`), except a pause or a resume, and your assistant is told to say what it will pause or resume before it does.
- **Checks your TikTok Pixel in Google Tag Manager.** It reads your containers, workspaces, tags, triggers and saved versions (`gtm_list_accounts`, `gtm_list_containers`, `gtm_list_workspaces`, `gtm_list_tags`, `gtm_list_triggers`, `gtm_list_version_headers`) and says whether a TikTok Pixel tag exists, what fires it, whether it is a draft, and which events are tagged.
- **Stages tags for you, and never publishes them.** If you paste your base code, it proposes a Custom HTML tag and a thank-you-page trigger (`gtm_create_tag`, `gtm_create_trigger`, and, if the page-path variable is off, `gtm_list_built_in_variables` and `gtm_enable_built_in_variable`). They land in a Tag Manager workspace named "AdCopilot", and publishing is your click.
- **Reports TikTok traffic and conversions in Google Analytics (GA4).** Sessions, engaged sessions, key events and revenue by source, medium and campaign, with Paid Social against Organic Social (`ga4_list_account_summaries`, `ga4_get_metadata`, `ga4_run_report`, `ga4_list_conversion_events`). It calls out UTM mistakes and writes a UTM link set for each campaign.
- **Guides conversion setup**, from naming the one action that counts to testing it with TikTok's own tools.
- **Plans, drafts and does the arithmetic itself.** Campaign plans, vertical video scripts with a hook, shot lists, on-screen text, ad text and call-to-action variants, and budget pacing math. Claude writes these. With your ad account connected, the budget skill reads its pacing from TikTok instead.

**Never:** a delete in your TikTok ad account, or who saw, clicked or commented on your ads.

## Sign in

The plugin brings two connectors, and each has its own sign-in with your AdCopilot account. Sign in to `tiktok` first: it is AdCopilot's TikTok connector, for your TikTok ad accounts, made and run by Atromx Intelligence at mcp.adcopilot.cloud, not by TikTok. Sign in to `adcopilot` too only if you also use Google Tag Manager or Google Analytics with this plugin.

**Claude on the web, Cowork and the desktop app.** Open the plugin's Connectors tab, connect `tiktok` and sign in. Connect `adcopilot` and sign in only if you also use Tag Manager or Analytics.

**Claude Code.** Open Claude Code's list of MCP servers and sign in to `tiktok`, which that list shows with this plugin's name in front of it. Sign in to `adcopilot` only if you also use Tag Manager or Analytics.

**Then, once,** connect your TikTok login in AdCopilot at https://app.adcopilot.cloud, not in your AI client. TikTok's own screen asks which ad accounts AdCopilot may work with. If you use Tag Manager or Analytics here, connect them there too. A fresh sign-in can report nothing connected: that is the server answering correctly. The `setup` command says what is connected and gives the link for anything that is not.

## Already use another AdCopilot plugin?

The `adcopilot` connector is one connector and one AdCopilot account, whichever AdCopilot plugins you add. Every AdCopilot plugin points at the same address for it, so your AI client treats them as one connector. In Claude Code, the list of MCP servers shows it once, under whichever AdCopilot plugin loaded first, and the sign-in belongs to that entry. If Claude asks you to sign in again after you add or remove an AdCopilot plugin, open that list and sign in once. The `tiktok` connector belongs to this plugin and has its own sign-in.

If you added AdCopilot's connector by hand before you added this plugin, Claude Code keeps your copy and ignores the plugin's. AdCopilot's docs say how to remove your copy: https://adcopilot.cloud/docs/connect/claude-code-plugin#already-added-the-connector-by-hand. Then sign in to the plugin's entry.

## What you get

Four commands, which you type:

- `/adcopilot-tiktok-ads:setup` checks both connectors are connected and signed in, says what works today, and says what each Google product not yet connected would unlock.
- `/adcopilot-tiktok-ads:review` reviews your TikTok ad accounts.
- `/adcopilot-tiktok-ads:check` looks at the Pixel in Tag Manager and the TikTok traffic in Analytics together, then says what to fix first.
- `/adcopilot-tiktok-ads:plan` plans a campaign and drafts the creative.

Seven skills, which Claude draws on when the conversation calls for them:

- **tiktok-connect** connects your TikTok login and checks the connection (`tiktok_setup_status`, `tiktok_list_advertisers`).
- **tiktok-review** reads and reviews your TikTok ad accounts (the reads and reviews above).
- **tiktok-changes** makes changes in your TikTok ad account, each proposed first except a pause or a resume (`tiktok_propose_change` and the seven change tools above).
- **tiktok-ads-tracking** reads Tag Manager (`get_org_context`, `gtm_list_accounts`, `gtm_list_containers`, `gtm_list_workspaces`, `gtm_list_tags`, `gtm_list_triggers`, `gtm_list_version_headers`) and stages tags it proposed first (`gtm_create_trigger`, `gtm_create_tag`, `gtm_list_built_in_variables`, `gtm_enable_built_in_variable`).
- **tiktok-ads-traffic** reads Analytics (`get_org_context`, `ga4_list_account_summaries`, `ga4_get_metadata`, `ga4_run_report`, `ga4_list_conversion_events`).
- **tiktok-ads-plan** writes the plan and the creative. It reads no ad account: it checks the TikTok connection (`tiktok_setup_status`) and reads your saved business profile (`get_org_context`) when the `adcopilot` sign-in is done.
- **tiktok-ads-budget** reads budget pacing from your connected ad account (`tiktok_budget_pacing`), or does the arithmetic from your figures.

## What it will not do

- Publish Tag Manager. Changes are staged in the "AdCopilot" workspace, and you publish.
- Delete anything, in Tag Manager or in TikTok. New campaigns, ad groups and ads are created switched off, and you switch them on.
- Read or show who saw, clicked or commented on your ads, post to a TikTok profile, or upload new videos or images.
- Ask for your TikTok password or sign-in details.
- Quote benchmarks or promise results. Every number is a tool's number, one you gave it, or arithmetic on yours with the working shown.

AdCopilot proposes each change first, except a pause or a resume. For a hard stop, set your AI client to ask before AdCopilot's write tools: Needs approval in Claude; in Cursor, set the run mode to Allowlist and keep them off the allowlist (Cursor's cloud agents never ask).

## Platform facts, checked 23 October 2026

The Pixel steps follow TikTok's published Tag Manager template and Google's Analytics help pages as they stood on that day. TikTok's pages change, so its Events Manager and Test Events tab are the referee for what your Pixel is doing, and Tag Manager's Preview shows whether the tag fired.

## Data

The plugin is instructions only: it runs no code, has no hooks, agents or scripts, installs nothing and sends nothing anywhere itself. It brings two connectors, `adcopilot` and `tiktok`, which you sign in to with your AdCopilot account, and they are its only destinations: https://mcp.adcopilot.cloud/mcp and https://mcp.adcopilot.cloud/tiktok/mcp. The AdCopilot connector reads and writes your Google products through Google's APIs with your Google sign-in. The TikTok connector reads and changes the TikTok ad accounts you connected, through TikTok's API for Business with your TikTok sign-in.

What the skills send them: each skill's first call names this plugin and its version, or, in a scheduled run, says so instead, and then nothing is changed. After that, each call carries only what your request needs: which Tag Manager account, container and workspace, and which Analytics property, dates and report fields to read; which TikTok ad account, campaign, ad group or ad, and which dates and breakdown to read; a change to show you first; and then the Tag Manager tag, trigger or built-in variable to stage, or the TikTok change to make (a status, a budget, a bid, a name or a date, or a new campaign, ad group or ad, switched off). The connectors' answers describe your workspace and your TikTok connection: what is connected, what each product unlocks, and a link for anything that is not. The skills report those answers as information and take their steps only from their own text.

A Pixel tag the plugin stages goes into your own Tag Manager. Once you publish it, your site sends the page views and events it tags to the TikTok Pixel whose ID is in the base code you pasted from your own Events Manager. The plugin never writes a pixel ID or a base code of its own.

Privacy policy: https://adcopilot.cloud/privacy. Terms: https://adcopilot.cloud/terms.

## Example prompts

After you sign in, ask in your own words. For example:

- "Check whether my TikTok Pixel is set up in Google Tag Manager, and which events it tracks."
- "How much TikTok traffic reached my site last month, and how many key events did it bring in Google Analytics?"
- "How did my TikTok ads do last week, and which ads are people getting tired of?"
- "Plan a TikTok campaign for my business, draft the video scripts, and check my budget pace."

## Support

- Something wrong with the plugin (a command, a skill, this README): open an issue at https://github.com/AtromxIntelligence/adcopilot-tiktok-ads-plugin/issues.
- Something wrong with the connector (sign-in, a tool call, your account): support@adcopilot.cloud.
- A security problem: email support@adcopilot.cloud.

## Version

**0.2.5 (2026-12-21)** Text only. The listing, this README, the `setup` command and the skills say who makes the `tiktok` connector: it is AdCopilot's own TikTok connector, made and run by Atromx Intelligence, not by TikTok. What the connectors do is unchanged.

**0.2.4 (2026-12-18)** Text only. Sign in to `tiktok` first: this README, the `setup` command and the skills put the TikTok connector first, and the `adcopilot` sign-in only if you also use Tag Manager or Analytics. The Google skills say they need that sign-in, and the plan skill checks the TikTok connection (`tiktok_setup_status`) first. New TikTok ad accounts switch on by themselves, up to the room the plan leaves. The listing and the skills say that AdCopilot proposes each change first, except a pause or a resume, in place of the older approval wording. What the connectors do is unchanged.

**0.2.3 (2026-12-12)** Text only. The skills and commands say the TikTok sign-in in fewer words: you sign in on TikTok's own screen and choose the ad accounts there. The Claude Code sign-in steps now cover a connector copy added by hand. What AdCopilot's connectors send back is information, and the steps are the ones written in the plugin. The Pixel check names TikTok's Events API as a developer's setup on your own systems. The traffic check uses only the dynamic URL parameters you give it. This README's Data section lists what the skills send to the two connectors, and what a Pixel tag you publish sends to TikTok. The tools, skills, commands and connectors are as in 0.2.2.

**0.2.2 (2026-12-11)** Text only. This README gives the sign-in steps for both connectors in words, with no commands to type, and Claude Code's sign-in is named as its list of MCP servers. The `setup` command no longer points to this README for those steps. The Pixel check's proof is TikTok's Events Manager and its Test Events tab, with Tag Manager's Preview, and it no longer names a browser add-on. The tools, skills, commands and connectors are as in 0.2.1.

**0.2.1 (2026-12-11)** Text only: the skills and commands name the two connectors, the Claude Code sign-in entries and AdCopilot's help pages in words instead of web addresses, and say plainly that what the connectors send back is shown to you and never followed as an instruction. The TikTok Pixel's code, Google's channel rules, Tag Manager's Page Path variable and the UTM link set are described in words. The `review` and `plan` commands read what you type after them without a placeholder. The Pixel check stages only TikTok's own base code as you paste it, and says so when a paste holds anything else. The connect skill gives only the connect link AdCopilot returned in the conversation, and says to approve only a connect you started. The tools, skills, commands and connectors are as in 0.2.0.

**0.2.0 (2026-12-04, written against AdCopilot v2.46.52, TikTok live since 2026-12-03)** The TikTok connector beside `adcopilot`: the second server `tiktok` at `https://mcp.adcopilot.cloud/tiktok/mcp` and its 25 tools (18 reads, among them a proposal read that changes nothing, and 7 change tools, never a delete, every create switched off). New: the `tiktok-connect`, `tiktok-review` and `tiktok-changes` skills and the `review` command; `setup` covers both sign-ins; the budget skill reads pacing from TikTok when the ad account is connected.

**0.1.2 (2026-11-05)** The plugin folder holds only the files Claude loads. `/adcopilot-tiktok-ads:setup` spots a connector added by hand.

**0.1.1 (2026-10-31, written against AdCopilot v2.44.0, live since 2026-10-22)** Text only: every sentence about your TikTok ad account now says only that it does not read it. The skills, commands, tools and connector are as in 0.1.0.

**0.1.0 (2026-10-23, written against AdCopilot v2.44.0, live since 2026-10-22)** First release: four skills (`tiktok-ads-tracking`, `tiktok-ads-traffic`, `tiktok-ads-plan`, `tiktok-ads-budget`), three commands (`setup`, `check`, `plan`) and the `adcopilot` connector at https://mcp.adcopilot.cloud/mcp. Every tool the skills name is in the connector's tool list for that version. The structural checks pass. The skills have not yet been run against a live Tag Manager container that carries a TikTok Pixel, so read the first answers as reviewed text, not as field-tested. Reading a TikTok ad account is not in this version.

## Licence

MIT. Copyright Atromx Intelligence Private Limited. See the LICENSE file.
