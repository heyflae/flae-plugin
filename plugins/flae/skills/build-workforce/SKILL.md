---
name: build-workforce
description: Use whenever a FLAE Workforce is created or changed, the canvas that connects Agents, Tools and logic from Start, and for the App event Automation that starts one. Covers when a Workforce is needed at all, the node kinds, the three edge types (Next step, Delegate, Handoff), approval on edges into write Tools, input mapping, saving the whole graph, reading its issues, where NOT_PUBLISHED is expected, and testing the draft.
metadata:
  include_tools: workforce_list workforce_create workforce_update_draft workforce_test automation_create automation_update_draft integration_list
---

# Building a FLAE Workforce

A Workforce is a team on a canvas: who does which part, who passes work to whom, and where a person approves. The edges carry the behaviour.

## 1. Is a Workforce needed?

Skill `designing-agents` decides that, with the number of Agents and the pattern. If nobody made that choice yet, read it before you create anything.

One Workforce per rhythm: a scheduled job, a reaction to an event and a conversation are separate Workforces. Keep it small: one responsibility per Agent; three Tools that always run together with no approval between them are better as one Tool.

## 2. Create and save

1. `workforce_create` with a name and a description (in the user's language): a canvas with only Start. The description says in one or two sentences what starts the Workforce, what it does and who gets the work ("Khi có đơn Haravan mới: kiểm tra tồn kho, xác nhận đơn và báo nhóm kho trên Zalo."). Lists show it next to the name. Change it with `workforce_update_draft` (`description` alone, without `graph`, keeps the draft and its passing tests) only before the Workforce is first published.
2. `workforce_inspect`: the graph as stored, with Start's id and its settings.
3. `workforce_update_draft` with the **whole** graph, every node and edge, which replaces the draft.

- Use the field names `workforce_inspect` returns.
- Send Start back as `workforce_inspect` returned it (its trigger count, its conversation setting), changing only what the task asks.
- Omit the position of new nodes: the server lays them out. Send existing nodes' positions back unchanged.
- Give nodes short snake case ids, such as tu_van or tao_don: mappings read their output by id.
- An Agent or Tool node refers to its object by ID (`refId`). Draft Agents and Tools are allowed.

## 3. Nodes

| Kind | Use |
|---|---|
| START | The entry, one per Workforce. Triggers and channels are never set on the canvas: an App event Automation starts a Workforce (section 10); a Messenger Page is answered by an Agent, not a Workforce |
| AGENT | A Workspace Agent. Shared: the canvas has no per-Workforce Agent settings, so never change the Agent for this Workforce (below) |
| TOOL | A Workspace Tool the graph always runs at that point |
| CONDITION | A gate or router: in LLM mode one plain sentence; in rules mode rules on earlier outputs, matching all or any |
| JOIN | Waits for every parallel branch, then passes their outputs on as one. A failed branch is left out and not named |
| NOTE | Text for people; never runs |

**Never change an Agent's instructions for the sake of one Workforce.** The same Agent answers on its other channels and Workforces, and a rule for this one would change them all. A rule for this channel or this Workforce (a public comment, an event's fields) goes in the inputs you map into the Agent, or in the instructions of the `DELEGATE` or `HANDOFF` edge into it. If neither can carry it, ask the user. Your task's object is the Workforce: do not update other objects.

## 4. Edges

Ask: after this step, who talks to the sender?

| Type | When | Between |
|---|---|---|
| `NEXT_STEP` | Nobody decides: it always runs when the source finishes | Start, Agent, Tool, Condition, Join → Agent, Tool, Condition, Join |
| `DELEGATE` | The same Agent keeps talking; it calls the target like a Tool and gets the result back | Agent → Agent |
| `HANDOFF` | The target takes over the conversation and talks to the sender | Agent → Agent |

- `DELEGATE` and `HANDOFF` carry instructions: when to call, or when to hand over, in plain words. Write them; they are what the source Agent sees.
- A delegate gets only its mapped inputs by default, or the conversation too. A handoff passes the whole history by default, or a summary.
- An edge back to an earlier node needs a limit on automatic runs, or the graph has an unbounded cycle. A cycle of handoffs is bounded by the handoff limit on Start.
- A Tool an Agent may or may not use belongs in that Agent's Tools, not on the canvas.

## 5. Approval

When the brief names a business skill, read the entry of that job first: its approval steps and hand-overs to a person go on the canvas, as the spec confirmed them.

- Approval exists only on a `NEXT_STEP` edge into a Tool: it runs on its own, or it requires a person.
- An edge with no approval set runs on its own. Set every edge into a write Tool to require approval; the user relaxes it later if they want. One exception: when the confirmed spec says one approval covers the fixed steps after it, only the first of those edges asks.
- Leave the approver empty unless the brief gives a member's ID; say in your report that the user picks the approver on the canvas.
- In a Workforce with a conversation, an approval does not block the conversation: that branch waits while the Agent keeps answering. No Join may come after such an edge.

## 6. Mapping

An edge into a Tool or an Agent maps the target's inputs with `{{…}}` templates.

