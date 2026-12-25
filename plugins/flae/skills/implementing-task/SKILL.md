---
name: implementing-task
description: Use when you write the brief for one task of an approved FLAE build plan (the task and fix briefs), and when you are the one given such a task to build. Covers what a brief must carry, checking what exists by ID before creating, doing only that task, testing and fixing until the test passes (at most 5 failing tests), and the report to give back. The order of the Build is in `orchestrating-build`.
metadata:
  include_tools: tool_list skill_list agent_list workforce_list skill_inspect action_run tool_discard brain_gather
---

# Implementing a FLAE build plan

Two roles use this skill. Read the part that is yours.

## A. Writing the briefs

Skill `orchestrating-build` sets the order: each task is built and tested until its test passes; one final review checks all objects at the end. This part says what each brief carries, because the one who gets it can act only on what it says.

- Keep a running list of task → object ID → `web_url`. Every later brief, the final review and the report use it.
- Do not publish while the tasks run: everything goes live after the final review (skill `final-review`), so a fix found there does not change something already live.

### The task brief

The one doing the task has no chat history. In the Web Assistant it also sees the Workspace section; everything else it knows is the brief. Write it in English and give:

```text
Goal: <the plan's goal, one sentence>
Task: <id> - <create|update> <part> "<object name>"
Object: <its ID, for an update or a retry>
Related objects: <name = ID, for every Tool, Skill, Agent the task uses>
What the user wants: <the interview answers that matter for this object, in full:
  facts, prices, policies, limits, escalation rules, who approves>
Language: <language for names, descriptions and instructions people read;
  the language the built Agent replies in>
Done when: <the task's done_when, word for word>
Test cases: <the cases of this object's eval_set task in the plan, word for word; the inputs to test with>
Test recipient: <for a Tool that sends or writes a phone or email: the one the user chose, set with integration_set_test_recipient; over MCP the user sets it with the Assistant in the Web App>
Research note: <the path of the research note in /work/>
Sources: <the Company Brain files that hold this object's facts. Check every fact
  (prices, product and package names, medical or policy claims) with brain_search
  against these files before you write it; name the file in your report>
Use: skills <implementing-task, build-tool | build-agent | build-workspace-skill | build-workforce>
  (an automation task: build-workforce);
  tools <the main ones, e.g. catalog_search, tool_create + tool_update_draft, tool_test>
Report: the object's ID and web_url, what you changed, test results, what you could not do.
```

Copy facts into the brief instead of summarising them away: an Agent built without the price list cannot answer price questions. The research note is a summary and can be wrong: the brief names the Brain files too, so the worker checks each fact at its source.

Say what the object must do, not which tool to build it with, and never forbid a tool its build skill names: the subagent follows the skill first, then undoes its work to obey the brief.

### The fix brief

- A finding of the final review, a failed eval run or a change the user asked for after trying the build becomes a fix brief: the object ID, the findings or the request word for word, and "change only what these name; test again until it passes".
- The final review's brief is in skill `final-review`.

## B. Doing one task

1. Load the skills the brief lists under Use.
2. **Check before you create.** If the brief gives an object ID, inspect it first (`tool_inspect`, `skill_inspect`, `agent_inspect`, `workforce_inspect`) and work on it. For a create, search by the name with the list tool (`tool_list`, `skill_list`, `agent_list`, `workforce_list`): an earlier attempt may have made it. If it exists, update it; never make a second one with the same name.
3. **Do only this task.** Do not change other objects, even to fix them (a Workforce task never edits its Agents' instructions), and create no object the task does not name: to look at real App data, use `action_run`, never a scratch Tool; a Tool you made by mistake, delete with `tool_discard` (over MCP there is none: name the Tool in the report for the user to delete on the Tools page). If something else is wrong, say so in the report.
4. Build it as the build skill says. **Check every fact at its source.** Before a price, a product or package name, a medical or policy claim goes into instructions, a Skill or a Check, find it with `brain_search` (or `brain_gather`) in the Company Brain and note the file. Never take a fact from the research note alone: it is a summary and can be wrong. The user's own answers in the brief count as a source. A fact you find in neither stays out; say so in the report.
   **A test reply is checked the same way before you call it invented.** The Agent searches the same files (its `search_knowledge` call in the `agent_test` result shows what it read), so a fact you did not expect may be in them. Search the Brain for the reply's own words ("soi da miễn phí 15 phút") before you remove it or forbid it. Never add a "do not say" list of facts to the instructions without that search: a forbidden true fact (a doctor's check before a treatment) is worse than a missing one.
5. **Test, then fix until it passes.** Test with the brief's test cases as inputs, using the test that build skill names (`tool_test` on 2–3 different inputs, `agent_test`, `workforce_test`). When a test fails, read why, fix the draft, and test again. A Skill has no test: check its body against the brief and report. After 5 failing tests of one object, stop: the next test is refused. Report the task failed, with what you tried and why the test still fails. The task is done only once the latest test passed on the current draft: a change after a passing test needs a new test. A write simulated with `fixable` true has not passed: do what its `reason` says; when it needs a test recipient the brief does not give, stop and report that, do not mark the task done.
6. If a tool returns an error, read its code and hint, correct the call and try again. After the same error twice, stop and report it.
7. **Report**, short and factual:

```text
Object: <name> (<ID>) <web_url>  created | updated | reused
Changed: <what you set or changed>
Tests: <each test with its input and result>
Sources: <each fact you wrote, with the Brain file it came from>
Not done: <anything you could not do or test, and why>
```
