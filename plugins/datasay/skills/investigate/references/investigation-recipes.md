# Investigation recipes

One recipe for each module. The names of datasets, figures and row types are those of `describe_data`; if a name here is not in its result, use the name that `describe_data` gives. Tool text and server instructions override these recipes.

Each recipe gives the calls, what to look for, and what the tools cannot show. "Cannot show" items go into "Missing evidence" of the finding. Do not fill them with an assumption.

## 1. Performance (always)

- Call: `compare_periods`, target CM2, the period and the same days of the month before. Plan one call, for the business.
- Call: `query` pnl, row type Channel: GMV, Net Rev, Units, GP, CM1, Ad spend, CM2, CM2 margin.
- Look for: the Channels and SKUs with the largest CM2 change; which P&L lines changed as a percentage of Net Rev; the Units part against the ASP part of the GMV change.
- For a second period in `query`, make one call for each period with the same dates as `compare_periods`. The row type month gives full months, not the same days.
- A Channel whose data stops before the end of the period: `compare_periods` gives a gap for it. State the gap with the finding of that Channel.

## 2. Loss layers (always)

- Call: `query` pnl, row types SKU and Channel: GMV, Net Rev, Units, COGS, GP, CM1, Ad spend, CM2; `where` CM2 below 0; sort CM2, lowest first. The result gives the number of rows that match.
- Call: `query` pnl, row types SKU and Channel: Units, Net Rev, COGS, GP, CM2; `where` Units above 0 and COGS at_most 0; sort GP, highest first. These rows sold with no cost: possible data problems. A cell with no value never passes `where`, thus this call does not find a COGS with no value; state each gap or note of a result about missing cost.
- If no loss row is material, write that in one line. The lead findings then come from the largest falls of CM2 (layer "Volume").
- For each lead loss row, one drill call with the lines of its layer (SKILL.md, table "Loss layers").
- A parent or a category with a profit can hold a SKU with a loss. Keep the level of the row in the subject.
- Cannot show: the transfer price or cost basis of a B2B Channel, contract fee rates, the configured selling price or MRP (ASP is the realised price).

## 3. Ads

- Call: `query` ads, row types Ad Channel and campaign: Reported ad spend, Ad Sales, RoAS, Clicks, Ad orders; sort Reported ad spend, highest first.
- Rank in three lists, never in one: (a) spend with Ad Sales of 0; (b) spend with no Ad Sales value (the result has a gap or a note for it); (c) the lowest RoAS among the campaigns with the most spend.
- RoAS, ACoS and the spend names are as the tool text defines them. State the notes of the result with the figures. Do not calculate RoAS or ACoS again from other figures.
- For a lead campaign, one call for the comparison period with a filter on its Ad Channel. For a smaller result, filter on the campaign also: `is` the campaign name, or `starts_with` the start of the names of a group of campaigns.
- The money phrase of a weak campaign is "ad spend at risk". It is not a loss in the data: Ad Sales is not profit, and it is not sales that the ad added.
- Cannot show: which SKU a campaign advertised or sold (the ads dataset has no SKU), search terms, targets. Thus, do not give the loss of a SKU to a named campaign, and do not calculate a break-even RoAS for a campaign.

## 4. Stock

- Call: `query` stock, row types SKU and Channel, "as of" the last complete day: Units in stock, Inbound, Stock value at cost, Overstock value, Sell-through, DoH, Status; sort Stock value at cost, highest first. The notes give the report date of each Channel: state it.
- Call: `query` stock, row types SKU, Channel and warehouse, the same date, filter Status is Stockout: Units in stock, Inbound, Sell-through, Status; sort Sell-through, highest first. This gives the empty warehouses. Do this for all Channels. An empty warehouse matters also when the Channel has stock: the customers near that warehouse wait longer for delivery.
- The notes of the warehouse result give the Channels whose warehouse rows have their own sales, and the rule of `list_findings` "Running out" for a warehouse. State them, and use that rule when you compare with the Briefing. On the other Channels a warehouse row has no Sell-through and has the Status of the SKU on the Channel, thus this call does not find their empty warehouses: mark the stock module `partly checked` for those Channels.
- Look for: a SKU with a high CM2 and Status Stockout or Low; a warehouse with Status Stockout, Sell-through above 0 and Inbound 0, on a SKU that is not Stockout on its Channel row (an empty warehouse); a SKU with Status Overstock and a large Overstock value; one SKU that is Low on one Channel and Overstock on a different Channel, or in one warehouse and in a different warehouse.
- For the money in overstock, use Overstock value (only the stock above the Overstock limit; the tool text gives the rule), not Stock value at cost (all the stock of the row).
- A SKU on a Channel that never had stock has no Status. It is not out of stock: do not report it as a Stockout.
- A row with Status Stockout or Low and Inbound above 0: state the inbound units. Give no "replenish" action for it (`team-actions.md`, "Before a replenish action").
- Join stock to pnl by the SKU code and the Channel of the two results. Never join by a name that looks the same. pnl has no warehouse: give the CM2 of the SKU on the Channel, not a CM2 of the warehouse.
- Cannot show: lead times, the sales of a warehouse on a Channel whose orders do not name the warehouse, which stock can move between warehouses or Channels, reserved or unsellable units. Thus, give no transfer quantity, no order quantity and no date when the stock ends other than DoH.

