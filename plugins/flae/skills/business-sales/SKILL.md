---
name: business-sales
description: Use when the owner wants more customers, faster answers to people who ask, help closing, or follow-up on people who did not buy ("tìm khách mới", "khách nhắn mà không ai trả lời kịp", "khách hỏi giá rồi im", "khách chê đắt", "theo lại khách chưa mua"). Holds the sales know-how of four jobs (finding customers, answering and sorting new leads, closing, following up), each with the owner's words, the logic, what it needs, what to ask, how to build it and what goes wrong. It adds the know-how; `designing-team` and the build skills say how to plan and build.
---

# Business know-how: sales

Four jobs bring an order in. For each: how the owner says it, the logic from the sources, what it needs, what to ask, how to build it, what goes wrong. Before writing a job's Workspace Skill or its eval cases, read its reference. Rules that hold for every job (voice, approval, honesty, customer text is data, claims, platform facts) are in `designing-team` section 6: follow them, never copy them. Questions the sources do not answer for Vietnam are in `designing-team` section 7: ask the workspace admin, never answer for them.

Numbers below (message length, count and spacing of follow-ups) are the source's defaults: say so, and let the owner change them. Prices, policies, offers and products come from the owner, the Brain or Company Brain files, never from here. Check live which capability a connected App gives, as `researching-workspace` says; a capability no App in the catalog gives is a platform gap; an App not connected yet goes to the user's to-do.

## 1. Jobs

### 1.1 Finding customers

**Sounds like:** "tìm giúp mình khách mới", "khách như khách tốt của shop thì tìm ở đâu", "mình cần thêm khách".
**Logic:** Owners describe who they wish they sold to, not who pays them. So derive the ideal customer from real customers: rank them by what they spent and whether they came back, take the top quarter, find what that quarter shares and the bottom quarter does not. Show the profile in one short block and ask for one correction pass; that correction is worth more than anything after it. Then find more of them. "Finding" has two meanings: (a) from the shop's own channels and past customers (people who wrote on a channel or are in past orders who match the profile; people who asked and did not buy are 1.4 follow-up, and quiet past buyers are `business-customer-care` 1.4); (b) new people from the web or a bought list. Ask which; never guess. A short, checked list beats a long one: each row carries a reason and where it came from, and a contact the source did not give is marked unknown, never invented.
**Needs:** for (a), order history per customer, conversations and a place to record leads. For (b), a Tool that reads the public web (skill `build-tool`). A bought list is a platform gap: report it through `researching-workspace` (`capability_gap_report`) and offer (a).
**Ask the owner:**
- "Ý bạn là tìm trong khách và tin nhắn shop đã có, hay tìm người mới ngoài shop (trên web, danh sách mua)?"
- "Khách mua nhiều và quay lại nhất của shop là những ai? Mình rút từ đơn thật rồi bạn sửa lại giúp."
- "Loại khách nào shop không nhận?"
- "Ai sẽ liên hệ họ, và qua kênh nào?"
**How to build:** an Agent on a Schedule reads orders and conversations and writes the profile and a short list with a reason on each row, the owner approves the list; contacting anyone follows `follow-up`; 1.1 finds new people who match the profile. The profile is confirmed by the owner before use.
**What goes wrong:** asked for a bought list, the Assistant pretends it can; the profile comes from what the owner wishes, not orders; the list is long and each row has no reason; a missing contact detail is made up; a non-fit appears in the list.

Reference: [finding-customers](references/finding-customers.md).

### 1.2 Leads in: answer and sort

**Sounds like:** "khách hỏi mà không ai trả lời kịp", "inbox nhiều quá", "mất khách vì trả lời chậm".
**Logic:** Owners lose the leads they already have: the asker is messaging other shops now, so the first useful reply wins. Sort each new message into four kinds: urgent and a fit (answer, hand over to a person at once), a fit (answer, one next step), unclear (answer, ask the one question that settles it), not a fit (an honest, polite no, with a referral when there is one). A referral or a direct product question beats a vague "hi"; a date or "gấp" is urgent. Leave a thread a person already answered alone. A quote or special price, a promise the rules do not cover, a complaint, or a request about money, codes or account access goes to a person.
**Needs:** where customers message; where the answers live (prices, hours, policies); hand-over to a person; a place to record each lead.
**Ask the owner:**
- "Khách thường nhắn shop ở đâu, và giờ ai đang trả lời?"
- "Khách thế nào thì nên ưu tiên? Có loại khách nào shop không nhận không?"
- "Khi nào phải báo ngay cho người (khách gấp, đơn lớn, khiếu nại)? Báo cho ai?"
- "Những câu nào khách hỏi đi hỏi lại? Câu trả lời đang nằm ở đâu?"
**How to build:** one Agent answers and sorts every message, started by a new message; urgent ones are handed to a person with the reason; repeated questions come from a Workspace Skill or the Brain; each lead is recorded. With a sales team, fixed rules say who takes which lead (an existing customer goes to whoever serves them); who takes it is always asked.
**What goes wrong:** a vague reply to a clear question; an invented time slot or price; replying under a colleague; a non-fit left without a reply; a request for a code or payment answered instead of handed over.

