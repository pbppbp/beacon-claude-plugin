---
name: state-compliance-check
description: Check what U.S. employment rules say on one topic across the states a company works in, from Beacon's reviewed compliance knowledge base, with each rule's citation and official source. Use when someone asks how states differ on a topic such as final pay, sick leave or meal breaks, whether a state's rule reaches an employer their size, or what their states require.
---

# State compliance check

Lay out what each state's rules say on one topic, side by side, from Beacon by HRMorning. The member (the person you're helping, signed in to Beacon) gets every rule with its citation and official source, and draws their own conclusions.

## Steps

1. **Settle the states and the topic.** Use the states the member names. If they say "our states" or name none, ask which states, or ask `ask_beacon`, which applies the states in their Beacon profile. Check at most 5 states plus federal law in one pass, and offer to continue with the rest.
2. **Look up the rules.** Call `lookup_employment_rules` once per state and once with `jurisdiction` set to `federal`, with the topic in a few words (for example "final pay" or "meal break"). Add `category` only when the topic clearly fits one.
3. **Lay them out** as one table, a row per rule: the state, the rule's title, the employee threshold, the effective date, the citation, and a link to the official source. Keep only rules that are about the topic: Beacon matches the topic's words, so a lookup for "final pay" can also return a rule about pay transparency. Leave those out, and if nothing on the topic is left for a state, treat it as a state with nothing (step 5). Then say in a sentence or two where the states differ, using only the rules' own summaries.
4. **Put the pieces together only when asked.** If the member wants to know how the rules fit together for their company, ask `ask_beacon` one question that names the states, the company's size and the topic. Keep its numbered sources, and keep its `conversation_id` for a follow-up.
5. **A state with nothing.** Its row says Beacon's reviewed rules have nothing on this topic for that state. Offer to ask `ask_beacon` or to search HRMorning with `search_hr_content`. Don't fill the row yourself.

## Example requests

- "We have people in NJ, PA and CA. What are the final paycheck rules in each?"
- "Does New York's paid sick leave law cover a 12-person company?"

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
