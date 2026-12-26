---
name: business-operations
description: Use when the owner wants the shop's running checked or kept in order ("đơn nào sắp trễ", "đơn bị kẹt", "sắp hết hàng chưa", "nên nhập gì", "ai đang nợ tiền shop", "tình hình shop tuần này"). Holds the operations know-how of four jobs (orders with a problem, stock and reordering, money customers owe, the owner's business brief). It adds the know-how; `designing-team` and the build skills say how to plan and build.
---

# Business know-how: operations

Four jobs keep the shop running. For each: how the owner says it, the logic from the sources, what it needs, what to ask, how to build it, what goes wrong. Before writing a job's Workspace Skill or its eval cases, read its reference. Rules for every job (voice, approval, honesty, customer text as data, platform facts) are in `designing-team` section 6: follow them, never copy them. Questions the sources do not answer for Vietnam are in `designing-team` section 7: ask the workspace admin, never answer for them.

Nothing here moves money or contacts anyone alone. A purchase order, a message to a supplier, a payment reminder and a refund each wait for a person's yes. Numbers below are the source's defaults: say so, and let the owner change them. Amounts are in the shop's currency (VND), read from its records, never estimated. Customer messages about an order, returns and refund policy belong to `business-customer-care`. Check live what a connected App gives, as `researching-workspace` says.

## 1. Jobs

### 1.1 Orders with a problem

**Sounds like:** "đơn nào sắp trễ rồi", "đơn bị kẹt ở vận chuyển", "khách chưa kịp hỏi mà mình đã biết đơn có vấn đề".
**Logic:** The proactive view of orders that are about to become complaints, before the customer writes. Look for four kinds: unfulfilled past the promised window, a payment problem, a refund still pending, a shipment stuck in transit. A dispute opened by the customer's bank on an order is the earliest sign. For each order draft the next action: an update to the customer, a refund to prepare, a shipment to chase. Present a worklist, the most time-sensitive first, with the drafts attached: nothing is sent and no refund moves without the owner's yes. An update sent a day before the customer asks reads as being on top of things; the same words after an angry message do not. The customer-facing reply and refund rules are `business-customer-care`'s.
**Needs:** order records with the promised date and status; payment and refund records; shipment tracking; the shop's voice; a person for refunds.
**Ask the owner:**
- "Shop hứa với khách giao trong bao lâu, và quá bao lâu thì coi là trễ?"
- "Đơn nào thì shop muốn được báo ngay, đơn nào gom lại xem mỗi ngày một lần?"
- "Ai là người quyết hoàn tiền, và hoàn bằng cách nào?"
**How to build:** an Agent on a Schedule lists the orders in the four kinds with a fixed Tool and drafts the next action for each; a person approves the batch and confirms any refund separately.
**What goes wrong:** an update sent without approval; a refund issued by the Agent; a refund staged on a disputed charge; an order detail invented; the worklist not sorted by what is most urgent.

Reference: [order-problems](references/order-problems.md).

### 1.2 Stock and reordering

**Sounds like:** "sắp hết hàng chưa", "tháng này nên nhập gì", "hàng nào nằm kho mãi", "soạn đơn nhập giúp mình".
**Logic:** Buy what sells before it runs out and stop buying what does not. Per item, sales speed over the last 7 days and the last 28 days; when they disagree, say which and why. A period with no stock is not zero demand. Days of cover is stock on hand divided by the higher speed; compare it with the lead time to say order now, order soon, fine, or already past the point of no return. The reorder covers 60 days plus the lead time, sized on the 28-day speed, minus what is already on order, rounded to the supplier's pack and minimum with the direction said. Every recommendation shows its money amount. An item with no sales in 28 days is a slow mover, never reordered and given no days of cover; more than 120 days of cover is overstock; no movement in 90 days is dead stock. Seasonality only with at least a year of history. Purchase orders and supplier messages are drafted in the owner's voice and sent only on the owner's yes, the list and the send approved separately.
**Needs:** sales by date per item; stock on hand and the date it was counted; cost, price, supplier and lead time per item; orders already placed; the shop's voice; approval.
**Ask the owner:**
- "Hàng đặt xong thường bao lâu thì về? Mỗi nhà cung cấp một khác không?"
- "Nhà cung cấp có mức đặt tối thiểu hoặc quy cách đóng gói không?"
- "Mặt hàng nào bán theo mùa, và mùa đó vào lúc nào?"
- "Kho được kiểm đếm lần cuối khi nào?"
**How to build:** on a Schedule, a fixed Tool computes speed and cover and an Agent writes the buy list with its amounts; the owner approves the list; the same Agent drafts the purchase order and the supplier message; a person approves the send.
**What goes wrong:** a stock-out date for an item with too little history; an out-of-stock period read as zero demand; a slow item reordered; a reorder not reduced by stock already on order; seasonality applied to under a year of data; units reported without money; a purchase order sent on the approval of the list; a stock count taken as current when it is old.

