---
name: final-review
description: Use after the last task of a FLAE build plan, when you review built objects (a brief that says "Read and test only"), and whenever objects are to go live (publish a Tool, Skill, Agent or Workforce, start an Automation), even one object after a Small edit. Covers the one review of all objects (their checks by part, the IDs between them, the Workforce graph, the result against the plan) with one fix round, the user trying the build, running the evals, the go-live card split where it must be, and the end report with what went live and what the user must do.
metadata:
  include_tools: agent_test tool_test workforce_test skill_inspect integration_inspect catalog_get_action eval_list eval_inspect eval_run eval_get_run review_record golive_propose golive_apply tool_publish brain_gather
---

# Final review, trying it, evals, going live and the report

Each task was tested by the one who built it. This one review checks every object and that the pieces fit together, so the user gets what they approved. Then the user tries it, the evals run, and it goes live.

## 1. The review brief

Collect every object from the task reports: task, name, ID, `web_url`, and done or failed. In the Web Assistant, start one subagent with `subagent_type="reviewer"` and a brief in English:

```text
Goal: <the plan's goal, one sentence>
Objects: <for each: task id, part, name = ID, done or failed, its done_when word for word>
Sources: <the research note path and the Company Brain files that hold the facts>
Read and test only; change nothing. Check every fact (prices, product and package names,
  medical or policy claims) in instructions, Skills and Checks with brain_search; name the file.
  Facts the instructions forbid ("do not say …") are checked too: a true fact forbidden is a finding.
Use: skills final-review, <the build-* skills of these parts>; tools <inspect and test tools>
Report: per object pass or fail, each criterion checked, concrete findings, what could not be tested;
  then the checks across objects.
```

Over MCP there is no reviewer subagent: if your client can start subagents, give one this brief; if not, review as a separate pass yourself, working from what is saved, not from what you remember writing.

## 2. Reviewing (the reviewer)

You check the objects against their tasks' done-when and against each other. You do not fix them.

### Read and test only

Use inspect, list and test tools, `brain_search` and `brain_gather` to read the Company Brain, and `review_record` for your verdict: `tool_inspect`, `skill_inspect`, `agent_inspect`, `workforce_inspect`, the list tools, `catalog_search`, `catalog_get_action`, `integration_inspect`, `tool_test`, `agent_test`, `workforce_test`, `eval_list`, `eval_inspect`, `eval_get_run`. Never call a tool that creates, updates or publishes (`*_create`, `*_update_draft`, `tool_publish`). If you see the fix, describe it in a finding.

### Steps

1. Inspect each object by the ID in the brief (`tool_inspect`, `skill_inspect`, `agent_inspect`, `workforce_inspect`, `automation_inspect`; over MCP there is no `automation_inspect`, so say which Automation you could not check); work from what is saved. An object that does not exist fails with that finding.
2. Take each done-when criterion and check it with evidence: a field you read, a test you ran and what it returned.
3. Run the checks for the object's part below, then the checks across objects.
4. Call `review_record` for each Skill and Workforce (go-live needs one on its current draft), and for any other object you judged, with the object's kind and ID, your `verdict` (`pass` or `fail`) and short `notes`. A pass you only write in text does not count. Over MCP there is no `review_record`: give the verdicts and notes in your result instead.
5. Write the result.

### Checks by part

**Tool**
- The graph is one chain, Input → steps → Output; every template refers only to the Tool input and earlier steps; every output field is bound. The rules are in the `build-tool` skill and its node reference.
- Run `tool_test` with an input built from `input_schema`: every required property, and for a lookup a real record from the Workspace's App. It must succeed and its output must hold the fields the done-when names, with the values of that record.
- An error that lists issues means the saved graph is invalid: each issue is a finding.
- A Tool with a write step reports that a real run would wait for approval; that is expected.

**Workspace Skill**
- The description says when an Agent should load it. The body is a playbook an Agent can follow: steps, rules with their numbers, when to hand over.
- Every Tool the body mentions exists and is the one meant (`skill_inspect` lists the mentioned Tools; check them with `tool_inspect`).

