---
name: find-hr-guidance
description: Find HRMorning articles, case summaries, guides and webinars on an HR topic through Beacon, or get Beacon's cited answer to an HR question. Use when someone wants something to read on an HR topic, or an answer with its sources attached.
---

# Find HR guidance

Find HRMorning's guidance on a topic, or get Beacon's answer with its sources, from Beacon by HRMorning. The member is the person you're helping, signed in to Beacon.

## Something to read

1. Call `search_hr_content` with the topic in plain words. Ask for up to 10 results when the member wants a reading list.
2. List each item's title, type, publish date and link. Describe an item only by its excerpt: you haven't read the rest of it.
3. Mark anything published more than two years ago: "published <date>; check it's still current". Rules and rates change every year.
4. If the results don't match what the member asked, say so instead of stretching them.

## An answer

1. A question that wants an answer, especially "what are the rules", goes to `ask_beacon`, or to `lookup_employment_rules` for one state's or federal rules. Search finds things to read; it doesn't answer.
2. Keep `ask_beacon`'s answer with its numbered sources. Keep its `conversation_id` too, and pass it back with a follow-up question so Beacon answers in the same conversation.
3. `ask_beacon` can take up to two minutes. If its result says Beacon stopped early, say so and give the conversation link it returns.

## Example requests

- "Find HRMorning articles about pay transparency laws."
- "What does HRMorning say about managing intermittent FMLA leave?"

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
