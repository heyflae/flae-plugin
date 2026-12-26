# Tool graph: nodes, Variables and shape rules

Read this before writing a Tool graph with `tool_update_draft` or changing one with `tool_patch_draft`. Always start from the graph `tool_inspect` returns and keep its Input and Output nodes.

## Shape

- Nodes and edges form **one straight chain**: exactly one Tool input node, then zero or more steps, then exactly one Tool output node. Branching and looping live **inside** `BRANCH` and `LOOP` nodes (below), never in the edges.
- Each edge goes from one node (`source`) to the next (`target`). Every node has at most one edge in and one edge out, and every node is on the chain. No forks, cycles or second Output.
- To add a step to a saved draft, use `insert_node` with `tool_patch_draft` (below): it splices the edges for you. In a whole draft, replace the edge `a → b` with `a → new` and `new → b`.

## Node fields

- `id`: stable and opaque; never change an existing one. New steps get a new id, such as their key.
- `kind`: one of the kinds below.
- `label`: the name shown on the canvas, in the user's language ("KiotViet: Tra đơn").
- `key` (steps only): lowercase snake case, unique in the Tool, not starting with two underscores. Templates use it: `{{steps.<key>.output…}}`.
- `position`: required on every node. Keep existing positions; place a new step at x = its index in the chain × 320, y = 0, and move the Output node to the end.
- `fixed`: true on the Input and Output nodes, as `tool_inspect` returns them.
- `config`: depends on the kind.

## Kinds

**TOOL_INPUT**: the entry. Its fields are the Tool's input schema; read them as `{{input.<name>}}`. Config is empty.

**INTEGRATION_ACTION**: calls one catalog action.
- `config.action_key`: the action key from `catalog_search`.
- `config.input`: an object with a value for each action parameter, usually a template (`"{{input.thread_id}}"`). Every required parameter of the action needs a non-empty value.
- Output: the action's output schema (`catalog_get_action` with its key), read as `{{steps.<key>.output.<field>}}`.
- An action that writes makes the Tool a write Tool: every real run asks a person first.

**LLM**: one model call.
- `config.model`: a model key from `catalog_search` with the model kind (pick one that is available).
- `config.prompt`: non-empty text with templates, in the language the output should be in. Say exactly what to produce: its length and format, and what to output when the input lacks something, instead of a guess. Name the input fields it uses. With `config.output_schema`, describe each field in the schema; the prompt says how to decide the values.
- `config.output_schema` (optional): a JSON Schema of type object. With it, the step's output is that object (`{{steps.<key>.output.<field>}}`); without it, the output is `{{steps.<key>.output.text}}`.
- `config.temperature` and `config.max_tokens` (1 to 16384) are optional.

**HTTP_REQUEST**: calls an HTTPS API that no catalog action covers. Prefer a catalog action whenever one exists.
- `config.method`: `GET`, `POST`, `PUT`, `PATCH` or `DELETE`. Any method but GET is a write: the Tool becomes a write Tool and a real run asks a person first (`config.require_approval`, default true).
- `config.url`: an `https://` URL, templates allowed (`"https://api.example.vn/v1/orders/{{input.order_code}}"`). Internal addresses are refused.
- `config.query`, `config.headers`: lists of `{key, value}`, values may be templates. Do not set Authorization or Content-Type: they are added.
- `config.auth`: `{"type": "none"}`, or `bearer` / `api_key` / `basic` with `credential_id` from `credential_list` (`api_key` also takes `in`: `header` or `query`, and `name`, default `X-API-Key`; `basic` takes `username`). Never put a token value anywhere in a step, a prompt or a message. No token fits: ask the person to create one (Tạo token in the step, or `create_url`); a token only goes to its `allowed_host`; an old token with no `allowed_host` cannot be used when a variable decides the URL's host.
- `config.body` (not for GET): `{"type": "json", "mode": "fields", "fields": [...]}` by default, where each field is `{key, type, value}` with `type` `string`, `number`, `boolean`, `array` (value: one variable holding a list) or `object` (`fields` instead of `value`, up to 3 levels). A value that is exactly one `{{…}}` keeps the variable's type. `type` `form` takes flat fields; `{"type": "json" | "text", "mode": "raw", "raw": "…"}` is for bodies fields cannot express (write text variables inside quotes, other variables bare). People read and edit fields more easily: use them.
- `config.timeout_s` (1 to 60, default 30), `config.retries` (0 to 3, default 1; POST and PATCH retry only when the request was never sent), `config.fail_on_error_status` (default true), `config.keep_fields` (body fields to keep; default all).
- Output: `{{steps.<key>.output.status}}`, `{{steps.<key>.output.headers}}`, `{{steps.<key>.output.body.<field>}}`. Run errors: `HTTP_<status>`, `HTTP_NETWORK`, `HTTP_TIMEOUT`, `HTTP_URL_BLOCKED`, `HTTP_RESPONSE_TOO_LARGE`, `HTTP_REDIRECT_REFUSED`, `HTTP_TOO_MANY_REDIRECTS`, `HTTP_BODY_INVALID`, `HTTP_CREDENTIAL_HOST`.

