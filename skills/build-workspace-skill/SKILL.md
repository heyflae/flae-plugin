---
name: build-workspace-skill
description: Use whenever a FLAE Workspace Skill is created or changed, a playbook (refund process, brand voice, how to read a waybill) that Agents load when a request matches its description, and when know-how is too long or too widely shared for one Agent's instructions. Covers when a Skill fits, writing its description and body, mentioning Tools, going live, and attaching it to Agents.
metadata:
  include_tools: skill_list skill_inspect skill_create skill_update_draft agent_update_draft
---

# Building a FLAE Workspace Skill

A Workspace Skill is know-how written once and used by many Agents: how to handle a complaint, the refund process, the brand voice. It has no side effects. An Agent that has it sees only its description and loads the body when a request matches.

It is not a FLAE client skill like this one: it lives in the Workspace and FLAE's own Agents read it.

## 1. When a Skill fits

- It teaches how to think, write or apply a policy: a Skill. It reads or changes data in a system: a Tool.
- Several Agents need the same know-how, or one procedure is long enough to crowd an Agent's instructions: a Skill.
- A few facts only one Agent needs belong in that Agent's instructions.

## 2. Reuse or create

- `skill_list` with words from the request, then `skill_inspect` on candidates. If one covers the topic, change it instead of adding a second.
- `skill_create` makes a draft with a name, description and body.
- `skill_update_draft` changes the draft's name, description or body; a field you leave out is kept.
- A published Skill keeps serving its published text to every published Agent until the new draft goes live. A draft Agent's tests run the Skill's draft.

## 3. Description

The Agent decides from the description alone whether to load the body, so say when it applies.

- One or two sentences, at most 500 characters, in the user's language.
- Name the situations: "Use when a customer asks to return or exchange an item, or for a refund."
- Not a summary of the body, and not a title.

## 4. Body

Markdown, at most 20,000 characters, in the user's language (people read and edit it in the Web App). Write it as steps an Agent can follow. When the brief names a business skill, fill the outline in its reference file with the shop's own facts from the spec and the Workspace; never paste the outline as it is.

1. **When it applies**, and when it does not.
2. **Steps**, in order: what to check, what to ask the sender, what to look up, what to answer.
3. **Rules with their numbers:** limits, amounts, deadlines ("exchanges within 7 days of delivery", "refunds above 1,000,000đ go to a person").
4. **Wording:** phrases to use and to avoid, with a short example reply.
5. **Hand over to a person:** the cases, and what to tell the sender meanwhile.

Write it the way Agent instructions are written: each rule once and plainly, with its reason when it is not obvious; no shouting in capitals; no placeholders; example replies that obey every rule; nothing the runtime already adds (reply language, plain-text format). The `build-agent` skill's writing-instructions reference has the details.

Mention a Tool where a step uses it, as `<@tool:ID>` ("Look the order up with <@tool:ID>"). Every mention must be a Tool of this Workspace. An Agent that ticks the Skill gets the Tools it mentions, so mention only Tools every such Agent may use. A write Tool mentioned only in a Skill still asks a person before it runs.

## 5. Attach it to Agents, then go live together

A draft Agent can tick a Skill that is not published yet. Its tests (`agent_test`, eval runs on the draft) run each ticked Skill's draft; a published Agent runs only published Skill text.

- Attach a new Skill with `agent_update_draft` and `skill_ids` (skill `build-agent`) as soon as it exists, and test it through that Agent.
- In the Web Assistant, a new Skill goes live on the same go-live card as the Agent that uses it, after a review (skill `final-review`); the card publishes the Skill first. A changed Skill that a live Agent uses is a change to something in production and goes on a card of its own.
- Over MCP, the user publishes the Skill, then the Agent, in the Web App: an Agent with a Skill never published cannot be published (`SKILL_UNPUBLISHED`). When `workspace_inspect` says `role.staff`, ask for both with one `golive_request` instead (skill `final-review`, FLAE staff).
- An Agent that already has a published Skill sees its new text as soon as the new draft goes live; the Agent needs no change. Its tests already run the new draft, so test it again after a change.

## 6. Check

- `skill_inspect` after saving: the description and body are as you meant them, and the mentioned Tools are the right ones.
- No tool tests a Skill on its own. It is tested through an Agent that has it, once it is live; say so in your report.

## 7. Report

The Skill's name, ID and `web_url`; created or updated; the Tools it mentions; whether it is live; and the Agents that should get it once it is.
