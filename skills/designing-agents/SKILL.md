---
name: designing-agents
description: Use before creating or reworking a FLAE Agent or Workforce, and whenever the user asks how to split the work ("nên dùng một Agent hay Workforce?", "dựng cho mình một đội AI", "Agent này làm nhiều việc quá, hay trả lời sai"). Decides between a Tool alone, one Agent and a Workforce from the work itself, says how many Agents and what each one receives and returns, picks the shape of the Workforce, and tells the user the choice and its reason in plain words. The build skills say how to make each piece.
---

# Designing Agents and Workforces

The shape is a choice with a reason, and the user hears the reason. Start from one Agent. More Agents cost more Credits, lose information between them and are harder to fix.

The user knows their work, not FLAE: never ask them to pick between an Agent and a Workforce. Ask about the work instead: what must always happen, what goes wrong when a result is wrong, where the information is.

## 1. Split the request into jobs

- **A question asked once** ("hôm nay đơn nào trễ?") is answered now (skill `answering-with-data`). Build only what will run again, or what goes over many items: that is a list (section 3), also when it runs once.
- **Jobs for different people, with a different start, or with data one side must not see are separate designs.** Answering customers and showing staff the profit of an order are two Agents, not one Agent and not a Workforce: an Agent that talks to customers never gets a Tool that reads cost, profit, salaries or other customers. Take each job through this skill on its own; skill `designing-team` says which to build first.
- **Jobs on the same customer channel share one Agent**: a Page has one answerer. **An Agent that already does this kind of work for the same people gets the new Tool or Workspace Skill.** Do not create a second one beside it.

## 2. Describe the work and what starts it

Before you name any Agent, list the steps in your notes. For each: does it need judgment, or is it always done the same way; what it reads and what it produces; which earlier step it waits for; what happens when it is wrong, and what it could be checked against.