**APIFY_ACTOR**: runs one scraper of the Apify Store, on the Workspace's own Apify account or paid in Credits, and returns its rows. Read the scraper with `apify_get_actor` first.
- `config.actor`: `{id, key, title}`, copied as they are. `config.account`: `own` with `config.credential_id` the token in `credential_list` whose `allowed_host` is `api.apify.com`, or `flae` (Credits) with `credential_id` null. The skill ("Who pays for the scraper") says which.
- `config.input`: an object of field name to value, templates allowed. Start with every field that has an `initial`, as it is. Fill search words, places and links from the Tool's inputs or the user's request. `example` is the author's sample text and `default` is what the scraper uses when you leave the field out: never copy either. Leave out fields you do not need.
- `config.required`: the names of the fields whose `required` is true, and those in `required_left_out` (fields that did not fit in the answer: ask the user what goes in them, or pick another scraper). `config.link_fields`: the names of the fields whose `kind` is `links`; their value is a list of URLs, or one variable that holds such a list.
- Put a whole list (search words, places, links) into one run when the field takes one. Do not put this step in a Loop per item: each item is a run of its own, slower and paid separately.
- `config.max_charge_usd`: the most one run may cost, in USD also on Credits, 0.01 to 10, default 0.5, not under the scraper's `min_charge_usd`. The Tool has its own cap, `apify_max_usd` in the runtime config (default 2, at most 20): it adds up the caps of all runs one Tool run starts, failed ones too.
- `config.max_items`: rows read back, 1 to 200, default 50. It does not make the scraper do less: for that, lower the scraper's own amount field, and keep it small for the first test. `config.timeout_s`: 1 to 110, default 90.
- `config.require_approval`: false for a scraper with `recommended` true, else true. Any scraper not recommended, or with `require_approval` true, counts as a write, and only the user turns the approval off.
- `config.keep_fields` (optional): the row columns to keep; default all.
- Output: `{items, count, has_more, run_id, run_url}` (`run_url` is null on Credits); a column is `{{steps.<key>.output.items[0].<column>}}`. `items` may be empty: that is a success. Take the column names from `sample_rows` or from a real test, never from a guess.
- Run errors: `APIFY_INPUT_INVALID` (fix the input), `APIFY_TIMEOUT`, `APIFY_NO_TIME` and `APIFY_RESULT_TOO_LARGE` (ask the scraper for less), `APIFY_BUDGET` (the Tool's cap is reached), `APIFY_CREDENTIAL_MISSING`, `APIFY_AUTH` and `APIFY_PAYMENT` (the user fixes the token or the Apify account), `APIFY_ACCOUNT_BUSY` (other runs fill the Apify account, nothing was started), only on Credits `APIFY_CREDITS` (too few Credits left: tell the user, never lower a cap), `APIFY_NOT_ON_CREDITS` (ask the user: their own account or another scraper), `APIFY_ORG_BUSY` (the Organization runs 5 scrapers already) and `APIFY_PLATFORM_UNAVAILABLE` (Credits cannot run scrapers for now), `APIFY_ACTOR_UNAVAILABLE` and `APIFY_RUN_FAILED` (check the input once, then try another scraper), `APIFY_UNAVAILABLE`, `APIFY_RUN_UNCERTAIN` and `APIFY_RUN_UNREAD` (the Test section of the skill says when to run again).

**BRANCH**: runs the first body whose condition is true.
- `config.branches`: 1 to 10 entries `{id, label, condition, steps}`. `id` matches `^[a-z_][a-z0-9_]*$`, is unique in the block and is not `default`. `condition` is a template using the operators below, e.g. `"{{steps.classify.output.tag == 'refund'}}"`; it is non-empty. `steps` is an ordered list of step nodes.
- `config.default`: `{label, steps}`, runs when no condition is true; `steps` may be empty.
- Conditions are tested top to bottom; the first true one runs.
- Output: `{"branch": "<id>" | "default", "result": <output of the last step that ran, or null>}`, read as `{{steps.<key>.output.result…}}`.

**LOOP**: runs its body once per item of a list.
- `config.items`: a template that must resolve to a list (else the run fails with `LOOP_ITEMS_NOT_ARRAY`).
- `config.mode`: `sequential` (default) or `parallel`; `config.concurrency` 1 to 10 (default 5, parallel only); `config.max_items` 1 to 500 (default 100; a longer list fails with `LOOP_TOO_MANY_ITEMS`, nothing is cut).
- `config.on_item_error`: `fail` (default; the first failed item fails the run) or `skip` (that item's result is `{"error": {code, message}}` and the loop goes on).
- `config.steps`: ordered body steps. Inside, `{{steps.<loop_key>.item}}` is the current item and `{{steps.<loop_key>.index}}` its 0-based position.
- Output: `{"items": [<last body step's output for each item, in order>]}`.

**SUB_TOOL**: calls another Tool of the same workspace.
- `config.tool_id`: the other Tool's id (`tool_list`). It runs its **active published version**; a Tool with no published version cannot be called. A Tool cannot call itself, directly or through others.
- `config.input`: values for the other Tool's input fields (`tool_inspect` shows them); every required one needs a value.
- Output: the other Tool's output object.
- Publishing pins the child's version, so the parent does not change when the child is republished.

**Blocks and bodies:** a body step may be `INTEGRATION_ACTION`, `LLM`, `HTTP_REQUEST`, `APIFY_ACTOR`, `SUB_TOOL`, `BRANCH` or `LOOP`; never Input or Output. Blocks nest at most 3 deep. A Tool can call Tools at most 3 levels deep. Step keys are unique across the whole Tool, bodies included. Bodies are plain lists: no `edges`, and `position` is ignored. A write step anywhere inside a block or sub-tool makes the Tool a write Tool; the one approval comes before the first top-level step that writes (a block counts as a write step), and it is approve or reject only.

**TOOL_OUTPUT**: the end.
- `config.bindings`: an object with one entry per output field, usually a template. The result must match the Tool's output schema.
- The result keeps only the fields the output schema declares, also inside objects and the `items` of an array; everything else is dropped. That is how you trim a list: graphs have no map or filter, so bind the whole list and declare the item properties the caller needs. A lookup of products binds `{"products": "{{steps.chi_tiet.output.items}}"}` and declares `products` as an array of `{id, title, variants: array of {id, title, price, inventory_quantity}}`; the SEO, media and description of each product are left out. An object schema with no `properties`, or with `additionalProperties: true`, keeps all its fields, and an array with no `items` keeps its items whole.
- Bind each field straight to the step that has it, never through an LLM step that copies them. After a Branch, read the branch's `result` and give a fallback for when it is null or the field is missing: `{"ma_don": "{{steps.co_don.output.result.order.name ?? ''}}", "tong_tien": "{{steps.co_don.output.result.order.total_price ?? 0}}"}`.

## Variables (templates)

- `{{input.<name>}}` reads a Tool input; `{{steps.<key>.output.<path>}}` reads the output of a step that runs **earlier** in the chain. A later step or an unknown key is an error.
- Scope: a body step sees everything visible where its block sits, the loop's `item` / `index`, and earlier steps of its own body. After a block, only the block's own output is visible (`{{steps.<block_key>.output…}}`); steps inside a body are not (`TEMPLATE_OUT_OF_SCOPE`).
- Paths use dots and list indexes: `{{steps.thread.output.messages[0].snippet}}`.
- Text and templates mix: `"Tóm tắt email: {{steps.thread.output.snippet}}"`.
- A field that is one template on its own keeps the value's type (a number stays a number, an object stays an object).
- Operators: `==`, `!=`, `<`, `<=`, `>`, `>=`, `&&`, `||`, `!`, parentheses, and `??` for a value that may legitimately be missing. No functions, no map or filter, no code.

## Schemas

- The input and output schemas are JSON Schema objects: type object, a properties map, and a required list.
- Give every property a description; the Agent reads the input descriptions to fill the call.
- The output schema also picks what the Tool returns: an undeclared field, at any depth, is not in the result (see TOOL_OUTPUT).
- The input name approval_reason is reserved: the platform adds it to write Tools.

## Example: a thread summary

Input thread id → Gmail get thread → LLM summary → Output `summary`.

```json
{
  "nodes": [
    {"id": "tool-input", "kind": "TOOL_INPUT", "label": "Tool input", "position": {"x": 0, "y": 0}, "config": {}, "fixed": true},
    {"id": "thread", "kind": "INTEGRATION_ACTION", "key": "thread", "label": "Gmail: Lấy thread",
     "position": {"x": 320, "y": 0}, "config": {"action_key": "gmail.get_thread", "input": {"thread_id": "{{input.thread_id}}"}}},
    {"id": "summary", "kind": "LLM", "key": "summary", "label": "Tóm tắt",
     "position": {"x": 640, "y": 0},
     "config": {"model": "<a model key>", "prompt": "Tóm tắt thread email sau trong 3 câu:\n{{steps.thread.output.messages}}"}},
    {"id": "tool-output", "kind": "TOOL_OUTPUT", "label": "Tool output", "position": {"x": 960, "y": 0},
     "config": {"bindings": {"summary": "{{steps.summary.output.text}}"}}, "fixed": true}
  ],
  "edges": [
    {"id": "e0", "source": "tool-input", "target": "thread"},
    {"id": "e1", "source": "thread", "target": "summary"},
    {"id": "e2", "source": "summary", "target": "tool-output"}
  ]
}
```

## Example: route, then loop

Input → Gmail get thread → Branch "route" (refund: LLM summary; otherwise: LLM reply) → Loop "each_item" over the thread's messages (LLM classify) → Output.

`<a model key>` is a placeholder: replace it with a real model key from `catalog_search`. The Tool's input schema must declare every `input.*` field the graph reads, here thread_id and kind (both strings, with descriptions, both required):

```json
{"type": "object", "required": ["thread_id", "kind"], "properties": {
  "thread_id": {"type": "string", "description": "Gmail thread id"},
  "kind": {"type": "string", "description": "Request type, e.g. refund"}}}
```

The graph:

```json
{
  "nodes": [
    {"id": "tool-input", "kind": "TOOL_INPUT", "label": "Tool input", "position": {"x": 0, "y": 0}, "config": {}, "fixed": true},
    {"id": "thread", "kind": "INTEGRATION_ACTION", "key": "thread", "label": "Gmail: Lấy thread",
     "position": {"x": 320, "y": 0}, "config": {"action_key": "gmail.get_thread", "input": {"thread_id": "{{input.thread_id}}"}}},
    {"id": "route", "kind": "BRANCH", "key": "route", "label": "Phân loại", "position": {"x": 640, "y": 0},
     "config": {
       "branches": [
         {"id": "refund", "label": "Hoàn tiền", "condition": "{{input.kind == 'refund'}}",
          "steps": [{"id": "llm_summary", "kind": "LLM", "key": "llm_summary", "label": "Tóm tắt",
                     "position": {"x": 0, "y": 0},
                     "config": {"model": "<a model key>", "prompt": "Tóm tắt yêu cầu hoàn tiền:\n{{steps.thread.output.messages}}"}}]}
       ],
       "default": {"label": "Còn lại",
         "steps": [{"id": "llm_reply", "kind": "LLM", "key": "llm_reply", "label": "Soạn trả lời",
                    "position": {"x": 0, "y": 0},
                    "config": {"model": "<a model key>", "prompt": "Soạn trả lời:\n{{steps.thread.output.messages}}"}}]}
     }},
    {"id": "each_item", "kind": "LOOP", "key": "each_item", "label": "Mỗi tin nhắn", "position": {"x": 960, "y": 0},
     "config": {
       "items": "{{steps.thread.output.messages}}", "mode": "sequential", "max_items": 100, "on_item_error": "skip",
       "steps": [{"id": "llm_classify", "kind": "LLM", "key": "llm_classify", "label": "Phân loại",
                  "position": {"x": 0, "y": 0},
                  "config": {"model": "<a model key>", "prompt": "Phân loại tin nhắn:\n{{steps.each_item.item}}"}}]
     }},
    {"id": "tool-output", "kind": "TOOL_OUTPUT", "label": "Tool output", "position": {"x": 1280, "y": 0},
     "config": {"bindings": {"summary": "{{steps.route.output.result.text}}", "labels": "{{steps.each_item.output.items}}"}}, "fixed": true}
  ],
  "edges": [
    {"id": "e0", "source": "tool-input", "target": "thread"},
    {"id": "e1", "source": "thread", "target": "route"},
    {"id": "e2", "source": "route", "target": "each_item"},
    {"id": "e3", "source": "each_item", "target": "tool-output"}
  ]
}
```

## Changing a draft: `tool_patch_draft`

Once a draft is saved, change it with `tool_patch_draft`: `tool_id` and `changes`, a list applied in order. Each change has an `op`:

| `op` | Fields | What it does |
|---|---|---|
| `set_input` | `name`, `json_schema`, `required` | Adds or changes one input property. A new one needs `json_schema` (with a `description`); left out, the current one is kept. `required` true or false; left out, unchanged. |
| `remove_input` | `name` | Removes the input and its place in `required`. |
| `set_output` | `name`, `json_schema`, `binding`, `required` | Adds or changes one output field and its Output binding. A new field needs both `json_schema` and `binding`; left out, each is kept. |
| `remove_output` | `name` | Removes the field and its binding. |
| `set_node` | `node_id`, `config`, `label` | Sets one node's whole `config`, its `label`, or both, by id. The id may be a step inside a Branch or Loop body. |
| `insert_node` | `after`, `node`, `body` | Inserts `node` (`id`, `kind`, `label`, `key`, `config`) after the node `after`, on the top-level chain or inside the body that holds `after`. To put the first step in a body, give the Branch or Loop as `after` and `body`: a branch id, `default`, or `steps` for a Loop. |
| `remove_node` | `node_id` | Removes a step; on the top-level chain its neighbours are joined. |
| `set_runtime_config` | `runtime_config` | Replaces the whole runtime config (`timeout`, `retry_policy`, and `apify_max_usd`, the most USD one run of the Tool may spend on Apify). |

- `config` is the step's whole config: copy it from `tool_inspect` and change what you need. For a Branch or Loop, leave the body steps out: a Loop config without `steps`, a branch without `steps` (matched by its id) and a Branch config without `default` keep the ones there. Change a body step with its own id.
- The top-level chain stays one line: `insert_node` and `remove_node` keep its edges right, so you never send edges. Positions are set for you.
- A change that names a node or field the draft does not have fails the whole call: nothing is saved, and the error lists the ids or fields there are.
- The answer has `issues`, the saved draft's graph issues (below). Fix them with another patch.

Fix one step's mapping (the Gmail thread id was read from the wrong field):

```json
{"tool_id": "<id>", "changes": [
  {"op": "set_node", "node_id": "thread",
   "config": {"action_key": "gmail.get_thread", "input": {"thread_id": "{{steps.find.output.messages[0].threadId}}"}}}
]}
```

Add a step and return what it gives:

```json
{"tool_id": "<id>", "changes": [
  {"op": "insert_node", "after": "summary",
   "node": {"id": "title", "kind": "LLM", "key": "title", "label": "Đặt tiêu đề",
            "config": {"model": "<a model key>", "prompt": "Đặt một tiêu đề ngắn cho tóm tắt:\n{{steps.summary.output.text}}"}}},
  {"op": "set_output", "name": "title", "json_schema": {"type": "string", "description": "Tiêu đề ngắn"},
   "binding": "{{steps.title.output.text}}"}
]}
```

## Issue codes

`tool_update_draft` and `tool_patch_draft` return the saved draft's issues in `issues`; `tool_test` on an invalid graph returns an error listing them. Most carry the node id they are about; issues about the whole graph or a schema have none.

| Code | Fix |
|---|---|
| `MISSING_INPUT`, `MISSING_OUTPUT` | Put back the Input or Output node from `tool_inspect` |
| `GRAPH_NOT_LINEAR` | Make the edges one chain from Input to Output |
| `NODE_KIND_UNSUPPORTED` | Use only the kinds above |
| `INVALID_KEY`, `DUPLICATE_KEY` | Give the step a unique snake case key |
| `ACTION_UNKNOWN` | Take the action key from `catalog_search` |
| `PARAM_MISSING` | Give the required parameter of the action or scraper a value |
| `MODEL_UNKNOWN`, `PROMPT_EMPTY`, `LIMIT_OUT_OF_RANGE` | Fix the LLM step's model, prompt or token limit |
| `SCHEMA_INVALID` | Make the schema a JSON Schema object with type object |
| `TEMPLATE_INVALID` | Fix the `{{…}}` syntax |
| `TEMPLATE_FORWARD_REF` | Refer only to steps that run earlier |
| `TEMPLATE_OUT_OF_SCOPE` | Read only what is visible: a block's own output, never a step inside a body from outside it |
| `RESERVED_INPUT_NAME` | Rename the input |
| `BRANCH_EMPTY` | Give the Branch at least one branch |
| `CONDITION_EMPTY` | Give every branch a condition |
| `LOOP_ITEMS_EMPTY` | Set the Loop's `items` template |
| `NESTING_TOO_DEEP` | Nest blocks at most 3 deep |
| `SUB_TOOL_UNKNOWN` | Use the id of a Tool in this workspace (`tool_list`) |
| `SUB_TOOL_NOT_PUBLISHED` | The called Tool needs a published version; ask the person to publish it |
| `SUB_TOOL_CYCLE` | A Tool cannot call itself, even through other Tools |
| `HTTP_URL_INVALID` | Give the HTTP step an `https://` URL |
| `HTTP_BODY_INVALID` | Fix the body: field types, nesting deeper than 3, or `{{…}}` that does not close |
| `HTTP_AUTH_INVALID` | Use an auth `type` and fields listed above |
| `HTTP_CREDENTIAL_MISSING` | Pick a token from `credential_list`, or ask the person to create one |
| `HTTP_CREDENTIAL_HOST` | The URL's host is outside the token's `allowed_host`: use another token or URL |
| `APIFY_ACTOR_BLOCKED` | Publish only: FLAE cannot run this scraper; pick another one |
| `APIFY_ACTOR_INVALID` | Copy the actor's `id`, `key` and `title` from `apify_get_actor` |
| `APIFY_ACCOUNT_UNSUPPORTED` | Scrapers cannot be paid in Credits now: ask the user before you set the step's `account` to `own` |
| `APIFY_NOT_ON_CREDITS` | Publish only: this scraper does not run on Credits; ask the user: their own Apify account or another scraper |
| `APIFY_CREDENTIAL_MISSING` | Pick the `api.apify.com` token from `credential_list`, or ask the person to press **Nối Apify** in the step |
| `APIFY_INPUT_INVALID` | Make the step's `input` an object of field name to value |

Branch ids that break the rule use `INVALID_KEY`; a Loop mode, on_item_error or number out of range, or more than 10 branches, uses `LIMIT_OUT_OF_RANGE`.

Run-time codes in a test result's error: `LOOP_ITEMS_NOT_ARRAY` (`items` did not resolve to a list), `LOOP_TOO_MANY_ITEMS` (more than max_items), and for a sub-tool `SUB_TOOL_UNKNOWN`, `SUB_TOOL_NOT_PUBLISHED`, `INVALID_TOOL_INPUT` (its input does not fit the called Tool) and `NESTING_TOO_DEEP` (Tools called more than 3 levels deep).
