# FMCG Order Planning (Power BI: Power Query + DAX)

**Question:** Which products should we order now to avoid stock-outs without tying up too much cash?

Synthetic ERP-style data. Stock position as of 21 December 2026.

## Result
- 15 products to order now (about ₹6.95 lakh)
- 6 overstocked, 7 OK, 2 need a stock count
- Most urgent: Coffee, Tea, Chocolate (under 3 days of stock)

![Order table](order_table.png)

## Data model
![Model](model.png)

## Cleaning (Power Query)
- Standardised SKU codes and purchase order status
- Removed duplicates and cancelled purchase orders
- Treated negative sales as sign errors and left blank values blank
- Flagged overdue purchase orders

## Planning rules (DAX)
- Daily demand = average weekly sales (last 8 weeks) / 7
- Reorder point = daily demand x (lead time + 7)
- Order quantity = up to reorder point + 14 days, at least MOQ, in full cases
- Overstock = more than 45 days of cover

## Limitation
Overdue orders are still counted as available stock, so follow them up with suppliers.

Management summary: [management_slide.pdf](management_slide.pdf)