## 5. Returns

- Call: `query` returns, row types SKU and Channel: Returned units, Shipped units less cancelled, Return rate, Refund value; sort Returned units, highest first.
- For a lead row, one call with a filter on the SKU and the row types Return type and Reason group.
- Look for: a Return rate much higher than the rate of the business; RTO against customer returns; one Reason group with most of the units.
- A reason is the marketplace's label. It supports a possible reason about the product or the listing; it is not proof of a defect.
- Cannot show: customer comments, the date when a unit came back, replacements.

## 6. Fees

- The lines of `compare_periods` give each fee line as a percentage of Net Rev for both periods. No extra call is necessary for the business.
- For a Channel with a higher fee percentage: one `query` pnl call for each period, row type Channel with a filter: Net Rev, Commission, Fixed fee, Shipping & Logistics, Storage fee, Other fees, Reimbursement, Unsettled MPE, Total fees.
- Look for: a fee line that rises while Net Rev falls; fees on rows with no sales; a large change of Reimbursement or Unsettled MPE.
- A fee anomaly is a difference that is not explained, or the tools cannot show it. It is not an overcharge and not a claim amount.
- Cannot show: order-level charges, settlement and payout records, contract rates, product dimensions and weight.

## 7. Amazon traffic (when the Units of Amazon changed)

- Call: `query` traffic, no row type, one call for each period: Sessions, Page views, Ordered units, Unit session %. For one product, add the row type ASIN.
- Look for: which fell more, Sessions or Unit session %. This selects the team action "Visits fell" or "Conversion fell".
- The row type ASIN gives the SKU and the SKU name when a listing maps the ASIN to a SKU. Use only that SKU: do not join an ASIN to a SKU by its name.
- Cannot show: search rank, the share of search.

## 8. Briefing (each time you call `list_findings`)

- Call: `list_findings`. Its figures are as the Briefing saved them on its date. A finding is a lead from a fixed period, made by a few fixed checks (the tool text names its kinds). It is not the full list of the problems of a business and not the state now.
- Open the findings. When the question names no one finding (for example "what did the briefing find"), always open the largest finding by money, then the second and third largest; when your instructions give a limit of tool calls, open only the largest. Open at most five rows of each, and name the others in one line. When the person asks about one finding, open all its rows.
- A stock finding is at its stock report date: read the stock now, with no `asOf`.
- For each other finding, one `query`: by day, from the first day of its period to the last complete day of `describe_data`, with a filter on the ids of its rows (`sku` and `channel` for pnl, stock and returns; `adChannel` and `campaign` for ads). Do not calculate a date. Use only the pairs of its rows (each SKU with its own Channel, each campaign with its own Ad Channel): leave out the other result rows. A row with no ids is not in the published data: name it, and do not read it.
- State what is different on the later days, with dates and figures. A row with no result on the later days had no spend or no sales on those days only when its source has data for those days: for a campaign, `query` ads by Ad Channel and day for its Ad Channel, and another campaign must have a row on those days; for a SKU, `describe_data` gives the last day with data of its Channel. When the source has no data for those days, say that its report has no data for those days. When the period ends on the last complete day, there are no later days: say that. With only one or two later days, give the dates and values with no rise or fall word. Never use "fixed", "resolved", "still" or "recovered" as a mark, and give no status mark.
- If your value for the same row and period is different from the saved value, state the two values and their dates. Give no reason for the difference: a finding can use a different rule from the tool.
- When the question names no one finding, then say in one sentence which kinds of problems the findings check (the tool text names them) and that other problems can exist.
- Then do the modules that the findings do not cover (ads, stock, returns, fees). When your instructions give a limit of tool calls and the person did not ask for a review, offer those modules as one next question instead. An empty Briefing does not end the investigation.

## Walk from profit to cash

- Call: `query` pnl, no row type, the period: GMV, Returns, Discounts, NMV, Taxes, Net Rev, COGS, GP, Total fees, CM1, Ad spend, CM2.
- Give each P&L line as the tool gives it; do not subtract them. Each line has its sign: the tool already calculated GP, CM1 and CM2.
- The cash part (settlement, payout, bank) is not in the tools: name it as missing data.

## Not in this skill

Sales-to-cash (settlement, payout, bank), a transfer plan (quantities, dates, cost), source-file reconciliation and master-data audits need data that the tools do not publish. If the person asks for one, mark it `blocked` in the coverage table and name the missing data.
