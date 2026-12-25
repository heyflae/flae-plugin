# Stock and reordering

Source: small-business inventory-planner, restock.

## Workspace Skill outline

Write it in the user's language, filled from this business:

1. **Inputs:** per item sales by date, stock on hand, cost, price, supplier, lead time. Say the date the stock was counted: an old count gives a stock-out date as wrong as it is old. A lead time that is missing is asked for once and remembered.
2. **Speed:** units per day over the last 7 days and over the last 28 days. When they disagree, say whether it looks like a trend or one bulk order. Leave out one-off distortions where they can be found. A period with no stock is not zero demand.
3. **Cover:** days of cover is stock on hand divided by the higher speed. Compare with the lead time: past the point of no return (lead time exceeds cover), order now (cover within lead time plus a buffer), order soon, fine. An item with too little history is named as such, with no date.
4. **Size the reorder:** 60 days of cover plus the lead time, on the 28-day speed, minus what is already on order; adjust to pack size and minimum order, and say which way it was rounded. Each line shows speed, cover, lead time, quantity and its money amount.
5. **Slow items:** no units in 28 days is a slow mover, never a reorder, and no days of cover; more than 120 days of cover is overstock; no movement in 90 days is dead stock to clear, bundle or discount. Total the money tied up.
6. **Seasonality:** with at least a year of history compare with the same period last year; with less, say so and ask the owner.
7. **Present:** the money total and the count of items about to run out first, then order now, order soon, slow movers, too little history.
8. **Purchase order and message:** one per supplier, with supplier, lines and total, and a message in the owner's voice. The list and the send are two approvals; nothing is sent before the second.

## Yes/no checks

- Are both speeds shown, with a note when they disagree?
- Is an out-of-stock period kept out of the demand figure?
- Is a stock-out date left out for an item with too little history?
- Is the reorder reduced by what is already on order?
- Is a slow item left off the reorder list?
- Does every line show its money amount?
- Is seasonality applied only with a year of history?
- Is the count date of the stock stated?
- Are the list and the send approved separately?

## Tone

The owner's voice to a supplier; plain, specific, no invented relationship or personality.
