---
name: planning-big-task
description: Use when the owner wants work handed to an Agent or a Workforce as a task, either one piece of work (send a quote to one customer, write one report) or the same work over a list of items (calling 1,000 customers for a survey, reminding unpaid invoices, posting for a month) with a result per item, a goal and a report at the end. Covers what to ask, writing the task description, choosing the runner and filling its inputs, trying a big task on a few items and asking to start, which waits on the owner's click on the approval card.
metadata:
  include_tools: big_task_list big_task_create big_task_update big_task_add_items big_task_plan big_task_test big_task_start big_task_pause big_task_resume big_task_stop big_task_read big_task_results workforce_list brain_files_list
---

# Planning a task

Over MCP there are no `big_task_*` operations, so you start neither kind of task: the user does it in the Web App, where Campaigns must be on for the Workspace. A big task: on the Campaigns page (Operations group of the sidebar). A small one-off task: **Assign work** on the Tasks page, which opens the Assistant. You can still write the description for them to paste (section 1b).

Every task you assign is a draft the owner can read and edit before it runs. A **small task** is one piece of work, run once. A **big task** is the same work over many items, each done the same way, at a pace, with a result per item and one report at the end. Both have one description, a runner (an Agent or a Workforce) and the runner's inputs. When the owner agrees, you call `big_task_start`: the call stops on an approval card and nothing runs until the owner clicks Approve on it. You never start it without that click.

## 1. Ask only what you cannot infer

- The work: what is done (call and ask X, send Y, write Z).
- Items, for a big task: where the list is (a file the customer attached, in `/work/uploads/`, with the phone or name column) or that an Automation adds them.
- Results: what to record. Prefer a fixed choice or yes/no over free text, because only those can be counted. A small task may record nothing.
- Goal, for a big task: how many items must have what result, for example "300 answers". Ask whether the run should stop when it is met.
- Hours and pace, for a big task: for calls, the days and hours they may happen in (within 08:00-20:00; leave `windows` out for the default, Monday to Saturday 09:00-11:30 and 14:00-17:30). Without a voice step, items run at any time: ask for hours only if the owner wants them. Also how many at once (at most 20 without a voice step) and how many tries per item.
- Report: whether the owner wants a report at the end, in what form and per what. Save the words as the report request.

Do not interview the owner field by field: ask only for what is missing, then write the description yourself (next section).

## 1b. Write the description

`brief` is one Markdown text in the owner's language, with no fixed sections. Write what you know, in any order that reads well:

- What to do, in the first sentence: the Tasks list shows it as the task's goal.
- What to record: one bullet per result, the name in bold, then the options, and "(không bắt buộc)" when it may stay empty. For example `- **Mức hài lòng**: Hài lòng, Bình thường, Không hài lòng` and `- **Ghi chú** (không bắt buộc)`. FLAE reads the result columns and the goal from the whole text.
- The target, if any, as a sentence: "Đủ 300 khách trả lời thì dừng".
- Anything else the owner said about this task.

How the work is done (tone, rules, what to say) belongs in the runner's prompt, not in the description. When the runner lacks it, propose a change to its prompt with `agent_update_draft` or `workforce_update_draft`. Do not put it in the description.

A list or reference file the customer attached is under `/work/uploads/`: read it there. Do not paste file contents into the description.

Reference documents the runner reads while it works (a price list, a policy) are related files: Company Brain files, attached with `file_ids`, the Brain source ids that `brain_files_list` gives. Only files the runner can read are accepted. A runner that talks with customers (a call, or a chat with a customer) reads Public files only, so it never repeats an Internal one to them; other runners read Public and Internal files. A file above that is refused with `FILE_NOT_READABLE_BY_AGENT` and its level: tell the owner to make it Public in Company Brain, or to attach another file. A file only in this chat cannot be attached: suggest the owner uploads it to Company Brain › Sources.

## 2. Plan

Call `big_task_plan` with the goal in the owner's words and, for a big task, the list path. It reads the list (headers, phone and name mapping, rows, invalid rows, repeats), proposes result columns and a goal, and lists the published Agents and Workforces (`runners`), each with its input variables. It shows no phones or names. Show the owner the columns and the goal and fix them with them.

## 3. Choose the runner, reuse before you build

If a runner from `big_task_plan` already does the work, use it: set `agent_id` for an Agent or `workforce_id` for a Workforce, never both. A call needs a Workforce whose first step is a voice Agent. Otherwise build one with `workforce_create`, `agent_create` and `skill_create` (skills `build-workforce`, `build-agent` and `build-workspace-skill`).

## 3b. Inputs

The runner's input variables are listed with it. Every required input without a default needs a source, or the task cannot start (`BIG_TASK_INPUT_MISSING` names it):

- A big task: map each input to a list column with `input_mapping`, as `{"store": "{{item.cua_hang}}"}`. Only plain columns of the list, or `{{item.name}}` for its customer name column; never the phone.
- A small task: give each input its value from the conversation with `input_values`, as `{"customer_name": "Công ty Minh Long", "quantity": 200}`. A value must fit its type (number, date as YYYY-MM-DD, one of a choice's options).

When a required input has no source, ask the owner. Never invent a value.

## 4. Create, try

1. `big_task_create` with the title, description, `file_ids` (Brain source ids), runner, and either the list `path` with `input_mapping` (a big task) or `input_values` (a small task), plus hours and report request for a big task. Leave `output_spec` and `goal` out: create reads them from the description (a big task is refused with the reason when it cannot, so fix the description). Send `output_spec` only when the owner named exact columns. Use `big_task_update` for changes while it is a draft.
2. A big task only: `big_task_add_items` for more lists, then `big_task_test`, which runs the runner for real on the first items on the simulated line: nothing is sent and no real attempt is counted. Show the owner the outputs for each item. Fix the runner and test again until they are right. A small task has no trial: its one run is the real work, so the owner checks the draft page instead.

## 5. Hand over

Tell the owner the task is ready (`web_url`): they can read and edit the description and the inputs on its draft page. Check the plan with them: the description, the goal, the result columns, the runner (with its link), the inputs, and for a big task the number of items with how many rows were invalid or repeated, the hours, the tries per item and the report request. When they agree, call `big_task_start`. It stops on an approval card that shows the plan; the owner's click on Approve starts it, and nothing is sent before that click. If they want it later, set its start time with `big_task_update` first. After it runs, answer questions about it with `big_task_read` and `big_task_results`.

Examples the owner may give: "gửi báo giá 200 áo cho Công ty Minh Long qua email chị Hằng"; "gọi khảo sát 1.000 khách sau mua, cần ít nhất 300 câu trả lời, làm báo cáo theo từng sản phẩm có biểu đồ"; "nhắc 200 hóa đơn chưa thanh toán qua Zalo, mỗi hóa đơn nhắc tối đa 2 lần"; "mỗi ngày đăng một bài Facebook trong 30 ngày".
