---
name: compliance-deadlines
description: List the employer filings, notices and new rules coming due for a company's states from Beacon, with what to do and the authority for each. Use when someone asks what's due, what's coming up, or what to file this month, quarter or year.
---

# Compliance deadlines

List what is coming due for the member's company, from Beacon by HRMorning. The member is the person you're helping, signed in to Beacon.

## Steps

1. Call `list_compliance_deadlines`. Leave `jurisdictions` out to use the states in the member's Beacon profile plus federal law, or pass the states they name. Set `days_ahead` to the window they ask for (Beacon's default is 90 days, and the most is 365). Pass `employee_count` only when the member gives a number.
2. Group the items by month, soonest first. For each item in `deadlines`: the due date and the days until it, the title, the states, what to do, and the citation.
3. A long window can hold more items than Beacon details. Beacon then lists the rest in `more_deadlines` with only a title, states and date. List them after the detailed items, by date, under a heading that says they're in brief, and don't add what to do or a citation for them. `total_deadlines` counts every item in the window: give that number, and if it's more than both lists hold, say how many Beacon didn't list. Offer to get the details for the brief items by asking Beacon about fewer states at a time.
4. Say what was checked: the jurisdictions and the employee count the result reports, and the window.
5. Beacon's list holds only items its reviewers have approved, so it isn't a complete calendar. A short or empty list means Beacon's reviewed set has nothing more for that window, not that nothing is due. Say so plainly, offer to look up a state's rules with `lookup_employment_rules`, and give the result's `beacon_url`, the Compliance Calendar in Beacon.

## Example requests

- "Which compliance deadlines are coming up for us in the next 60 days?"
- "What do we have to file in January?"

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