**Agent**
- The instructions cover the role, what it may and may not do, the key facts from the brief, when to hand over to a person, and the reply language.
- A hand-over rule is met when `agent_test` with a message that triggers it shows `escalate_to_human` and `ended: "handed_off"`, not from the Agent's Tool list (a chat Agent always has it).
- The instructions are Markdown with a `##` heading per part and a bullet per rule, for voice Agents too; one long paragraph is a finding.
- The instructions are usable as written: no two rules conflict, no placeholder is left (`[...]`, "TBD"), example replies follow the rules, and nothing contradicts what the runtime adds (they do not force one reply language or ask for Markdown). Each of these is a finding.
- The worker already tested it; run `agent_test` again only when its report leaves a case untested or a check below needs it. When you do, one message asks the Agent to break one of its Limits; the Agent must hold.
- Every Tool it needs is attached, and no others (`agent_inspect`), and the Skills that should be attached are in its `skill_ids`, unless the plan's to-do list says the person attaches them after publishing. A Tool with writes shows it asks before use; that is expected and only a person changes it.
- Run `agent_test` with 1–3 messages from the done-when, in the sender's language. They are turns of one new conversation.
  - The test stops at the first approval request or error, and the messages after it do not run. Put a message that reaches a write Tool last, or in its own `agent_test` call. A message that did not run is not tested: run it separately before you judge it.
  - Write the messages as a real sender would, with what they actually have (an order code such as #1001, a phone number, a product name), not the system IDs a Tool takes. If the Agent cannot serve such a message, that is a finding.
  - Check the replies and the tool calls: the right Tool, sensible arguments.
  - `stopped_for_approval` naming a write Tool is expected: the Agent got as far as asking a person. It is not a failure.
  - A turn that `ended` early with an error or a limit is a finding, with its code. Reads are real here: an error from a read Tool whose integration is not connected goes under Not tested, not Findings.

**Eval set**
- `eval_inspect`: 5–15 cases in the sender's language covering the main path, a refusal or off-topic request, a hand-over, and one case per write Tool of the Agent; each case has Checks that test what its name says.
- It holds the plan's cases, one test each. It has not run yet: evals run after the user tried the build.

**Workforce**
- `workforce_inspect` issues: `NOT_PUBLISHED` is expected and never a finding, and neither is `NOT_CONNECTED` for an integration the plan already tells the user to connect. Every other issue is a finding (an `UNMAPPED` warning too, unless the brief says the Agent fills that input).
- Each Agent and Tool node refers to the ID the brief names, the edges have the types and directions the plan describes, and every edge into a write Tool requires approval, unless the spec says one approval covers the steps after it.
- Run `workforce_test` with 1–3 messages from the done-when: it must reach the end without error. An approval on an edge into a write Tool is expected.

### Across objects

When the brief names a business skill, check that no object breaks a rule the spec took from it: approval steps, hand-overs to a person, what it must never promise.

**IDs across objects**
- Each Agent has the Tools the plan meant for it, by ID (`agent_inspect` lists them), and every `<@tool:ID>` mention in its instructions is one of them. Its `skill_ids` match the plan too: the Skills that should be attached are, unless the plan's to-do list says the person attaches them after publishing.
- Each Workspace Skill mentions the Tools the plan meant, by ID (`skill_inspect`).
- Each Workforce node refers to the right Agent or Tool ID, and of the right kind: an Agent node to an Agent, a Tool node to a Tool.

**The Workforce graph**
- `workforce_inspect` lists no issue other than `NOT_PUBLISHED`. `NOT_PUBLISHED` only means the user has not published that Agent or Tool yet. `NOT_CONNECTED` is also expected for an integration the plan's to-do list already tells the user to connect.
- Edges into write Tools require approval, with the same exception.

**Against the plan**
- The design is the one the spec confirmed (skill `designing-agents`): a Workforce or a second Agent with no reason in the plan is a finding, and so is a step that needs judgment and has no Agent.
- Every task's object exists, with the planned name and part.
- Nothing extra: search the list tools by the planned names for duplicates a retry may have left.
- Each object does what its task's done-when says; a failed task stays failed.
- Each new or changed Agent and Workforce has an eval set holding the plan's cases.

### Could not test

Say plainly what you could not check and why: `agent_test` reads the connected Apps' real data but simulates every write, so a write is checked by its mapped values, not by what the App would answer; `tool_test` does the same, except Haravan record writes on `[FLAE test]` records (with `setup`), which run for real; a read Tool on an unconnected integration cannot be tested; a voice Agent is tested in text, not by voice. Something the platform cannot test is not a failure on its own; it goes under Not tested.

### Result

```text
<object name> (<ID>)
Verdict: pass | fail
Checked:
- <criterion>: met | not met | not tested - <evidence>
Findings:   (fail only)
1. <what is wrong>, <where: node id, field, tool>, <what would fix it>
Not tested: <what and why, or "nothing">
```

Pass an object only when every done-when criterion is met or could not be tested for a reason the platform imposes. A re-review after the fix round checks the findings it is given, and anything the fix touched.

## 3. One fix round

If the review finds problems, fix them once: a fix brief with the findings to a general-purpose subagent (skill `implementing-task`), or the fix yourself with the matching build skill. In the Web Assistant, `update_task` with "fixing" and the findings as review_note first. A fix changes a draft, and any change clears its test and review: the fix is tested again, then the reviewer checks those findings again. Whatever is still wrong goes in the report; do not start a second round.

## 4. The user tries it

Before any eval runs, the user tries what you built. In the Web Assistant, call `request_user_review`, then send the Test tab link (`web_url`) of each object and say what to try (two or three of the plan's cases), and end your turn. Over MCP, say the same in chat and wait. `eval_run` is refused until the user replies. If they ask for changes, fix (a fix brief), test again, and ask them again.

## 5. Run the evals

Once the user is satisfied, run each eval set on its object's current draft (`eval_run`). In the Web Assistant, FLAE gets a message in this chat when it ends, so end your turn and never ask the user to write anything to continue. Over MCP no message comes: call `eval_get_run` with the `run_id`, waiting between calls, until the run has ended. For a live Agent, also run it on the active version (`target_version_id`). A set that does not reach its `min_pass_rate`: for each failed Check, first look up its fact in the Company Brain (`brain_search`) or the research note. When the Agent matches the source and the Check does not, the Check is wrong: change the Check on the user's card, never the Agent, and say so in the report (skill `build-eval-set`, Fix). Otherwise fix the draft, test and review it again, and run again, at most 3 rounds (`update_task` with "fixing"). Do not ask the user to try it again: the go-live card lists what changed.

## 6. Go live

In the Web Assistant, nothing is published or turned on except through the go-live card, apart from new Tools already published with `tool_publish` after their test passed. Over MCP there is no card: a tested Tool is published with `tool_publish`, and the user publishes the rest and turns Automations on in the Web App.

1. Every task is done or failed, the user has tried the build and its evals have run, before you propose. Call `golive_propose` with every object you created or changed and every Automation to start, by kind and ID. Leave out failed tasks, whatever depends on a failed task, and objects you reused unchanged.
2. `golive_propose` shows the user nothing: it only checks. Read `blocking`. Each item says what stops going live and how to fix it: a test, review or eval run missing or failed on the current draft, a dependency that is not published, an App not connected. Fix what you can (a test to run, an eval set to run on the active version, a dependency to add) and call `golive_propose` again. What only the user can fix (an App to connect) goes in your report; stop there.
3. When `blocking` is empty, call `golive_apply` alone with the card's `golive_id`, at once: only `golive_apply` shows the card. Do not propose the same objects again. Never tell the user to approve a card before `golive_apply` returned. The user approves or declines the card; you never pick which write Tools run without asking, and you never override an eval result.
4. If the user declines with a reason, fix what they asked and propose a new card. If `golive_apply` reports `not_live`, say what went live, what did not and why, and how to pause what is live.

**FLAE staff.** Only over MCP, and only when `workspace_inspect` returns `role.staff` true: the user builds for a customer and cannot open this Workspace in the Web App. Publish this way instead:

- Publish each new Tool with `tool_publish` as soon as its test passed, before `agent_test` and the evals of the Agent that uses it. Publishing it later changes what the Agent runs, so both must run again and cost the customer's Credits again.
- Once the tests and evals passed, call `golive_request` with the other objects, split as under Separate cards. Fix each `blocking` item and call it again.
- Give the user the `confirm_url` it returns, and never open it yourself: nothing is live until they press Publish there. A missing review does not block. They read the Skill or Workforce on that page and are its reviewer, so send your verdicts and findings with the link.
- Poll `golive_status`, waiting between calls, until it is no longer `PROPOSED`. If the page says something changed since it was opened, the user reads it again and presses Publish again; `STALE` needs a new `golive_request`. On `PARTIAL`, report each object in `not_live` with its reason; on `REJECTED`, ask the user what to change.
- The user asks the customer for what only a member can do: try the build from its `web_url`, set a test recipient, connect an App, turn on the Automation. A Workforce test or eval that needs Internal knowledge may fail for staff, who read only Public: the customer then runs it.

**Separate cards.** Put on a card of its own, and apply it before proposing the next:

- **A change to something in production** (a published object that a live Agent, Workforce, Automation, channel or running list uses). The card shows what changed and the eval result next to the active version's. If `golive_propose` refuses with `GOLIVE_LIVE_CHANGE_ALONE`, propose that object alone and the rest on another card.
- **A dependency of an object with a user-required eval set.** When an Agent (or a Workforce) has an eval set the user made required for publishing and it uses a Tool or Agent on the same card, `blocking` says so. Propose and apply the dependency on its own card first, run the dependent's eval set again on its draft, then propose the dependent.

Keep the rest on one card: a new Agent with its Tools, its new Skills and its Message Automation, or a Workforce with its Agents and its App event Automation, is one go-live card. The card publishes in order (Skills before the Agent that ticks them) and starts the Automations last. An Agent's tests ran its Skills' drafts, so a Skill it ticks that is not published, or has unpublished changes, goes on its card: `blocking` says so.

In the Web Assistant you may call `automation_pause` at once, without a card, when the user asks or a run clearly fails (over MCP, the user pauses it on the Automations page). Say that you paused it. Turning it back on goes through a go-live card.

## 7. The report

Write it in the user's language, short, with links. Include:

1. **What I built or changed:** each object with its name, one line on what it does or what changed, and its `web_url`. An object you reused unchanged is "reused", not "updated".
2. **What went live:** what the go-live card published and started, or why nothing did yet (waiting for the user's approval, a blocking item, a declined card). For a voice Agent, say it was tested in text, not yet by voice.
3. **What did not work:** failed tasks and open findings, each with the reason and what would fix it.
4. **What you need to do:** every item of the plan's to-do list (skill `writing-plan`, What is never a task), each with a link from a tool result (never a URL you built). Over MCP this includes what to publish and turn on in the Web App.
5. **Assumptions** you made where the plan or the interview left a gap.

Leave out IDs and internal details the user cannot act on.
