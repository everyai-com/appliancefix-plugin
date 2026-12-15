---
name: appliancefix
description: Repair or replace appliances with ApplianceFix's tools (repair or replace, typical repair costs, triage appliance symptom, compare technician quotes, draft service request). Use when someone asks for help with any of these.
---

# ApplianceFix

The plugin connects the `appliancefix` MCP server. Pick the tool that matches the question:

- **Repair or replace** (`repair_or_replace`): Decide whether to repair or replace a home appliance from its type, age and repair quote, using built-in typical lifespans, new-unit prices and the 50% rule; returns verdict, ratios and reasons.
- **Typical repair costs** (`typical_repair_costs`): List typical US repair cost ranges for an appliance's common repairs, plus diagnostic fee, new-unit price and lifespan, adjustable for low/average/high cost areas.
- **Triage appliance symptom** (`triage_appliance_symptom`): Triage an appliance symptom safety-first: gas smell, smoke or sparking means stop and call a pro; otherwise safe no-tool checks, likely causes and typical repair range.
- **Compare technician quotes** (`compare_technician_quotes`): Rank 2-6 repair quotes you already have by total cost (repair plus diagnostic fee unless waived), rating, warranty and visit speed; flags short warranties and above-typical prices.
- **Draft service request** (`draft_service_request`): Draft (never send) a repair-visit request to a technician with appliance, brand/model, age, symptom, preferred dates and the questions to ask (diagnostic fee credit, parts, warranty).

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
