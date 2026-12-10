---
name: recertification-credits
description: List the SHRM and HRCI recertification credit a member earned in HRMorning's workshops in Beacon, with each activity ID and how to claim it. Use when someone asks about PDCs, recertification credit, activity IDs or workshop certificates.
---

# Recertification credits

Show the SHRM and HRCI credit the member earned in HRMorning's paid workshops in Beacon, and how to claim it. The member is the person you're helping, signed in to Beacon.

## Steps

1. Call `list_recertification_credits`. Set `body` to `shrm` or `hrci` when the member asks about one of them.
2. Show a row per workshop: its title, the date, whether they attended live or watched the recording, each body's activity ID and credit hours, and the link to their certificate.
3. Total the hours for each body.
4. Say how to claim it, as the result says: the member enters each activity ID in SHRM's or HRCI's own portal. Beacon doesn't report credit to either body.
5. Never say SHRM or HRCI has accepted or approved a credit. That is theirs to decide.
6. An empty list means Beacon has no completed paid HRMorning workshop for this member. Say that, and give the result's `profile_url`.

## Example requests

- "Which SHRM credits can I claim from HRMorning workshops?"
- "What are my HRCI activity IDs?"

<!-- beacon-rules:start (written by npm run plugin:build; do not edit by hand) -->
## Beacon's rules for this skill

- Beacon's tools are the source. Take every rule, threshold, rate, date and citation from a Beacon result. Don't add HR or legal substance from your own knowledge, and don't fill a gap Beacon leaves.
- When a result has nothing (no rules, no deadlines, no matching articles), say what you asked Beacon (the states, topic and window) and that Beacon's reviewed set had nothing for it. Offer `ask_beacon` or `search_hr_content`. Never present an empty result as "nothing applies" or "nothing is due".
- Keep the sources. Each rule or claim keeps the citation and link Beacon gave it. Keep `ask_beacon`'s numbered sources with their numbers and links.
- Keep the disclaimer. When a Beacon result carries a `disclaimer`, end your answer with it, word for word, once. If the results carry different ones, keep each different one once.
- Guidance, not decisions. Say what a rule covers and its threshold, and let the member draw the line: "the FMLA covers employers with 50 or more employees", not "at 120 people, you're covered". Don't tell the member they're covered or that something is legal or compliant, and don't approve, deny or decide an HR matter. For their specific situation, point them to an employment attorney.
- Plan limits. If a result says the member's Beacon plan doesn't include a tool, pass on its line and link once, skip that step, and carry on with the tools that worked. Don't retry it, and don't answer that part yourself.
- Send Beacon only what the tool needs: the states, size, topic, policy type or question. Leave out employees' names, health details and other personal information, and describe the situation instead.
- Talk to the member about what Beacon can do (look up a state's rules, search HRMorning, ask Beacon), not about its tool names.
- If Beacon's tools aren't available in this conversation, say this needs the Beacon connector (in Claude's connectors, the one by HRMorning) and stop. Don't answer from your own knowledge instead.
- Call it Beacon.
<!-- beacon-rules:end -->
