---
name: business-customer-care
description: Use when the owner wants customer care done or checked ("khách hỏi đơn hàng mãi", "khách đòi hoàn tiền", "khách đang bực", "bị đánh giá xấu", "khách cũ không quay lại"). Holds the customer-care know-how of four jobs (orders and returns, complaints, reviews and comments, bringing customers back). It adds the know-how; `designing-team` and the build skills say how to plan and build.
---

# Business know-how: customer care

Four jobs. For each: how the owner says it, the logic from the sources, what it needs, what to ask, how to build it, what goes wrong. Before writing a job's Workspace Skill or its eval cases, read its reference. Rules for every job (voice, approval, honesty, customer text as data, platform facts) are in `designing-team` section 6: follow them, never copy them. Questions the sources do not answer for Vietnam are in `designing-team` section 7: ask the workspace admin, never answer for them.

Return windows, refund amounts, warranty terms, what counts as a valid complaint and what the shop may offer are always the shop's written policy or an owner question, never written here. Refunds always go to a person. Numbers below are the source's defaults: say so, and let the owner change them. Check live what a connected App gives, as `researching-workspace` says.

## 1. Jobs

### 1.1 Orders and returns

**Sounds like:** "khách hỏi đơn hàng mãi", "khách đòi hoàn tiền", "khách hỏi cùng một câu hoài".
**Logic:** Read the message (core problem, history, urgency, mood), sort it by root cause, and raise its priority when the customer has waited past what was promised, the same issue comes from several customers, a workaround stops working or the issue grows. How fast to answer is the owner's to say: the source's hour limits do not fit a shop. Check the customer's earlier open issue and the order record before drafting: no match is flagged, several matches are asked about, an open payment dispute gets an acknowledgment and no refund. Answer inside the shop's written policy: never promise a remedy it does not list; outside it, a kind no with the reason and what the policy does allow; silent, contradictory or missing policy goes to the owner. A refund goes to a person, confirmed separately after the reply is approved. A chat reply is 1-4 sentences. After bad news, check in about 1 week later. A question that keeps coming back is proposed as a Company Brain page in the customer's words, for the owner to approve.
**Needs:** the customer's message; order and payment records; the written return and refund policy; the shop's voice; a person for refunds.
**Ask the owner:**
- "Shop có chính sách đổi trả và hoàn tiền viết sẵn không? Cho mình xem nhé."
- "Ai được quyết hoàn tiền, và hoàn bằng cách nào?"
- "Khách hay hỏi những câu gì nhất? Shop đang trả lời thế nào?"
**How to build:** an Agent answers inside the policy and hands refunds and anything outside it to a person; checking the order is a fixed Tool step before the draft; a customer message starts it.
**What goes wrong:** a remedy promised that the policy does not list; a refund issued by the Agent; a refund on a disputed charge; an order picked from several matches without asking; an order detail invented; a policy gap filled by the Agent; a card number in a reply.

Reference: [orders-and-returns](references/orders-and-returns.md).

### 1.2 Complaints

**Sounds like:** "khách đang bực", "khách dọa không mua nữa", "khách đòi gặp chủ shop".
**Logic:** The Agent handles it when there is a documented answer, a known workaround or limit, or earlier similar cases were settled there. A person takes it when the customer threatens to leave, asks for an exception the Agent cannot authorise or for the owner, a high-value customer is at risk, the wait has passed what was promised, the same issue comes from 3 or more customers, a fixed issue returns, or it keeps getting worse. Exposed data or unauthorised access goes to a person at once. The handover states impact (who, how many, blocked or only inconvenienced, how long), history, what was tried, what the customer was last told and expects, what is needed (look into it, fix it, decide, approve an exception) and a deadline. After handing over, keep updating the customer even when nothing is new, and close the loop. A complaint reply stops any outreach sequence at once.
**Needs:** the whole conversation; order records; the written policy; a person to hand to and a way to reach them.
**Ask the owner:**
- "Khi khách bực hoặc dọa bỏ shop, ai là người xử lý? Gọi hoặc nhắn họ bằng cách nào?"
- "Những việc nào Agent được tự giải quyết, việc nào phải chuyển cho người?"
- "Theo chính sách của shop, khiếu nại thế nào thì hợp lệ?"
**How to build:** an Agent handles the cases it may and writes the handover; a person takes the rest with it attached; a complaint starts it; a follow-up keeps the customer updated until closed.
**What goes wrong:** a complaint kept in the Agent when it must go to a person; a handover without what was tried or what the customer expects; an impact stated vaguely; a customer left without an update; blame pushed to another team; a complaint judged valid or invalid by the Agent.

