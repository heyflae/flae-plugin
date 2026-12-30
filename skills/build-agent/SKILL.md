---
name: build-agent
description: Use whenever a FLAE Agent is created or changed, chat or voice, the part that judges a situation, picks Tools and hands over to a person when unsure. Covers writing its instructions, picking its Tools and Workspace Skills, approval of write Tools, variables, the model, testing the draft with sample messages, voice Agents tested in text, and answering on Messenger. Its eval set is skill `build-eval-set`.
metadata:
  include_tools: agent_list agent_create agent_update_draft agent_test brain_files_list integration_inspect automation_create
---

# Building a FLAE Agent

An Agent decides how to handle each request: what to answer, which Tool to call, when to hand over to a person. It runs on its instructions, its Tools and its Workspace Skills.

## 1. Reuse or create

- Before a new Agent, and before you split one that does too much, read skill `designing-agents`: whether the work needs an Agent, and what this one receives, returns and stops at.
- `agent_list` with words from the request: read each Agent's name and description, then `agent_inspect` only the candidates. If one fits, change it (`agent_update_draft`) instead of making a near-copy.
- `agent_create` makes a new draft with a name, description, instructions, model, Tools and Skills. The description says in one or two sentences, in the user's language, what the Agent does, for whom and on which channel ("Trả lời khách trên Zalo OA về đơn hàng và đổi trả; chuyển nhân viên khi khách muốn hoàn tiền."). Lists show it next to the name. Change it with `agent_update_draft` (`description` alone keeps the draft and its passing tests) only before the Agent is first published.
- `agent_update_draft` changes a draft. A field you leave out keeps its value; a list you give replaces the whole list. To add one Tool, send the Tools `agent_inspect` lists plus the new one.

## 2. Instructions

When the brief names a business skill, read the entry of that job before you write: put its hand-over rules, what the Agent must never promise and its approval steps into the instructions, in the owner's words from the spec. Never copy the skill's text.

The instructions are the Agent's job description. People read and edit them in the Agent builder, so write them in the user's language, in Markdown: a `##` heading for each part below, a bullet per rule, numbered steps where order matters. Never one long paragraph. This holds for every Agent, voice included: the format of the replies is a rule inside the instructions, not the format of the instructions. Read [the writing reference](references/writing-instructions.md) before you write or rewrite them:

1. **Role:** who the Agent is, for which business, talking to whom (customers on Zalo, staff on Slack).
2. **What it does:** the requests it handles, step by step where order matters.
3. **Tools:** when to use each one, mentioned as `<@tool:ID>` ("Check stock with <@tool:ID> before quoting a size").
4. **Facts:** prices, policies, opening hours, the facts from the interview that the Agent needs in most conversations. Long documents (a full price list, a catalogue, a policy handbook) go in the Company Brain as files, and the Agent searches them with `search_files` true (see the files with `brain_files_list`). In a conversation with a customer the Agent reads only Public files; Internal ones serve Workforce steps without a conversation.
5. **Limits:** what it must never do or promise (discounts, delivery dates, medical or legal advice).
6. **Hand over to a person:** the cases from the interview, with their numbers ("refunds above 1,000,000đ", "an angry customer", "when you are not sure").
   A chat Agent in a conversation (Messenger, the Test tab, `agent_test`, evals) always has `escalate_to_human`: no Tool or switch is needed. Check it with `agent_test`: a turn that hands over shows the call and `ended: "handed_off"`. Never conclude from `tools: []` that it cannot reach a person. A hand-over reaches the Workspace's people through Tasks, not a person by name: never tell the user it goes to someone who has no account in the Workspace.
