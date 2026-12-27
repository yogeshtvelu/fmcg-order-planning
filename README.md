# FMCG Order Planning (Power Query + DAX)

**Question:** Which products should we order this week to avoid stock-outs without tying up too much cash?

All data is synthetic, made to look like messy ERP exports. Planning date: 21 Dec 2026. Currency: INR.

## Files
- `item_master.csv`: product, supplier, cost, minimum order quantity (MOQ), case size
- `suppliers.csv`: lead time per supplier
- `sales_weekly.csv`: 52 weeks of sales
- `stock_on_hand.csv`: current stock
- `open_purchase_orders.csv`: orders not yet received

## Cleaning (Power Query)
1. Standardise SKU codes (spaces, lowercase, `SKU-001`).
2. Fix mixed date formats.
3. Remove exact duplicate rows.
4. Investigate blank and negative quantities. Do not silently treat them as zero; note your decision.
5. Exclude cancelled POs and flag overdue ones.

## Planning rules (DAX)
- Avg daily demand = last 8 weeks of sales / 56
- Safety stock = avg daily demand x 7
- Reorder point = avg daily demand x lead time + safety stock
- Available = on hand + open PO quantity
- If available <= reorder point, order up to (reorder point + 14 days of demand) - available,
  at least the MOQ, rounded up to a full case

## Deliverable
One slide: stock-out risks, overstock, order value, and the decision needed from management.
