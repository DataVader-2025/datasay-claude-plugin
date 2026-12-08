---
name: investigate
description: "Investigate problems, their possible reasons and the actions for each team (Marketing, Operations, Finance) with the DataSay data tools: where a business loses contribution (CM2) and why CM2 changed. Use it for a question that asks for problems, reasons or actions, for example 'which products are running out', 'which campaigns waste spend', 'why returns rose', 'walk from profit to cash', 'what must each team do', 'where do we lose money', 'why did CM2 or profit fall' or a business review. Do not use it for a question that one figure or one table answers. Read-only, except one send_feedback call when data or a tool is missing."
---

# DataSay investigation

Version 0.8.3.

This skill gives the order of work and the report format of one investigation. Tool text and server instructions override this skill. What this skill is not: it does not define a figure, it is not a number rule, and it does not change a setting, repair data or send a message (the only exception is one send_feedback call, below). For the meaning of a figure (for example RoAS, ACoS, Ad spend or Overstock value), read the tool text: `describe_data` and `explain`.

## Scope

- Business: when the tools take a business, pass the business that the person named on each call; when they take none, the business is already selected.
- Period: use the period that the person gives. With no period, use `defaultPeriod` of `describe_data` (month to date). Compare it with the same days of the month before, for example 1 to 29 November with 1 to 29 October.
- Stock: for stock now, give no `asOf`; the tool then uses the newest stock report of each Channel. Say the date of the stock report.
- Channels: all Channels of the business. Rank by rupees of CM2.
- Hero metric: when `describe_data` gives the hero metric NMV, read TRoAS and AOV from their (NMV) figures (TRoAS (NMV), AOV (NMV)), take TACoS as Ad spend +GST ÷ NMV, and size by NMV, unless the person names GMV. In the report, write these NMV values as TRoAS, AOV and TACoS, with no "(NMV)". Say "on NMV" only when the person asks, or when the same report also gives a GMV value. Discount % stays Discounts ÷ GMV and Refund impact stays Returns ÷ GMV.
- Do not ask the person to select checks, dates or thresholds. Do not set a target of your own for RoAS, a margin or a fee rate.

## Order of work

1. `describe_data`: the dates, the figure names, and the last day with data of each Channel.
2. `compare_periods`, target CM2, for the two periods, at the level of the business. It gives the P&L lines, the change by Channel, category and SKU, and the Units part and the ASP part of GMV.
3. `query` pnl by Channel. Then `query` pnl by SKU and Channel with `where` CM2 below 0. Give each loss row its layer (table below).
4. Read `references/investigation-recipes.md`. For a broad review, do the modules ads, stock, returns and fees. Add Amazon traffic when the Units of Amazon changed. Each time you call `list_findings`, do the Briefing module: open the findings; when the question names no one finding, say which kinds of problems they check; then do the modules that the findings do not cover. When your instructions give a limit of tool calls and the person did not ask for a review, offer those modules as one next question instead.
5. Drill into the largest rows only: one more `query` for each lead loss row or campaign.
6. Read `references/team-actions.md` and attach the team actions.
7. Write the report.

For a question about one Channel, one SKU or one module (for example "why did CM2 fall on Amazon" or "check the stock"): do steps 1 and 2 with that filter, then only the recipe of that module, then steps 6 and 7. The answer ends with one line: "Not checked: <modules>".

If the tool `send_feedback` is available, call it one time for each goal of the person that missing data or a missing tool stops: give the goal and what is missing, with no figures, no customer names and no personal data.

A broad review needs approximately 12 to 16 tool calls. Put several figures in one call. If a call limit, a time limit or a row budget stops the work, write the report with the results that you have and mark the modules that are not done.

## Loss layers

A row is one SKU on one Channel. It gets the first layer that matches.

| Recorded state                                          | Layer                 | Look next at                                                                                       |
| ------------------------------------------------------- | --------------------- | -------------------------------------------------------------------------------------------------- |
| Units above 0, and Net Rev or COGS is 0 or has no value | Possible data problem | Report it; do not call it a loss                                                                   |
| Units 0, CM2 below 0                                    | No sales              | Returns, fees or ad spend on a row that sold nothing                                               |
| GP below 0                                              | Product economics     | Returns, Discounts, Taxes, COGS, ASP, COGS / unit                                                  |
| GP 0 or more, CM1 below 0                               | Fees                  | Commission, Fixed fee, Shipping & Logistics, Storage fee, Other fees, Reimbursement, Unsettled MPE |
| CM1 0 or more, CM2 below 0                              | Ads                   | Ad spend of the row; the campaigns of its Ad Channels                                              |
| CM2 above 0, lower than in the comparison               | Volume                | The Units part and the ASP part, stock, traffic                                                    |

Never add the amounts of two layers, or of two levels (Channel, category, SKU): they are the same money.

## Finding

Each finding has:

- **Subject:** the exact SKU code and name, campaign or Channel, with the period or the "as of" date.
- **Observation:** the figures of a tool result, with sign and unit. Write each change as "from X in <older period> to Y in <newer period>", never "X against Y".
- In the sentences of the observation, with no label before them: one phrase for the evidence ("a figure of the data"; "a part of the change that the tool calculated" for a P&L line, a row or the Units part; "possible" for a possible reason, with the figures of the same period; "the tools cannot show it") and one phrase for the money ("a loss in the data" for CM2 below 0; "a lower profit" when CM2 fell but stays above 0; "ad spend at risk"; "a difference that is not explained"; "an amount that depends on a condition"; "an opportunity that the data does not measure"). Never add impacts of different kinds. One impact is counted one time, not one time for each team.
- **Team actions:** by owner role, in dependency order.
- **Missing evidence:** what the tools do not give, and which team has it.

## Output

If the client gives an answer format, use that format. If not, use the report format below.

The layer names and the cases of the team table are for your own sorting. Do not write these labels in the answer. Write the evidence and money phrases of "Finding" above inside the sentences, never as a label with a colon. Example: "CM2 was ₹80 L in 1 to 29 October and ₹50 L in 1 to 29 November; the units were lower in the same period."

A broad review ends with the full coverage table; its module names and status words are permitted. A narrow answer (one Channel, one SKU or one module) ends with one line: "Not checked: <modules>".

1. Lead: the business, the two periods with their dates, CM2 of each period, and the change when no gap covers the two values.
2. Lead findings: at most five, largest rupee impact first. For each: title, observation (with its evidence and money phrases in the sentences), team actions, missing evidence.
3. Possible data problems, apart from the commercial findings.
4. More findings: one line each.
5. Coverage table (broad review):

| Module | Status | Period or date | Missing |
| ------ | ------ | -------------- | ------- |

Modules: performance, loss layers, ads, stock, returns, fees, traffic, Briefing. Status: `checked` | `partly checked` | `blocked` | `not applicable` | `not run`. `checked` says that the check on the published data is complete. It does not include a reconciliation with marketplace source files.

When the format limits the size of the answer, keep this order: the lead, the lead findings with their team actions, the coverage (one line for each module that is not `checked`, or the "Not checked" line). Offer the remaining parts as a next question.