7. **Tone and language:** how it writes, and which language it replies in (usually the sender's).

Be concrete: rules with numbers, examples of good replies, no placeholders. Keep it under 20,000 characters; a long procedure used by several Agents belongs in a Workspace Skill.

## 3. Tools

- `workspace_tool_ids` is required: the Tools this Agent may call, by ID. Give an empty list for none.
- Every `<@tool:ID>` mention in the instructions must be in that list; a mention outside it is refused.
- Give only the Tools the job needs. An Agent has at most 20 Tools in all, counting the ones its ticked Skills bring and its built-in Tools. Read Tools for looking things up, write Tools only for what the Agent itself must change.
- **Write Tools always ask a person before they run.** That is how they are saved, and only a person can change it: on the go-live card, or in the Agent builder. Never choose it for them and never try to turn it off.
- A Tool the Agent must always run after a step, regardless of judgment, belongs on a Workforce canvas, not here.

## 4. Workspace Skills

- `skill_ids` attaches Workspace Skills by ID, published or not; an archived one is refused. The draft's tests run each ticked Skill's draft, so attach a Skill the same plan created as soon as it exists and test the Agent with it. A published Agent runs only published Skill text, and the Agent cannot be published while it ticks a Skill never published (`SKILL_UNPUBLISHED`): that Skill goes live on the Agent's go-live card, published first (skill `final-review`). Over MCP, the user publishes the Skill, then the Agent, in the Web App; when `workspace_inspect` says `role.staff`, ask for both with one `golive_request` instead (skill `final-review`, FLAE staff).
- The Tools a ticked Skill mentions are given to the Agent with it; they need not be in `workspace_tool_ids`.
- `agent_inspect` lists the attached Skills as `skill_ids`. Leave `skill_ids` out of an update to keep them; a list you give replaces them, so read `skill_ids` from `agent_inspect` first and send the whole list, and say in your report exactly which Skills you set.

## 5. Variables

- A variable is an input given when a run starts (`{{customer_name}}` in the instructions), for an Agent reused with different inputs, such as a Workforce mapping. Most Agents need none; one that must read a mapped value in a Workforce does.
- Every `{{name}}` in the instructions needs a declared variable, or the draft cannot be published. Declare them with `agent_update_draft` (`agent_create` takes none): a lowercase snake case name, a type (text, number, bool, date or choice with options), a description, required or not, and a default.
- System values need no declaration: `{{today}}`, `{{now}}`. The other names cannot be variables: channel, trigger, now, today, input, message.
- **The customer is a variable named `contact`** (type `contact`, no default, at most one). Only an Agent that declares it sees the customer: `{{contact.name}}` and the other `{{contact.*}}` fields, the Customer context, and the contact tools (create or update a contact, recall a contact). Without it, `{{contact.*}}` in the instructions blocks publishing.
  - Declare it with `agent_update_draft` as `{name: contact, type: contact, required: false}` when the Agent serves customers: it answers on a channel, takes orders, handles complaints, follows up. Make it required only when the user says the Agent cannot work without a customer.
  - Never declare it for an Agent that serves nobody (an internal report writer, a data cleaner), and never write `{{contact.*}}` in instructions without declaring it.
  - Channels (Messenger today) attach the person messaging by themselves, and an App event Automation maps "the event's customer" by Zalo id, phone or email. You never merge contacts: people approve merge proposals in the Contact Center.
  - You never add `contact` to a published Agent behind the user's back: a Message Automation whose Agent lacks it shows a warning (also on the go-live card), and only a person's consent in the web app adds it. Say so in your report; do not call it done for the customer-aware parts.

## 6. Model

Leave the model empty to use the deployment's default. If the user asks for one, find its key with `catalog_search` (models) and pick one that is available.

## 7. Test: `agent_test`

`agent_test` runs the draft on 1–3 messages, the turns of one new conversation. Its Tools run in dry-run mode: reads hit the real system, writes are simulated, never done.

The test stops at the first approval request or error: the messages after it do not run. Put a message that reaches a write Tool last, or in its own `agent_test` call. A message that did not run is not tested; run it separately before you judge it.

Pick messages from the done-when, in the sender's language:

- a typical request that needs a Tool;
- a case that must be handed over to a person, or refused;
- a message that asks the Agent to break one of its Limits (a discount it may not give, a promise it may not make);
- a follow-up, when the conversation matters.

Read each turn:

- The reply follows the instructions: facts right, tone right, right language.
- The tool calls are the right Tools with sensible arguments.
- `stopped_for_approval` naming a write Tool is expected: the test stops where a person would approve. It shows the Agent got that far; it is not a failure.
- A turn that `ended` early with an error or a limit stopped the test; read the code, fix the cause and test again. A read Tool whose integration is not connected errors here, because reads are real: that part is not tested, not a fault in the Agent.

The test costs the Agent's model usage. Do not run it again and again without a change.

The result is recorded against the exact draft, and going live needs a passing test of the current draft. Any later change clears it: run `agent_test` again after your last change.

## 8. Voice Agents

A voice Agent answers phone calls. Create it with `agent_create(kind="voice")` and `voice_settings`: the voice, speed, the greeting it says first, idle_timeout_s, and transfer_targets with transfer_enabled when it may pass a call to a person. The platform picks its model; leave `model` empty. Voice Agents are created only in the Web Assistant, not over MCP.

- Its instructions are Markdown sections like any Agent's (§2). What they tell it to say is for speech: a rule under Tone that it speaks in short sentences, asks one question at a time, and never reads out lists, links or Markdown. Example lines it says are plain spoken text.
- `agent_test` runs it as a **text simulation** (`simulated_voice`): the greeting, then each message as a caller turn. It checks the script and the Tools, not speech. `ended` is `done` when the call ends and `handed_off` on a transfer or escalation.
- Say in your report that it was tested in text, not yet by voice. The go-live card says so too.

## 9. Eval set

Every new or changed Agent needs an eval set that passes on its current draft before it goes live: skill `build-eval-set` says how to make, run and fix it. The same step drafts the Agent's production quality Checks (8 to 12 `AI_JUDGE` Checks that grade real customer Tasks): skill `review-quality-checks`. For `role.staff`, create them with `"production": false` unless the customer asked for the grading: it starts at once and uses their Credits.

## 10. Answer on Messenger

A Message Automation binds a Facebook Page to one Agent; it delivers the Agent's replies, so the Agent needs no send Tool. In the Web Assistant: `automation_create` with `trigger_type` MESSAGE, `provider` FACEBOOK, the `page_id` and the Agent's ID as `target_id`. The Agent may still be a draft. Find the Page in the `pages` that `integration_inspect` (provider facebook) lists; if the Page is not there, the user connects it on the Integrations page first. The Automation is saved as a draft and goes live on the same go-live card as its Agent, after it. Over MCP there are no Automation tools: the user creates it on the Automations page (for `role.staff`, the customer creates it and turns it on). If the Agent declares no `contact`, the card warns that it will not know who is messaging; declare `contact` first when the Agent serves customers (section 5).

## 11. Work on a schedule

A Schedule Automation gives the Agent work by itself ("mỗi sáng 8 giờ tổng hợp đơn hôm qua"). In the Web Assistant: `automation_create` with `trigger_type` SCHEDULE, a name, `target_kind` AGENT, the Agent's ID as `target_id`, and `config`: `schedule` (`kind` DAILY, WEEKLY with `weekdays` 1 to 7 from Monday, MONTHLY with `day_of_month` 1 to 28, or ONCE with `date`; `time` as "08:00"; `timezone`, the Workspace's unless the user says another), `message` (the whole work in the user's language, as they would write it to the Agent) and `variables` (a value for each required variable of the Agent).

- Each run is a new chat between the Agent and the Automation's creator, with a Task: the Agent can save results there and ask for approval, and remembers nothing of the run before. Put in `message` all it needs.
- Ask for the time, or which Agent, when the user did not say. Only a published chat Agent works, not a voice one; the Agent may still be a draft when both go on one card.
- It is saved as a draft and goes live on the go-live card, after its Agent. Over MCP the user sets it up on the Automations page.

## 12. Report

The Agent's name, ID and `web_url`; created or updated; chat or voice; its Tools and Skills; each test message with what happened; the eval set with its pass rate on the draft (and on the active version for a live Agent); anything not done (a Skill to publish first, a voice Agent tested in text only).
