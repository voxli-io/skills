# Writing and editing Nodes tests

Read when: creating or updating a test in a scenario with format `graph`.

Check the format with `get_scenario_tests`. To start a new Nodes scenario,
use `create_scenario` with `format: "graph"`. Each scenario uses one format.
`create_test` and `update_test` save immediately and return the saved graph,
as `get_test` shows it. They work with saved tests even when the editor is closed.

## Create a test

Give `create_test` the scenario ID, name, description and an `instruction`
object like this one. Leave `assertions` empty. Checks in the graph become
the test's assertions.

```json
{
  "nodes": [
    {"id": "new:ask", "kind": "customer", "text": "Where is my order?"},
    {"id": "new:reply", "kind": "bot", "text": "Asks for the order number"},
    {"id": "new:verify", "kind": "check", "text": "The agent asks for the order number before sharing order details.", "severity": "blocker", "attachedTo": ["new:reply"]}
  ],
  "edges": [{"source": "new:ask", "target": "new:reply"}]
}
```

Start with a customer. Alternate customer and bot steps. Give the customer
a realistic goal and describe what the bot should do. An optional final
`end` can state when to stop and cap bot replies with `replyLimit` from 1 to 50.
Attach at most one `info` node to each customer or bot step for facts the tester
knows. Attach checks to bot or end steps. Use a blocker for the core requirement.
Other severities are `medium` and `low`. Keep checks specific and observable.
Only conversation steps use edges. Leave coordinates out for automatic layout.

## Edit a saved path

Read `get_test` first. Pass its `id` as `test_id` and a list of `changes` to
`update_test`. Omit `instruction` or leave it empty.
This example uses a placeholder for the existing bot ID.

```json
[
  {"operation":"insert_after","id":"BOT_ID","nodes":[
    {"id":"new:number","kind":"customer","text":"Give order number NS-1"},
    {"id":"new:status","kind":"bot","text":"Gives the order status"}
  ]},
  {"operation":"add_check","attached_to":"new:status","text":"The agent gives a status for order NS-1.","severity":"blocker"}
]
```

Changes run in order and save together. Use unique `new:` IDs and refer to
them in later changes. The response maps them to saved IDs in `new_node_ids`
and returns the saved graph, so the next edit can start from it. Changes apply
to the latest saved graph. If one names a node that is gone, the save fails:
read the test again, check the user's intent against it and rebuild the edits.

- `update_node` takes an `id` and the fields to change. Use `text`, check
  `severity`, info `title`, or end `replyLimit` or `clear_reply_limit: true`.
- `insert_before` and `insert_after` take a step `id` and a list of `nodes`.
  At a split, use `insert_before` on the next step of the intended path.
- `add_check` and `add_info` take `attached_to` (one step ID), `text`, an
  optional new `id` and the applicable `severity` or `title`.
- `move_attachment` takes the note's `id` and its new `attached_to` step ID.
- `remove_node` takes an `id`. It reconnects adjacent steps and drops notes
  left without a step. Move any notes you want to keep first.

## Variants

Read the main test to find the bot step where the customer can respond
differently. Use `create_test` with `parent_test_id` and a graph containing
only the new path. Add an edge from the main bot ID to the first new customer,
and optionally an edge back to a later compatible main step. Up to three
variants can leave a bot step. A variant cannot branch again.

Read a variant with `get_test`. Its `route` shows the whole conversation.
Edit its own steps in `instruction`. Use `set_branch` with a main bot ID as
`target` or `set_rejoin` with a later step ID as `target` (null to end independently).
Edit shared steps on the main test and review `affected_variants` afterward.

For a full replacement, send the complete `instruction` graph without
`changes`. Keep existing node IDs. Omitted nodes disappear. If a change
would disconnect a variant, the save fails. Move the branch or rejoin point
on the variant first, then read the main test again and retry the change.