**Work the user will run again must run without you.** When a step needs judgment (choosing, reading pages, writing a report), an Agent in the design does it, not this chat and not a Tool. Find its start here (the guide's Automations page wins where it differs). Ask the user for an answer that is missing and would change the shape.

| What starts the work | What it runs |
|---|---|
| A person asks in chat | One Agent. Its chat takes text, not files: a PDF or a photo cannot be given to it (an Excel file becomes a list). For work on documents the user pastes the text or adds the file to the Company Brain; say so before you design. The user can start a Workforce themselves too, one run at a time: they tell the Assistant ("chạy cho mã hàng này") and it gives the Workforce a small task (skill `planning-big-task`). So "mình tự bấm chạy" never rules out a Workforce |
| A customer writes on Messenger | One Agent; it takes no Workforce. It can hand the chat to a person, not to another Agent: say so when the user asks for that |
| A customer writes to the Zalo OA | An App event: a Workforce of one Agent, then a Tool that sends its answer. The run sees only that message, unless a Tool reads the earlier ones |
| An event in Haravan or Zalo, or a form or other system (Webhook) | An App event or a Webhook starts a Workforce, never an Agent by itself. This is a rule of the platform, not a reason for more Agents: it holds one Tool, or one Agent for the step that needs judgment, unless section 4 asks for more. It can also add a customer to a running list of messages or calls. The user creates a Webhook Automation themselves: give them the steps |
| A clock: daily, weekly, monthly (day 1 to 28) or once | A Schedule gives its work to one Agent just as well as to a Workforce, so "mỗi sáng" is no reason for a Workforce. It cannot start a list or a calling Agent |
| A CSV or Excel file that the user attaches in chat | One Agent or Workforce, run once per row. A calling Agent works only this way |

**Nothing else starts work**: not a comment under a post, an email that arrives or a chat app that is not listed, nothing more often than once a day, no timer on one customer. When the request needs one of these, tell the user so first, then offer the nearest thing that works.
- **"3 ngày sau", "trước hẹn một ngày", "sắp hết hàng", "sắp đến hạn"** work: a daily Schedule with a Tool that finds what is due today. A system must record the date or the number, and what was already handled gets a mark there, because a run remembers nothing of the last one. If nothing records it yet, the job that hears it writes it down first: build that one first.
- **Say where the result goes and who reads it.** A Workforce sends nothing by itself and a scheduled Agent answers in the chat of the person who set it up; for anybody else the last step is a Tool that sends it. Zalo and Messenger limit messages to a customer who has not written lately: check the App's page.

## 3. Does it need an Agent at all?

- **Fixed steps, fixed text, no judgment** (turn each new booking into a calendar entry): no Agent to fill in a template. Steps that always run together are one Tool. What starts it decides what holds it: an App event, a Webhook or a Schedule needs a Workforce around the Tool, and that needs no reason from section 4; when a person starts it, the Tool goes to the Agent that person works with. Put steps apart on the canvas only when an approval, a Condition or an Agent stands between them.
- **The same work over a list** (a description for each of 300 products, a score for each of 200 CVs): one Agent that does one row, run over the list (skill `planning-big-task`). The row is the thing that needs an answer: the client who looks for a flat, not each flat. Never an Agent per part of the list, and never a loop on the canvas. A list of phone calls needs one calling Agent; a Workforce only when more steps follow each call.
- **One answer from many records** (a forecast, a monthly total): a Tool counts and adds; an Agent reads the result only when somebody must interpret it. An Agent does not page through records or do the sums, and it is not a list.

## 4. One Agent, unless one of these holds

**Write the answer to all four in your notes, one line each, before you choose**, with the user's words that decide it. Choose a Workforce when at least one holds:

1. **Order that must not depend on judgment.** Something must always run after an Agent's step, a Condition or an approval in the middle of the chain ("hồ sơ được duyệt là luôn tạo hợp đồng, rồi trưởng phòng duyệt lần nữa mới gửi khách"). An Agent can forget a step; the canvas cannot. Put Tools on the canvas for these steps, not Agents. A chain with nothing standing between its steps is one Tool with one approval, and one Agent can hold it, also on Messenger.
2. **Independent parts.** Two or more parts read different sources, need nothing from each other, and are each long enough (many searches, many pages) that running them side by side matters.
3. **A costly mistake that can be checked.** The user says that a wrong result costs them money, a fine or a customer, and there is a source or a written rule to check it against. The checker is another Agent: it gets the result and the sources, not the writer's reasoning, and it opens each source. It may also write the final result. An Agent checking its own work repeats its own mistake, and a link beside each figure, or a rule in its instructions, does not check it. This is not for a live reply to a customer: there, one Agent looks the fact up with a Tool each time. It is also not for figures that a Tool reads from the user's own system while a person decides before anything changes. And when the job is itself a check of something that exists (invoices against purchase orders, a contract against the rules), one Agent is that checker: a Tool compares exact figures, and a person decides on what does not match.
4. **An overloaded Agent.** It mixes up similar Tools, or its rules conflict between kinds of request, and clearer names, descriptions and instructions, or moving know-how into Workspace Skills, did not fix it. For an Agent that does not exist yet, this needs rules that clearly conflict, or more than the 20 Tools an Agent can have.

**These are not reasons:**
- The user says "đội", "team" or "nhiều Agent". It is a way to say "help me with this".
- One Agent per job title (researcher, writer, editor), or per kind of question.
- Steps that follow each other in the same work. Reading a brief, drafting a quote and polishing it need the same facts and the same voice: splitting them loses both.
- "A person must approve." An Agent's write Tools already ask a person: "soạn báo giá, mình duyệt rồi gửi" is one Agent whose sending Tool waits for the yes. Approval points to a Workforce only when reason 1 holds.
- It looks more complete, or may grow later.

When the user, having heard why, insists on a Workforce for a simple job, say once what it costs them (more Credits, more to maintain), then build what they ask.

## 5. How many, and split where

- **Cut where little has to pass across.** Two parts that need the same facts found along the way are one Agent; sharing only the user's request or an input file (the same customer, the same tender) does not make them one.
- **Use the fewest Agents that satisfy the reasons.** Each one beyond the first names the reason that needs it. A step with no judgment is a Tool on the canvas, not an Agent.
- **One Agent writes the final result.** The others read and report to it.
- **Four lines per Agent**, in the `summary` of its task and in its instructions:
  - *Receives:* right after Start or another Agent, the conversation so far: the request and the replies of the Agents before it. After a Join or a Tool, only that step's result and the inputs mapped into it; after a Condition, only the mapped inputs.
  - *Returns:* the exact fields, with the source of each fact. The next step reads only this text.
  - *Uses:* its sources and Tools.
  - *Stops when:* enough is found, or a limit is reached; then it returns what it has and says what is missing.
- **An Agent after a Join, a Tool or a Condition is not in that conversation:** only the step right after it gets its result. When a later Agent needs it too, map its `text` into a variable that Agent declares and its instructions use.

Then read [the four patterns](references/patterns.md) and pick the simplest one that fits: Sequence; Parallel, then Join; Check; Manager. They combine.

## 6. Limits that change the design

- **One turn of a Workforce stops with an error after 10 minutes**, all branches together, and no setting changes it. A resume after a person's approval gets a new 10 minutes. Add up the longest path. Long independent parts run in parallel, each run covers one subject (one product line, a few suppliers), and a long list is a list task.
- **An Agent run ends after 20 Tool calls or 30 steps by default**, without an error, and its reply is then a notice, not its findings. Tell it to stop and report before that. Heavy research on several subjects needs smaller subjects or separate Agents.
- **A failed branch ends only itself.** A Join waits for every branch, passes on what arrived, and does not say what is missing. Tell the Agent after a Join which parts to expect, and to name each one that is missing.
- **A Condition is one gate:** true goes on, false stops that branch. Two routes need two Conditions. **The canvas has no "for each".** A node runs once per run. To do something for every item found, a Tool loops inside itself when no judgment is needed, an Agent calls the Tool as often as needed, or the work is a list task.
- **A run that a customer, an App event or a Webhook starts reads only Public files of the Company Brain.** Rules it needs that are not public go in the Agent's instructions, never anything a customer must not hear.
- **An edge back to an earlier Agent stops at its limit and that branch ends with no result.** Do not build "redo until it is right" that way; use the Check pattern.

## 7. Tell the user

Two or three plain sentences, in their language, in the words of their work: what you chose, why, and what it trades.

- One Agent: the steps run one after another, in one place to fix. ("Mình dựng một Agent thôi: đặt lịch, hỏi giá và dặn dò dùng chung quy định của spa, chia ra dễ trả lời lệch nhau.")
- A Workforce: it uses more Credits, because each Agent reads and writes on its own. ("Mình chia thành nhóm: vé, khách sạn và visa nằm ở ba nguồn nên tìm cùng lúc, và một Agent khác mở lại từng nguồn vì báo sai giá là lỗ cả đoàn. Đổi lại, mỗi lần chạy tốn Credits hơn.")
- No Agent: nothing here needs to think. ("Lịch hẹn nào cũng ghi giống nhau nên không cần Agent: có lịch mới là Workforce chạy đúng một bước ghi vào lịch.")

Name another shape only when it was a close call. Never say how many times more it costs. Where it goes:

- **Build:** a "Design" part in the spec, which the user confirms with it (skill `interviewing-user`), and one line in the plan's findings (skill `writing-plan`).
- **Small edit that creates an Agent:** one sentence in your reply. If the design turns out to be a Workforce or needs a second object, it is a Build.

## 8. When an existing Agent does too much

Look at what goes wrong first (`agent_inspect`, tests, evals). In this order, stop at the first that fixes it: clearer Tool names and descriptions; rules rewritten without conflicts; know-how moved to a Workspace Skill; actions that always run together made one Tool. Split only when the same mistake stays, and tell the user which mistake the split fixes. An Agent that answers customers on Messenger cannot be split: hand the kind of request it keeps getting wrong to a person. When it is only slow or costly, let its Tools return fewer fields and records and shorten its instructions; never split for that.