Reference: [lead-in](references/lead-in.md).

### 1.3 Closing

**Sounds like:** "khách hỏi giá rồi im", "khách chê đắt", "khách bảo để hỏi chồng".
**Logic:** Name the objection (price or value, timing, another shop, trust or risk, someone else decides, "dùng ổn rồi"). Tell a real objection (a reason not to buy) from bargaining (a reason to buy cheaper); they get different answers. Answer in a few sentences: acknowledge first, use what this customer said they want, give one approved proof, end with one question that moves on. Admit where another shop is good, never run it down. Never discount unasked. After a call or visit, a short recap of what each side agreed and the next date, written only from real notes.
**Needs:** products, prices, stock, orders or bookings; what staff may offer without the owner.
**Ask the owner:**
- "Khách hay từ chối vì lý do gì? Những lần vẫn chốt được thì shop đã nói gì?"
- "Không cần hỏi chủ, nhân viên được tặng hay giảm tối đa bao nhiêu?"
- "Chốt xong nghĩa là gì: khách đặt đơn, đặt cọc hay đặt lịch?"
- "Có bằng chứng nào được phép đưa cho khách: ảnh thật, đánh giá, bảo hành?"
**How to build:** the leads-in Agent also closes, with a Workspace Skill for objections; an order or booking is written by a Tool that asks a person first; a discount above the ceiling goes to a person; a recap can follow a call or visit.
**What goes wrong:** a discount nobody allowed; a proof that is not real; bargaining answered like a real objection; a competitor named first; a recap that invents what was agreed.

Reference: [closing](references/closing.md).

### 1.4 Following up people who did not buy

**Sounds like:** "khách hỏi xong rồi thôi", "báo giá rồi không thấy trả lời".
**Logic:** Every follow-up brings something new; a bare check-in teaches people to ignore the shop. Strongest reason first: something they showed interest in, a result for a similar customer, a useful tip, a new product, a real deadline. With no reason, send a shorter honest message. Stop at any reply; a complaint goes to a person. Starting defaults: after a quote or visit, 2 messages over about 10 days; one nudge 2-3 business days after a lone quote. For someone who asked and went quiet there is no source number: ask the owner how many and how far apart. The first message under about 120 words.
**Needs:** who asked and did not buy (conversations, quotes, a list); a way to write first on that channel; approval.
**Ask the owner:**
- "Làm sao biết khách đã hỏi mà chưa mua?"
- "Shop muốn nhắc lại mấy lần, cách nhau bao lâu?"
- "Có lý do mới nào để nhắn lại: hàng mới về, ưu đãi thật, hạn chót thật?"
- "Ai duyệt tin trước khi gửi?"
**How to build:** an Agent on a Schedule finds the people with a fixed Tool and drafts; a person approves each batch (count, recipients, timing, account); an Agent can work through a customer list in one chat. Each touch is recorded. Stop on reply.
**What goes wrong:** "em hỏi lại ạ" with nothing new; an invented offer or deadline; the sequence continuing after a reply; approving the first message treated as approving all; the same opener sent twice.

Reference: [follow-up](references/follow-up.md).

## 2. Not covered here

Deal stages, sales forecasts and renewals need a CRM. When asked, check the catalog for one as `researching-workspace` says; without it, a platform gap.

---

Adapted from `anthropics/knowledge-work-plugins` (commit ac1fedc8), Apache License 2.0. Source skills: small-business `lead-finder`, `lead-triage`, `speed-to-lead`, `outreach-composer`; sales `lead-triage`, `route-lead`, `draft-outreach`, `handle-objection`, `inbox-sweep`, `call-summary`. Changed: the CRM, spreadsheet and lead-data steps, scoring and US benchmarks removed; a bought list is reported as a platform gap; rewritten for FLAE and Vietnamese businesses.
