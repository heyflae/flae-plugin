# Four Workforce patterns

Read this after `designing-agents` section 4 gave a reason for a Workforce. Pick the simplest pattern that satisfies the reason. The edge types and mappings are in skill `build-workforce`.

## Sequence

**When:** steps must always run in this order, whatever anyone decides.

```text
Start → Tool A → (approval) Tool B → Tool C
```

Every arrow is `NEXT_STEP`. Steps without judgment are Tools. Put an Agent in only where a step needs judgment, and map its output into the next step.

**Fails when:** a step errors, which stops the steps after it; the first Tool must fail before anything was sent or written, so check the data first. An approval belongs before the first step that writes.

**Example:** an application is approved → a Tool makes the contract → a manager approves it → a Tool sends it. No Agent. Without the second approval, it is one Tool.

## Parallel, then Join

**When:** two or more independent parts, each long.

```text
          ┌→ Agent: flights, hotels ─┐
Start → … ┤                          ├→ Join → Agent: writes the offer
          └→ Agent: visa rules ──────┘
```

Several `NEXT_STEP` edges out of one node run side by side. The Agent after the Join is the only one that writes the result, and usually the last Agent. When a mistake is costly, this same Agent first opens each source and corrects what the research got wrong; it did none of the research, so it is a fair checker.

**Fails when:** a branch fails: the Join passes on the rest and does not say so. The writer's instructions list the parts to expect and tell it to name a missing one, never to fill it in. All branches share the time limit of the run, so give each a limit on how much it reads.

**Example:** a trip offer: flights, hotels and visa rules come from different websites, and one Agent writes the offer.

## Check

**When:** a wrong result is costly and there is something to check it against.

*Always check:*

```text
Agent: writes → Agent: checks → result
```

`NEXT_STEP` into the checker, which reads the draft in the conversation. The writer returns only the draft and the source of every fact in it (links, record codes, the rule it follows), without arguing for it, and the checker has the Tool that opens them. It returns the final version, with a list of what it could not confirm. It corrects or removes a wrong fact; it never invents a new one.

*Let the writer redo it:*

```text
Agent: writes ⇄ Agent: checks   (DELEGATE, limit 2)
```

The writer calls the checker, corrects the draft, and writes the final version itself with the open points.

**Fails when:** the draft argues its case and the checker agrees with it, or there is no source to open. Never draw an edge back from the checker to the writer: at its limit the branch ends and no result comes out.

**Example:** every line of a quote is opened in the price list, or every figure of a report at its link, before it goes out.

## Manager

**When:** the parts needed differ from request to request, and one voice answers.

```text
Agent: manager ⇄ Agent: specialist A
               ⇄ Agent: specialist B      (DELEGATE)
```

**Fails when:** the manager passes too little: a specialist sees only the task and its inputs. Write in each edge when to call and what to pass. If the manager calls every specialist every time, it is a Sequence or Parallel.

**Example:** an account assistant that asks a stock specialist or a debt specialist, depending on the question.