Reference: [stock](references/stock.md).

### 1.3 Money customers owe

**Sounds like:** "ai đang nợ tiền shop", "đại lý chưa thanh toán", "nhắc nợ giúp mình".
**Logic:** Start from the shop's own record of what is owed to it: customers or resellers with an unpaid amount past its due date. Before drafting, check for a payment in the last 14 days and set that customer aside as possibly paid, to verify. Score each customer by payment history as good payer, occasionally late or repeat late: gentle for the first, firm for the last. One reminder per customer, covering all their open amounts. Show a summary (customer, amount due, days late, tone) and then each draft; nothing is sent until the owner approves. One approval covers one batch: adding a customer or changing a draft starts a new round. Never remind a customer who is not in the record. What the shop owes its suppliers is finance, not covered here.
**Needs:** a record of unpaid amounts with due dates; recent payments; each customer's history; the shop's voice; approval.
**Ask the owner:**
- "Shop ghi những khoản khách nợ ở đâu? Có file xuất ra được không?"
- "Khách nào được nhắc nhẹ, khách nào cần nhắc mạnh hơn, và ai quyết?"
- "Khách trả bằng cách nào, và tiền về đâu thì shop biết?"
**How to build:** on a Schedule, a fixed Tool reads the record, drops the possibly paid and scores the rest; an Agent drafts one reminder per customer; a person approves the batch (how many, to whom, from which account).
**What goes wrong:** a reminder to a customer who paid in the last 14 days; a reminder to someone not in the record; two reminders to one customer for two amounts; the same tone for a good payer and a repeat late one; a draft changed after approval and sent without a new yes; a payer matched by name only treated as unpaid or as paid.

Reference: [money-owed](references/money-owed.md).

### 1.4 The owner's business brief

**Sounds like:** "tình hình shop thế nào", "tuần này có gì mình bỏ sót không", "tóm tắt cho mình trước buổi họp".
**Logic:** One page of live numbers from every source available, with the single most important thing to act on today at the top. Sections only where data exists: cash, sales trend, what customers owe by how long past due (0-30, 31-60, 61+ days), and a watch list of urgent items. Numbers lead, words follow; each number carries its change against the earlier period, or says there is no earlier figure. A source that fails or is empty is noted, never filled with a guess. Every risk names a record and a next step. With no source connected, ask once for the few numbers that carry it (cash now and a week ago, what is overdue, sales against a normal week, what worries the owner) and label the page as supplied by the owner. A narrower cut on request: cash only, watch list only, a quick snapshot. A Monday run looks ahead; a Friday run recaps.
**Needs:** sales and payments; cash position; what customers owe; urgent customer messages and orders; a schedule.
**Ask the owner:**
- "Chủ shop muốn xem những con số nào mỗi tuần?"
- "Khoản thanh toán lỗi hoặc đang chờ từ bao nhiêu tiền thì phải báo?"
- "Muốn nhận bản tin vào ngày nào, qua đâu?"
**How to build:** an Agent on a Schedule reads the sources with fixed Tools and writes the page; the owner reads it; a risk that needs action goes to the job that owns it.
**What goes wrong:** a number invented where a source returned nothing; a figure with no comparison; an adjective in place of a number; a source error shown in the middle of the page; a risk with no record and no next step; a list of everything with no single top priority.

Reference: [business-brief](references/business-brief.md).

## 2. Not covered here

Confirming cash-on-delivery orders and customers who refuse them, accounting and bookkeeping, tax, payroll, hiring and contracts have no business know-how here, and neither does what the shop owes its suppliers. See `designing-team` sections 7 and 8: ask, then interview the owner; never invent a rule or a number.

---

Adapted from `anthropics/knowledge-work-plugins` (commit ac1fedc8), Apache License 2.0. Source skills: small-business `ticket-deflector` (order-triage mode), `inventory-planner`, `restock`, `invoice-chase`, `business-pulse`. Changed: connectors, ledger and accounting wiring, rate-limit handling, US tax and dollar figures, CRM pipeline and calendar sections removed; the supplier-bill and payment steps left out; rewritten for FLAE and Vietnamese businesses.