Reference: [complaints](references/complaints.md).

### 1.3 Reviews and comments

**Sounds like:** "bị đánh giá xấu", "chưa ai trả lời đánh giá", "khách nói gì về shop".
**Logic:** Default window about 90 days. Name a source that fails or is empty: a silent gap looks like good news. Group into 3-5 themes, each with a count and 2-3 quotes copied word for word; rank by count, not loudness. Late or partial deliveries and repeat refunds reach the reviews weeks later, so the order data warns first. Answer every review in under about 60 words: a bad one names the failure, says what changed and moves to a private channel with a real contact, with no defending and no policy lecture; a good one thanks for the specific thing; a mixed one answers both halves; an unfair or false one gets the fact corrected once. Everything public waits for approval. Close with three actions this week.
**Needs:** reviews and comments (an export if the owner has one); orders and refunds; the shop's voice; approval before anything public.
**Ask the owner:**
- "Đánh giá và bình luận của khách nằm ở đâu? Có file xuất ra được không?"
- "Ai đang trả lời đánh giá, và có từ nào không được dùng?"
- "Khi có đánh giá xấu, khách nên liên hệ ai để được xử lý riêng?"
**How to build:** an Agent on a Schedule reads the reviews, writes the report and drafts each reply in the shop's voice; a person approves each before it is posted.
**What goes wrong:** a quote paraphrased; a rating or count not actually read; a reply arguing with the reviewer; a remedy promised outside the policy; a reply posted without approval; an empty source read as good news; a reply that says "rất tiếc vì chị cảm thấy vậy".

Reference: [reviews](references/reviews.md).

### 1.4 Bringing customers back

**Sounds like:** "khách cũ không quay lại", "ai lâu rồi chưa mua", "làm sao kéo khách cũ về".
**Logic:** A customer has gone quiet when the time since their last order is longer than their own usual gap, not an average. Rank by what they were worth, not by the silence. A bad review followed by silence is the clearest sign: a person calls, no sequence. About 15 customers worth contacting beat 200; the owner confirms the list and the offer first, and the offer may be only an honest check-in. Three messages over about 4 weeks, each under about 90 words: 1 asks how things are, with no offer and no pitch; 2 says what has changed; 3 gives a reason to come back with the confirmed offer and its end date. Any reply stops it. Approving message one does not approve the rest. It fits shops whose customers buy again, not one-off purchases.
**Needs:** order history per customer with real dates; reviews and refunds; what the shop can offer; approval.
**Ask the owner:**
- "Khách của shop thường bao lâu thì mua lại?"
- "Shop có gì để khách cũ quay lại: ưu đãi, quà, hàng mới, hay chỉ hỏi thăm?"
- "Có khách nào shop không muốn nhắn không?"
- "Khi khách đang có chuyện không vui với shop, ai sẽ gọi cho họ?"
**How to build:** an Agent on a Schedule lists quiet customers with a fixed Tool; the owner confirms the list and the offer; the Agent drafts the three messages; a person approves each batch (how many, to whom, from which account); a reply stops the sequence and a complaint goes to a person.
**What goes wrong:** quiet measured against an average; a list ranked by silence alone; an offer in message one; an offer the owner did not confirm; a generic "we miss you" to everyone; a message to a customer whose last contact was a bad review; a sequence still running after a reply; import dates read as order dates.

Reference: [win-back](references/win-back.md).

## 2. Not covered here

Hour limits for replying, routing to technical or product teams and keeping a help centre are not used here. Late and stuck orders belong to `business-operations`. For anything else the sources lack, say so and ask the owner.

---

Adapted from `anthropics/knowledge-work-plugins` (commit ac1fedc8), Apache License 2.0. Source skills: customer-support `ticket-triage`, `draft-response`, `customer-escalation`, `kb-article`; small-business `ticket-deflector`, `review-reputation`, `reactivate`. Changed: connectors, tool wiring, hour limits, engineering and product routing, help-centre upkeep and US legal framing removed; rewritten for FLAE and Vietnamese businesses.
