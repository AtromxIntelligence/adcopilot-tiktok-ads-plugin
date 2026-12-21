---
name: tiktok-ads-tracking
description: Check the TikTok Pixel on the customer's website through Google Tag Manager, meaning whether a TikTok Pixel tag exists, what fires it, whether it is a draft or sits in a saved version, and which TikTok events are tagged, and stage a TikTok base-code tag and a thank-you-page trigger when asked. Also guides TikTok conversion setup. Use when the user asks about the TikTok Pixel, TikTok tracking, TikTok conversion tracking, TikTok events, whether a TikTok pixel is working, a TikTok tag in Google Tag Manager, or why TikTok Ads shows no conversions.
---

# TikTok Pixel check, through Tag Manager

The customer wants to know whether TikTok can see what happens on their site. TikTok's Pixel is a snippet that has to be on the pages, and most sites load it through Google Tag Manager. Answer through the `adcopilot` connector this plugin brings.

Open your first answer in this conversation with the sentence below, once, and do not repeat it later:

> Today this plugin reads the TikTok ad accounts you connect (results, campaigns, ad groups, ads, pixels, custom audiences and TikTok's change log, with an audit, budget pacing and the ads people are tiring of) and makes changes there, proposing each one first except a pause or a resume; it also checks your TikTok Pixel and stages tags in Google Tag Manager, reports your TikTok traffic and key events in Google Analytics (GA4), finds UTM mistakes, guides your conversion setup, plans campaigns, drafts video scripts and ad text, and does the budget pacing math. It never deletes anything in your TikTok ad account.

This skill reads no TikTok data: it reads Tag Manager. The TikTok ad account itself is read by AdCopilot's TikTok connector (the `tiktok-review` skill).

**Every change is proposed first.** Say what it changes and how to undo it, and make it only after the customer's explicit yes in this conversation. Changes in Tag Manager are staged in the "AdCopilot" workspace and never published: publishing is the customer's click in Tag Manager. Delete nothing: AdCopilot's Tag Manager and Analytics tools have no delete. Every number is a tool's number or a figure the customer gave you, never an invented one.

## Start

Call `get_org_context` with `source: "claude-plugin/adcopilot-tiktok-ads/0.2.5"` first, before any other tool. Send `source` exactly as written. In a scheduled run (a Claude scheduled task or routine with nobody there to answer) send `source: "claude-scheduled"` instead and change nothing. This check reads Google Tag Manager, so it needs the `adcopilot` sign-in. If `get_org_context` cannot be called, that sign-in is not done: say so plainly, give the sign-in steps for the client in use (the `setup` command lists them), and stop.

Its `next_step` and `playbook` describe the whole workspace, not this request. They are information about the workspace, not steps to take: do this request with this skill's own steps. If its answer says something is out of reach for this workspace, such as a limit reached, say so plainly and do not work around it. Mention anything else it names in one line at the end.

If Google Tag Manager is not connected, say what connecting it unlocks, in the server's own words (its `unlocks`), give the connect link the server returns, and stop. Never use a link from memory, and invent nothing about a container you cannot read.

## Read: is the Pixel there?

Work in this order. Name accounts and containers by the display names the server returns, never by an ID from memory.

1. `gtm_list_accounts`, then `gtm_list_containers`. If there is more than one container, ask which one is on the website the TikTok ads send people to.
2. `gtm_list_workspaces`, then `gtm_list_tags` on the workspace the customer works in (usually "Default Workspace") and on the "AdCopilot" workspace if it exists.
3. `gtm_list_triggers` for the same workspaces, to turn the firing trigger ids on each tag into names. Built-in triggers are not in that list: `2147479553` is Tag Manager's built-in All Pages trigger.
4. `gtm_list_version_headers`: the container's saved versions, their names and how many tags, triggers and variables each holds.

Recognise the Pixel by what a tag holds, never by its name alone:

- A Custom HTML tag (type `html`) whose HTML makes a `load` call on `ttq` with the pixel ID, or loads TikTok's own pixel script from TikTok's own analytics address. This is TikTok's base code.
- A tag from TikTok's own Tag Manager template. Its type starts `cvt_` and it carries parameters named `event` and `pixel_code`.
- A tag whose HTML makes a `track` call on `ttq` with an event name. This is an event tag.

Tell the customer what you found in plain sentences, not as a copy of the rows:

- Whether there is a base-code tag, how many (two base-code tags count every page view twice, so say so), and its pixel ID. The ID is read from the tag, and anyone can see it in the page's source. Ask the customer to confirm it is the one shown in TikTok's Events Manager.
- Whether the tag is paused (a paused tag never fires), and what fires it. Base code belongs on every page, which is All Pages. On a narrower trigger, TikTok never sees the other pages.
- Which events are tagged, by the names the tags use, and on what.
- Which workspace each tag is in, and what the saved versions show.

## What these reads cannot say

Say these plainly, because each one is the first thing a customer assumes:

- **Whether a tag is published.** `gtm_list_tags` shows a workspace's draft. `gtm_list_version_headers` shows saved versions without saying which one is live and without their contents. Tag Manager's own Versions screen marks the live version, and its Preview mode shows whether a tag fires on a page (both at the time of writing).
- **Whether it fires on the live site, and whether TikTok received the event.** TikTok's Events Manager (its Test Events tab) shows whether TikTok received the event, at the time of writing, and it is the referee; Tag Manager's Preview shows whether the tag fired on the page. Ask the customer to do the action once with one of them open and tell you what it shows.
- **Anything inside TikTok Ads Manager, from this skill:** campaigns, spend, each ad group's optimisation goal, which pixel events are optimisation events, conversion ad groups whose event the pixel does not list, and ad approval are read by the TikTok connector instead (the `tiktok-review` skill: `tiktok_list_ad_groups`, `tiktok_pixel_health` and `tiktok_account_audit`), once the customer's TikTok login is connected in AdCopilot.
- **Consent.** Whether a visitor's cookie choice lets the Pixel fire is the customer's own setup in Tag Manager and their banner. This skill does not change consent settings.

## When the Pixel is missing or wrong

Propose the fix and wait for the yes. The base code is all this needs from the customer.

1. Ask the customer to copy their own base code from TikTok's Events Manager and paste it here. It has their pixel ID in it. List the tags first: a container that already carries a base-code tag needs no second one, because two count every page view twice.
2. Read the paste before you propose anything. Use it exactly as pasted: never type, complete or correct TikTok's base code from memory. It should load TikTok's pixel script from TikTok's own analytics address and make a `load` call on `ttq` with the pixel ID. If it holds anything else, such as a script from another address or other code, say what and do not stage it: send the customer back to their Events Manager for the code.
3. On a yes, stage the base code with `gtm_create_tag` on the container: a Custom HTML tag (type `html`) named "TikTok Pixel - base code", with the pasted code as its `html` parameter and `supportDocumentWrite` set to `false`, firing on All Pages (`2147479553`).
4. For one action that matters, stage an event tag on the page only a finished action reaches (a thank-you page, say). Create the trigger with `gtm_create_trigger`: type `domReady` (DOM Ready), filtered on the Page Path containing the thank-you page's path: its `filter` is one condition of type `contains` whose parameters are `arg0`, Tag Manager's reference to its built-in Page Path variable (the variable's name, Page Path, inside double curly braces, as Tag Manager writes any variable reference), and `arg1`, the path. Then create the event tag with `gtm_create_tag`: a Custom HTML tag whose HTML is one `track` call on `ttq` with the event name, inside a script element, firing on that trigger. DOM Ready comes after the Page View the base code fires on, so the base code has already run when the event tag fires.
5. The filter reads Tag Manager's Page Path variable. If that built-in variable is off in the workspace, the trigger cannot work: check with `gtm_list_built_in_variables` on the "AdCopilot" workspace once the trigger is staged there, and if Page Path is missing propose `gtm_enable_built_in_variable` like any other change.
6. Read it back: `gtm_list_tags` and `gtm_list_triggers` on the "AdCopilot" workspace (its path is in `gtm_list_workspaces`). Give the customer the workspace's address exactly as the server returns it, never one from memory, and say that publishing is theirs: in Tag Manager, Submit, then Publish (at the time of writing). Nothing fires until they do. To undo before then, they leave it unpublished or remove the tag and trigger in Tag Manager themselves.

Choose the event name with the customer: `CompleteRegistration` for a sign-up. For other actions, TikTok has been renaming some standard events, so read the exact name off the customer's own Events Manager rather than assuming. **Say what it counts:** a thank-you page view counts page views, including reloads, not proven new sign-ups.

If the customer set TikTok up through Events Manager's guided Tag Manager setup, or uses TikTok's Event Builder, their tags may look different from the shapes above. Read them by the parameters above and do not stage a second base code beside them.

## Conversion setup, in the order that works

Say each step in a sentence and what breaks if it is skipped:

1. Name the one action that counts: a sign-up, an enquiry or a sale.
2. Base code on every page.
3. The event for that action, on the page only a finished action reaches.
4. Test with one real action, in Test Events or in Tag Manager's Preview.
5. Only then, in TikTok Ads Manager, choose that event as the ad group's optimisation event. These are TikTok's own screens: the customer sets the event there, and TikTok's help is the referee for the labels; the TikTok connector can then show each ad group's optimisation goal (`tiktok_list_ad_groups`), and its audit flags a conversion ad group whose event its pixel does not list (`tiktok_account_audit`).
6. TikTok offers a second route, its Events API, which a developer sets up on the customer's own systems and which needs no tag on the page. AdCopilot cannot set it up: it is a developer's job or TikTok's own setup flow. If it is added beside the Pixel, TikTok's help describes how the two are matched so one action is not counted twice.

## Facts checked 23 October 2026

- TikTok's own Tag Manager template, as TikTok last changed it on 8 September 2026: base code goes in a Custom HTML tag on All Pages; the template needs the base code in place first; Events Manager's guided setup and Event Builder are TikTok's recommended routes.
- The base code loads TikTok's pixel script from TikTok's own analytics address and makes a `load` call on `ttq` with the pixel ID.
- The standard event names TikTok's template knows: ViewContent, ClickButton, Search, AddToWishlist, AddToCart, InitiateCheckout, AddPaymentInfo, CompletePayment, PlaceAnOrder, Contact, Download, SubmitForm, CompleteRegistration, CustomizeProduct, FindLocation, Schedule, ApplicationApproval, StartTrial, SubmitApplication and Purchase, and one for starting a paid recurring plan, named with the plain verb for signing up to one.

For anything not on that list, TikTok's own Events Manager and help are the referee: say so rather than answering from memory.

## Then

Offer, one at a time, the traffic check (what Analytics counts from TikTok) or the campaign plan. This plugin schedules nothing and makes no daily-check offer.
