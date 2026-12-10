---
name: policy-from-template
description: Draft an HR policy from Beacon's reviewed policy templates, in a state's version and sized to the company, or compare an existing policy with Beacon's template and the state's rules. Use when someone asks to write, draft, update or review a handbook policy such as PTO, remote work or harassment.
---

# Policy from Beacon's template

Draft a policy from a template Beacon by HRMorning has reviewed, or compare the member's own policy with it. The member is the person you're helping, signed in to Beacon.

## Draft a policy

1. Call `get_policy_template` with the policy type (for example "pto", "remote_work" or "harassment"), the state, and the employee count. If Beacon doesn't know the type, its result lists the types it has: offer those.
2. Pass in `values` only the fill-in fields the member gave you, such as the company name. Leave the rest as the template's bracketed placeholders. Never make up company facts such as accrual rates, addresses or names.
3. For a company in more than one state, fetch each state's version and list where they differ. Don't merge two templates' text into one without saying so.
4. Show the template's title, state, employee range and last review date, then the policy text. Tell the member which placeholders are still to fill.

## Review a policy the member already has

1. The member's policy stays in this conversation. Send Beacon only the policy type, the state and the employee count.
2. Fetch Beacon's template with `get_policy_template`, and the state's rules on the topic with `lookup_employment_rules`.
3. List the differences, each tied to the template's section or to the rule's citation. For example: "Beacon's template covers carryover; your policy doesn't mention it", or "the rule sets a deadline for the final paycheck; your policy gives none".
4. Never call the policy compliant, legal or approved. Suggest that an employment attorney review it before it's adopted.
5. If you need `ask_beacon` about one clause, describe the clause in a sentence. Don't send the whole policy or anyone's name.

## Example requests

- "Draft a remote work policy for our 40-person company in Colorado."
- "Review our PTO policy against Beacon's California template."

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
