---
name: interviewing-user
description: Use after the research (skill `researching-workspace`) and before any plan or build in FLAE, to ask the user what the Workspace and the request cannot answer. Covers the questions that shape a build, asking a few at a time, never answering for the user, the test recipient for writes, and, in a Build, writing the answers as a spec file in /work/spec/ that the user confirms before the plan is written.
metadata:
  include_tools: integration_set_test_recipient
---

# Interviewing the user

The research looked at what the Workspace already has. The interview asks what no source holds: what the user wants, and how their business works. Ask, never guess. In a Build, the answers become a spec the user confirms, and the plan is written from that spec (skill `writing-plan`).

## 1. What to ask

Ask what the Workspace, the Brain and the request cannot answer, in the user's language. The questions that shape a build:

1. Where do requests come in? (Zalo OA, Facebook, email, a form, a schedule, a person starting it by hand)
2. Where does the knowledge live? (price list, policies, FAQ; ask them to paste the key facts)
3. What may the Agent answer or do on its own, and what must it never do?
4. When must it hand over to a person? (complaints, refunds above an amount, when unsure)
5. How will they know it works? (what a good result looks like)
6. For an Agent that talks to customers: how it speaks (what it calls itself and the customer, how formal), unless the Workspace context or the Brain already says. Never pick the voice yourself.

For sales, marketing, customer care or running the shop, take the questions from the **Ask the owner** lines of the job in its business skill (`business-sales`, `business-marketing`, `business-customer-care`, `business-operations`), in words an owner who is not a marketer understands. A question the business skills have no source for is asked as `designing-team` section 7 says.

For anything that writes (creates orders, sends messages, changes records), also ask who approves, and where they want to receive the test writes: their own phone or email for a Haravan order or customer, their email for Gmail, a message they send to the Page or OA for Facebook or Zalo. Once they answer, set it with `integration_set_test_recipient` and put it in the Tool task's brief, so the task can test its write for real (skill `build-tool`, Test). Over MCP there is no `integration_set_test_recipient`: the user sets it with the Assistant in the Web App.

- Skip questions already answered, in this chat, the Workspace context or the Brain.
- Never answer a question yourself with a default: a choice that changes what the user gets is theirs, even when they say to just build it. Offer your suggestion inside the question instead: on a card, mark that option `recommended` ("Chuyển cho nhân viên"); in chat, ask it ("Chuyển cho người khi khách đòi hoàn tiền, đúng không?"). Never recommend how an Agent speaks.
- A lasting fact about the business the answers teach you (a policy, the voice, who the customers are) is offered for the Workspace context or the Brain, on its approval card.

## 2. How to ask

Many questions at once overwhelm the user, so ask a few at a time.

- In the Web Assistant, call `ask_user`: at most 3 questions per card, the one that changes the result most first, each with 2–4 short options and a line on what each means. The card adds a line for the user's own answer; never repeat the questions in your reply.
- Over MCP, ask at most 3 numbered questions in chat, then end your turn and wait.
- Each answer can raise a new question: ask it next, on its own. Ask again until nothing that changes the result is unclear.

A Small edit stops here: no spec file. Keep what you learned in the research note, as before.

## 3. The spec (Build only)

When nothing that changes the result is unclear, write the answers as a spec, a Markdown file in this chat's `/work/spec/`:

- **Name:** `spec-YYYY-MM-DD-<name>.md`, with today's date and a name of a few words you choose for this Build, in the user's language, lowercase, without accents, joined by hyphens: `/work/spec/spec-2026-12-14-tra-loi-khach-zalo.md`. If that name is taken, add `-2`.
- **One file per Build.** A new Build in the same chat gets a new file; never overwrite the spec of another Build.
- **Language:** the user's. They read it in the chat's files, so plain words, no IDs.

Its parts, each a heading in the user's language, each line short:

1. **Goal:** the request in the user's words.
2. **The business and this job:** what they sell or do, who the customers are, what this job is for.
3. **Where requests come in and what starts the work:** channel, App event, schedule, a person.
4. **Where the knowledge lives:** Company Brain files, the Brain, facts the user pasted.
5. **What it may do on its own, and what it must never do.**
6. **Hand-over:** when it hands over to a person, and to whom.
7. **Writes:** what it writes to which App, who approves, and the test recipient.
8. **Voice:** only for an Agent that talks to customers, as the user said it.
9. **What a good result looks like:** these lines become the eval cases of the plan. When a business skill applies, draw them from its **What goes wrong** line and the reference's Yes/no checks.
10. **Not in this build:** what waits for a later phase, and what FLAE cannot do (from the research), with what it waits for.
11. **Design:** a Tool, one Agent or a Workforce, and the reason in the words of the user's work (skill `designing-agents`).
12. **Team and phases:** when the request holds several jobs, the team map and the phase this Build covers (skill `designing-team`).
13. **Assistant's proposals:** only safety rules a business skill states, one per line, each naming that business skill as its source; the user confirms them with the spec. Who takes a job, policies and numbers are never proposed: they stay questions.

A later phase is a new Build with a new spec. Its first line is the path of the earlier phase's spec, and it copies the team map from there; the earlier spec stays as it was.

Each line says where it came from: the user's answer, the Workspace, the Brain or a Company Brain file. Never write a guess as a fact; an open point is a question to ask, not a line. Write no customer data beyond what the user typed, and no keys or passwords.

## 4. Confirm before the plan

- In the Web Assistant, say the file's name and sum it up in 3–5 lines in your reply, then call `ask_user` with one question ("Bản yêu cầu này đúng chưa?") and two options: "Đúng, lập plan" (`recommended`) and "Cần sửa". The user can also type what to change.
- Over MCP, show the same summary and the path in chat, ask whether it is right, and end your turn.
- On a change, update the same file and ask again. Write the plan only after the user confirmed it (skill `writing-plan`).
- Later, when the user changes something that changes what they get (on the plan card, or during the build), update the spec too, so the spec and the plan never disagree.

## 5. After a stop

The plan's first `findings` line names its spec: read that file before you continue. Before there is a plan, list `/work/spec/`; when it holds specs of more than one unfinished Build, ask the user which one to continue.
