# One finding, actions for each team

The output is a proposed plan. It is not permission to pause ads, order stock, move stock or pay money, and this skill does none of these.

## Rules

- One finding for one problem. Attach the actions of each team to it. Do not write one alert for each team.
- One shared impact for the finding. Do not give the full amount to Marketing, then to Operations, then to Finance.
- Owner is a role: Marketing, Operations and Supply Chain, or Finance. Do not write the name of a person.
- A team with no real action gets no line.
- Write the actions in dependency order: the check first, then the action that it releases. Example: confirm that the product is out of stock, then stop its ads; replenish; start the ads again when the stock is available.
- Each action has: owner role, the exact SKU, Channel or campaign, the step, what it depends on, and the figure to read again after the step.
- State of an action: `proposed`, or `blocked on evidence` with the evidence that is missing. Never write that an action is approved, in progress or complete: the tools do not show that.
- Give no date, no time word and no quantity that a tool result does not give. Forbidden forms: "about 1,000 units", "today", "this week", "in the next month". Write the tool figure in their place, for example DoH, Inbound or Sell-through of the row ("DoH 9 days, Inbound 0"). Give no order quantity, transfer quantity or funding amount: the tools do not give lead times, supplier terms or payment dates.

## Table of cases

Use the row of the case, with its words. Rows without a mark have the same words as the DataSay Briefing, thus an investigation and the Briefing give the same action for the same case. Rows with (+) are not in the Briefing.

| Case                                                                                              | Marketing                                                               | Operations and Supply Chain                                                         | Finance                                                                  |
| ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Product economics (GP below 0)                                                                    | Review the price and the promotions                                     | Review the pack size and the product cost                                           | Check the costs and the commercial terms                                 |
| Fees (GP 0 or more, CM1 below 0)                                                                  |                                                                         | Check the dimensions, the weight and the fulfilment method                          | Reconcile the charges and the credits                                    |
| Loses after ads                                                                                   | Review the bids, the targets and the product mix                        |                                                                                     |                                                                          |
| Loses after ads, with too much stock                                                              | Clear the stock: plan a clearance and stop the ads that do not pay back |                                                                                     |                                                                          |
| Loses after ads, with low stock                                                                   | Stop the ads until the stock arrives                                    | Replenish the product                                                               |                                                                          |
| Sold fewer units                                                                                  | Check the listing, the traffic and the conversion                       | Check that the product is available                                                 |                                                                          |
| Sold fewer units, conversion fell (Amazon)                                                        | Check the listing: the price, the reviews and the offer                 |                                                                                     |                                                                          |
| Sold fewer units, visits fell (Amazon)                                                            | Check the traffic: the ads and the search rank                          |                                                                                     |                                                                          |
| Out of stock                                                                                      | Stop the ads until the stock arrives                                    | Replenish the product                                                               | (+) Plan the money for the purchase                                      |
| Running out (Status Low)                                                                          | Lower the ad spend until the stock arrives                              | Replenish the product                                                               | (+) Plan the money for the purchase                                      |
| Running out, empty warehouse (the Channel has stock)                                              |                                                                         | Send stock to these warehouses                                                      |                                                                          |
| (+) Empty or Low warehouse, and Overstock of the same SKU in a different warehouse of the Channel |                                                                         | Check if the stock of <warehouse with Overstock> can go to <empty or Low warehouse> |                                                                          |
| Sold nothing, but has cost (Units 0, CM2 below 0)                                                 |                                                                         |                                                                                     | Reconcile the charges and the refunds                                    |
| Too much stock that almost does not sell                                                          | Plan a clearance                                                        |                                                                                     | (+) Compare the cost of the discount with the Overstock value of the row |
| Too much stock that sells                                                                         |                                                                         | Order less                                                                          |                                                                          |
| High returns                                                                                      | Check the listing against the product                                   | Check the packing and the product quality                                           | Reconcile the refunds                                                    |
| (+) Weak campaign (spend with low or zero Ad Sales)                                               | Review the campaign: its aim, its targets and its budget                |                                                                                     |                                                                          |

## Before a replenish action

- Read Inbound of the SKU on that Channel in a stock result. If Inbound is above 0, state the inbound units and give no "Replenish the product" line and no Finance line for the purchase. The other lines of the case stay.
- For an empty warehouse, read Inbound of that warehouse row. If Inbound is above 0, state the inbound units and give no "Send stock to these warehouses" line.
- An empty warehouse of a SKU that has stock on the Channel gets no ads line: the Channel can still sell the SKU. Name the warehouses in the Operations line.
- A SKU on a Channel (or in a warehouse) with no Status never had stock there. It is not "Out of stock": give it no stock case.

## Before an action that stops or cuts ads

- Confirm the stock Status of the SKU on that Channel (the Channel row, not a warehouse row) in a stock result, with its report date.
- The tools do not show which campaign advertises which SKU. Write "the ads on this product", not the name of a campaign, unless the campaign name itself names the product; then say that the match is by name.
- A campaign that advertises several products is not stopped for one product: say that Marketing must check the products of the campaign.

## After the actions

Name the figures to read again: CM2 of the row, its stock Status, and for an ads action also the Units of the row (lower ad spend can occur with lower sales in the same period). In the answer, write them once, after the team actions, as "Check again after the next reports: <figures> of <row>". Do not write "Read again".
