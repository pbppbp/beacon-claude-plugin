# Beacon plugin for Claude

Beacon, from HRMorning, keeps your company's HR context at hand. This plugin adds five skills that teach Claude HR workflows over Beacon's connector, so Claude answers from Beacon's employment-law knowledge base and HRMorning's guidance, with the source attached. Check it before you say it.

## The skills

| Skill | What it does | Try asking |
|---|---|---|
| `state-compliance-check` | Lays out what each of your states' rules say on one topic, with each rule's citation and official source | "We have people in NJ, PA and CA. What are the final paycheck rules in each?" |
| `policy-from-template` | Drafts a policy from Beacon's reviewed templates, in your state's version and sized to your company, or compares your own policy with Beacon's template | "Draft a remote work policy for our 40-person company in Colorado." |
| `compliance-deadlines` | Lists the filings, notices and new rules coming due for your states, with what to do and the authority for each | "Which compliance deadlines are coming up for us in the next 60 days?" |
| `find-hr-guidance` | Finds HRMorning articles, case summaries, guides and webinars, or gets Beacon's answer with its sources | "Find HRMorning articles about pay transparency laws." |
| `recertification-credits` | Lists the SHRM and HRCI credit you earned in HRMorning's workshops in Beacon, with each activity ID and how to claim it | "Which SHRM credits can I claim from HRMorning workshops?" |

## What you need

- A Beacon account. You sign in with it when you connect Beacon in Claude. Create one at https://beacon.hrmorning.com.
- Some of Beacon's tools need a Beacon plan that includes them. When yours doesn't, Beacon says so and links to its plans.

## What this plugin runs, sends and fetches

- It runs nothing on your computer, and it holds no keys or passwords.
- It connects Claude to one server, Beacon's, at https://beacon.hrmorning.com/api/mcp. That is the same server as Beacon's connector in Claude's directory. You sign in on Beacon's own pages.
- Its skills send Beacon only what the task needs: your question, the states, your company's size, a policy type. They tell Claude to leave out employees' names, health details and other personal information.
- Each request to Beacon carries an `X-Beacon-Plugin` header with this plugin's name and version, so Beacon can count the calls that come through the plugin. It identifies the plugin, not you.
- Beacon saves each question you ask Beacon in Claude, and its answer, to your Conversation History in Beacon, marked "From Claude". Searches and lookups aren't saved there. Beacon never reads your Claude chats or memory.
- Privacy Policy: https://beacon.hrmorning.com/privacy. Terms: https://beacon.hrmorning.com/terms.

## Limits

Beacon's guidance covers U.S. employment law, in English. In Claude, Beacon uses HRMorning's content and your company's basic details (its name, size, industry and states). It doesn't use your Company Library documents or your earlier Beacon conversations there. Beacon gives HR guidance; it never approves, denies or decides an HR matter. People do.

## Support

beacon@hrmorning.com, or https://beacon.hrmorning.com/contact.

## License

Copyright 2026 ForgeIntent LLC. This plugin's files are licensed under the Apache License, Version 2.0 (see `LICENSE`). Beacon's content, server and data are not part of this repository, and the license grants no right to the Beacon or HRMorning names or marks.

This repository is published from Beacon's own source, so changes are made there. Please send questions and suggestions to beacon@hrmorning.com.

<!-- beacon-disclaimer:start (written by npm run plugin:build; do not edit by hand) -->
Beacon is an informational HR guidance tool, not a lawyer and not a legal-advice service. For your specific situation, consult a qualified employment attorney.
<!-- beacon-disclaimer:end -->