- Map every required input of a Tool on its `NEXT_STEP` edge.
- A value mapped into an Agent that comes right after another Agent reaches it only through a variable that Agent declares (skill `build-agent`, section 5) and its instructions use.
- Read earlier outputs by node id: an Agent's reply is `{{<node id>.text}}`, a Tool's outputs are `{{<node id>.<field>}}`, a Join's are `{{<join id>.<last node of the branch>.<field>}}`.
- Also available: `{{message}}` (the latest message), `{{input.<name>}}` (Start's inputs), `{{contact.<field>}}` (the run's contact: a Start input named `contact` of type contact; an Agent sees the customer only if it declares `contact` itself), `{{trigger.<field>}}`, `{{today}}`, `{{now}}`.
- A delegate input left empty is filled by the calling Agent when it calls.

## 7. Conversations and parallel branches

- No live channel starts a Workforce today, so leave Start's conversation setting off. In a Workforce that already has it on, at least one Agent must reply to the sender directly: one reached by `NEXT_STEP` from Start or from another Agent, or the target of a `HANDOFF`. An Agent reached only by `DELEGATE`, or by `NEXT_STEP` from a Tool, Condition or Join, never replies to the sender.
- **Only a Message Automation on a Facebook Page sends the replying Agent's text back** to the sender; there, plan no send Tool. An App event (a Zalo message received, a new order) runs the Workforce but sends nothing by itself: the Agent's text is only saved. To answer, the Workforce ends with a Tool step that sends (for Zalo `zalo.message_received`: the Automation maps the event's `user_id` to a Start input, and a Tool built on Zalo's send text action sends the Agent's `{{<node id>.text}}` to `{{input.user_id}}`). Leave Start's conversation setting off on a Workforce an App event starts.
- Facebook comments are not an App event source today: no Automation starts a Workforce on a new comment. Say so instead of building one.
- Two or more `NEXT_STEP` edges out of one node run in parallel. A step that needs results from several parallel branches comes after a Join.

## 8. Issues

`workforce_update_draft` returns the issues that would block Publish; `workforce_inspect` shows them too.

- `NOT_PUBLISHED`: the node refers to a draft Agent or Tool. **Expected**; it clears when the user publishes that object. It only blocks Publish.
- `PLACEHOLDER`: an Agent or Tool node without a ref. `UNKNOWN_REF`: no such object, or the wrong kind (a Tool ID on an Agent node).
- `NOT_CONNECTED`: the Tool's integration is not connected; the user connects it on the Integrations page.
- `UNREACHABLE`: no path from Start. `NO_TRIGGER`: Start lost its trigger count; send Start back as inspected.
- `UNMAPPED` (a warning): a required input of the target has no mapping.
- `UNBOUNDED_CYCLE`: add a limit on automatic runs to the edge back. `JOIN_NEEDED`: parallel branches meet without a Join. `JOIN_AFTER_APPROVAL`: remove the Join after the approval edge.
- `NO_REPLY_AGENT`: a conversation with no Agent replying directly. `BAD_RULE_FIELD`: a rule reads a field the source does not output. `UNKNOWN_APPROVER`: the approver is not a member.

An error instead of issues means the graph's shape is wrong (an edge type between the wrong kinds, a repeated id, approval on an edge that cannot have one): read where it points, fix it and save again.

## 9. Test: `workforce_test`

`workforce_test` runs the draft on 1–3 sample messages, one turn each, on a fresh conversation, with Start's inputs in `inputs`. Tools run in safe mode: writes are simulated. Draft Agents and Tools run as they are.

- Pick messages and inputs from the done-when, as a real sender or event would give them.
- The test stops at the first turn that fails or asks for approval (`ended`). An approval on an edge into a write Tool is expected; a failure is in `error`: fix the cause and test again.
- The result is recorded against the exact draft, and going live needs a passing test and a passing review of the current draft. Any later change clears both: test again after your last change.

## 10. Start it: an App event Automation

When an event in a connected App must start the Workforce (a new order, a message received on Zalo), create an App event Automation in the Web Assistant: `automation_create` with `trigger_type` APP_EVENT, a name, the App connection (`workspace_integration_id`: the `id` that `integration_list` gives the App), the `event_key`, `config` (conditions, and the mapping of the event's fields to Start's inputs) and `target_kind` WORKFORCE with the Workforce's ID. Map every required Start input that has no default.

- It is saved as a draft and does nothing until the user approves it on the go-live card, after the Workforce. `automation_update_draft` changes a draft; `automation_inspect` shows it.
- A Schedule ("báo cáo 8h sáng") is `automation_create` with `trigger_type` SCHEDULE, `target_kind` WORKFORCE and `config`: `schedule` (skill `build-agent`, section 11, lists its fields) and `inputs` for Start. When one Agent can do the whole work, give it to the Agent instead: no Workforce is needed.
- A Webhook Automation works today, but you cannot create it: build the Workforce it runs, then put the Automation in the plan's `user_todo` with the Automations page link: the user creates it there and picks the Workforce. Never say it is coming soon.
- Over MCP there are no Automation tools: the user creates it on the Automations page.

## 11. Report

The Workforce's name, ID and `web_url`; its nodes with the objects they refer to; its edges; the remaining issues; each `workforce_test` with its messages and result; the Automation that starts it, if any; and what the user must do: pick approvers, connect an App.
