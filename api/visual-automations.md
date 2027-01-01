---
title: Visual automations
description: Create, change, start, pause and delete visual automations, write the emails of their steps, and start one for a contact.
order: 9
---

# Visual automations

A visual automation is a workflow of triggers, actions, delays and conditions. See [Automations](../using-byomailer/automations.md) for the concepts.

Statuses: `draft` and `live`. A new automation is a draft, and a draft enrolls no contact. BYOMailer does not change a live automation: [pause it](#change-the-status-of-a-visual-automation) first. Only `project_ids` can change on a live automation.

A read-only API token can use the `GET` endpoints. The other endpoints need a token with write access. See [Token abilities and expiry](authentication.md#token-abilities-and-expiry).

## The visual automation object

| Field | Type | Description |
|---|---|---|
| `id` | integer | The visual automation ID. |
| `name` | string | The name. |
| `status` | string | `draft` or `live`. |
| `workflow` | object | The workflow graph. See [The workflow object](#the-workflow-object). |
| `reentry` | string | `never`: a contact enters one time only. `after_exit`: a contact can enter again after its earlier run ends. |
| `reentry_wait_days` | integer or null | For `after_exit`, the minimum number of days after the earlier run ends. `null` or `0` means no wait. |
| `enrollments_count` | integer | The number of contacts that entered the automation. A contact that entered again counts one time. |
| `active_enrollments_count` | integer | The number of contacts in the automation now. |
| `created_at`, `updated_at` | string | The creation time and the time of the last change. |
| `project_ids` | array of integers | The projects of the automation. |

## The workflow object

| Field | Type | Required | Description |
|---|---|---|---|
| `nodes` | array | Yes | The steps, 1 to 200. |
| `edges` | array | Yes | The connections between the steps, 200 or fewer. Send `[]` for no connections. |
| `goals` | array | No | 10 rules or fewer. A contact that meets a goal leaves the automation as converted. |
| `exit_conditions` | array | No | 10 rules or fewer. A contact that meets an exit condition leaves the automation. |

If a contact meets a goal and an exit condition, the goal wins.

Each goal and each exit condition has a `type` and a `value`. The `type` is `has_tag`, `in_list`, `subscribed_to_topic` or `in_sequence`. The `value` is the ID of the tag, list, topic or sequence.

### Nodes

| Field | Type | Description |
|---|---|---|
| `id` | string | A different ID for each node. 255 characters or fewer. |
| `type` | string | `trigger`, `action`, `condition` or `delay`. |
| `position` | object | The place on the canvas, for example `{"x": 0, "y": 200}`. |
| `data` | object | The settings of the node. The next tables show the fields. |

A workflow has 1 to 5 triggers. Each trigger is an entry point with its own path.

#### Triggers

A trigger has the field `trigger_type`.

| `trigger_type` | Other fields |
|---|---|
| `contact_added_to_list`, `removed_from_list` | `value`: a list ID. Optional. |
| `tag_added`, `removed_tag` | `value`: a tag ID. Optional. |
| `added_to_sequence`, `sequence_finished` | `value`: a sequence ID. Optional. |
| `attribute_changed` | `attribute_key`: the name of the attribute. Optional. |
| `link_clicked` | `link_name`: the name of the link, 100 characters or fewer. Required. See [Link clicks](../using-byomailer/link-clicks.md). |
| `contact_subscribed`, `contact_resubscribed` | None. |
| `api` | None. The [trigger endpoint](#start-a-visual-automation-for-a-contact) starts it. |

If an optional field is missing, the trigger matches each list, tag, sequence or attribute.

#### Actions

An action has the field `action_type`.

| `action_type` | Other fields |
|---|---|
| `add_tag`, `remove_tag` | `value`: a tag ID. |
| `add_list`, `remove_list` | `value`: a list ID. |
| `add_sequence`, `remove_from_sequence` | `value`: a sequence ID. |
| `start_automation` | `value`: the ID of a different visual automation. |
| `send_email` | `value`: the ID of the email of this step. See [Create or change the email of a step](#create-or-change-the-email-of-a-step). |
| `webhook` | `url`: a public `https` address, 2048 characters or fewer. |
| `set_attribute` | `attribute_key`: the name, not `name` or `email`. `attribute_value`: the value, 255 characters or fewer. |
| `unsubscribe_contact`, `exit_automation` | None. |

#### Conditions

A condition has the field `condition_type`. The contact continues on the `yes` branch or on the `no` branch.

| `condition_type` | Other fields |
|---|---|
| `has_tag`, `not_has_tag` | `value`: a tag ID. |
| `in_list`, `not_in_list` | `value`: a list ID. |
| `subscribed_to_topic`, `not_subscribed_to_topic` | `value`: a topic ID. |
| `in_sequence`, `not_in_sequence` | `value`: a sequence ID. |
| `in_segment`, `not_in_segment` | `value`: a segment ID. |
| `opened_email`, `clicked_email` | `days`: the number of days to look back, 1 to 365. `value`: a sequence ID that limits the mails. Optional. |
| `attribute` | `attribute_key`, `operator` and `attribute_value`. |
| `random_split` | `percent`: the percentage of contacts for the `yes` branch, 1 to 99. |

The operators of `attribute` are `equals`, `not_equals`, `contains`, `is_set`, `is_not_set`, `greater_than` and `less_than`. `is_set` and `is_not_set` do not use `attribute_value`. `greater_than` and `less_than` need a number.

#### Delays

A delay has a `duration` of 1 or more and a `unit`: `minutes`, `hours` or `days`. The maximum is 365 days, 8760 hours or 525600 minutes.

### Edges

| Field | Type | Description |
|---|---|---|
| `id` | string | A different ID for each edge. 255 characters or fewer. |
| `source` | string | The ID of the node where the connection starts. |
| `target` | string | The ID of the node where the connection ends. |
| `sourceHandle` | string | `yes` or `no`. Required when the source is a condition. Do not send it for other nodes. |

Each node has at most one connection that ends at it. The graph cannot have a loop, and no connection can end at a trigger.

## List visual automations

`GET /api/v1/visual-automations`

Returns the visual automations of your account, the newest first. [Cursor pagination](overview.md#cursor-pagination).

| Query parameter | Type | Description |
|---|---|---|
| `status` | string | `draft` or `live`. |
| `per_page` | integer | `1` or more. A value more than `100` becomes `100`. The default is `25`. |
| `cursor` | string | The cursor of the next or previous page. |

```bash
curl "https://byomailer.example/api/v1/visual-automations?status=live" \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json"
```

Response `200`: a `data` array of [visual automation objects](#the-visual-automation-object), with `links` and `meta`.

## Get a visual automation

`GET /api/v1/visual-automations/{visualAutomationId}`

```bash
curl https://byomailer.example/api/v1/visual-automations/4 \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json"
```

Response `200`:

```json
{
  "data": {
    "id": 4,
    "name": "Welcome flow",
    "status": "draft",
    "workflow": {
      "nodes": [
        {
          "id": "trigger-1",
          "type": "trigger",
          "position": { "x": 0, "y": 0 },
          "data": { "trigger_type": "contact_added_to_list", "value": 1 }
        },
        {
          "id": "delay-1",
          "type": "delay",
          "position": { "x": 0, "y": 200 },
          "data": { "duration": 2, "unit": "days" }
        },
        {
          "id": "action-1",
          "type": "action",
          "position": { "x": 0, "y": 400 },
          "data": { "action_type": "add_tag", "value": 3 }
        }
      ],
      "edges": [
        { "id": "edge-1", "source": "trigger-1", "target": "delay-1" },
        { "id": "edge-2", "source": "delay-1", "target": "action-1" }
      ],
      "goals": [{ "type": "has_tag", "value": 5 }]
    },
    "reentry": "never",
    "reentry_wait_days": null,
    "enrollments_count": 0,
    "active_enrollments_count": 0,
    "created_at": "2026-12-01T10:00:00.000000Z",
    "updated_at": "2026-12-01T10:00:00.000000Z",
    "project_ids": [2]
  }
}
```

## Create a visual automation

`POST /api/v1/visual-automations`

Creates a draft. The workflow gets the same checks as in the dashboard.

| Body field | Type | Required | Rules |
|---|---|---|---|
| `name` | string | Yes | 255 characters or fewer. |
| `workflow` | object | Yes | See [The workflow object](#the-workflow-object). Each record ID must belong to your account. |
| `reentry` | string | No | `never` or `after_exit`. The default is `never`. |
| `reentry_wait_days` | integer or null | No | 0 to 365. If `reentry` is `never`, BYOMailer clears it. |
| `project_ids` | array of integers | No | The IDs of projects of your account. |

```bash
curl -X POST https://byomailer.example/api/v1/visual-automations \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Welcome flow",
    "workflow": {
      "nodes": [
        {"id": "trigger-1", "type": "trigger", "position": {"x": 0, "y": 0}, "data": {"trigger_type": "contact_added_to_list", "value": 1}},
        {"id": "action-1", "type": "action", "position": {"x": 0, "y": 200}, "data": {"action_type": "add_tag", "value": 3}}
      ],
      "edges": [{"id": "edge-1", "source": "trigger-1", "target": "action-1"}]
    },
    "reentry": "after_exit",
    "reentry_wait_days": 30
  }'
```

Response `201`: the visual automation.

If a field is not valid, the response is `422`. Each key in `errors` is the path of a field, for example `workflow.nodes.1.data.value`.

## Change a visual automation

`PATCH /api/v1/visual-automations/{visualAutomationId}`

Changes only the fields that you send. The body fields are the same as for [Create a visual automation](#create-a-visual-automation), and all of them are optional.

- `workflow` replaces the whole stored workflow, with its `goals` and `exit_conditions`.
- `project_ids` replaces the current projects.

If the automation is live and you send a field other than `project_ids`, the response is `422`.

```bash
curl -X PATCH https://byomailer.example/api/v1/visual-automations/4 \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"name": "Welcome flow v2"}'
```

Response `200`: the visual automation.

## Change the status of a visual automation

`PATCH /api/v1/visual-automations/{visualAutomationId}/status`

| Body field | Type | Required | Rules |
|---|---|---|---|
| `status` | string | Yes | `live` starts the automation. `draft` pauses it. |

Before the automation goes live, BYOMailer does these checks:

- The stored workflow passes the checks of a save.
- Each trigger has a step after it.
- The sequence of each `add_sequence` action is live.
- The email of each `send_email` action has a subject, content and a verified sender.

If a check fails, the response is `422`, and `errors.status` gives the problems.

A live automation enrolls the contacts that match its triggers from now on. A paused automation enrolls no contact. The contacts in it wait at their step until it is live again.

```bash
curl -X PATCH https://byomailer.example/api/v1/visual-automations/4/status \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"status": "live"}'
```

Response `200`: the visual automation.

## Delete a visual automation

`DELETE /api/v1/visual-automations/{visualAutomationId}`

CAUTION: Make sure that you do not need the automation. BYOMailer also deletes its emails and its enrollments, and the contacts in it stop at their current step.

If a `start_automation` action of another automation uses this automation, the response is `422`. Remove that action first.

```bash
curl -X DELETE https://byomailer.example/api/v1/visual-automations/4 \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json"
```

Response `204`, with no body.

## Start a visual automation for a contact

`POST /api/v1/visual-automations/{visualAutomationId}/trigger`

Starts the automation for one contact. The automation must be live and must have a trigger of the type `api`. If it has more than one, the first one starts.

Send `contact_id` or `email`, not both.

| Body field | Type | Description |
|---|---|---|
| `contact_id` | integer | The ID of the contact. |
| `email` | string | The exact email of the contact. |

```bash
curl -X POST https://byomailer.example/api/v1/visual-automations/4/trigger \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{"contact_id": 12}'
```

Response `201`:

```json
{
  "data": {
    "enrolled": true,
    "enrollment_id": 31,
    "contact_id": 12,
    "visual_automation_id": 4
  }
}
```

| Code | Meaning |
|---|---|
| `201` | The contact entered the automation. |
| `200` | Nothing changed, and `enrolled` is `false`. The contact is in the automation now, or `reentry` does not let it enter again. `enrollment_id` is its newest enrollment, or `null`. |
| `422` | The automation is not live, it has no `api` trigger, the contact does not exist, or the contact is unsubscribed. |

This endpoint has a lower [rate limit](overview.md#rate-limits): 60 requests each minute for each user.

## List the emails of a visual automation

`GET /api/v1/visual-automations/{visualAutomationId}/emails`

Returns the email of each `send_email` action, with no pagination.

| Field | Type | Description |
|---|---|---|
| `id` | integer | The email ID. |
| `node_id` | string | The ID of the `send_email` node. |
| `subject`, `preview_text`, `html_content` | string or null | The content. |
| `template_slot_content` | string or null | The content inside the email template, if the email has one. |
| `email_identity_id` | integer or null | The sender identity. |
| `email_template_id` | integer or null | The email template. |
| `email_template` | object or null | The `id`, `name`, `html_content` and `is_default` of the template. |
| `sender` | object or null | The `email`, `name` and `verified` of the sender. |
| `stats` | object | The number of different contacts for each event. |

```bash
curl https://byomailer.example/api/v1/visual-automations/4/emails \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json"
```

Response `200`:

```json
{
  "data": [
    {
      "id": 7,
      "node_id": "action-2",
      "subject": "Welcome, {{ name }}",
      "preview_text": null,
      "html_content": "<p>Hello</p>",
      "template_slot_content": null,
      "email_identity_id": 3,
      "email_template_id": null,
      "email_template": null,
      "sender": { "email": "hello@example.com", "name": "Example", "verified": true },
      "stats": {
        "sent": 120,
        "delivered": 118,
        "opened": 64,
        "clicked": 21,
        "bounced": 2,
        "unsubscribed": 1,
        "failed": 3
      }
    }
  ]
}
```

## Create or change the email of a step

`PUT /api/v1/visual-automations/{visualAutomationId}/emails/{nodeId}`

Saves the email of the `send_email` node with the ID `nodeId`. In this path, `nodeId` can have only letters, digits and the characters `_`, `.`, `:` and `-`.

Send one field or more. A field that you do not send keeps its value.

| Body field | Type | Rules |
|---|---|---|
| `subject` | string or null | 255 characters or fewer. |
| `preview_text` | string or null | 255 characters or fewer. |
| `html_content` | string or null | The body as HTML. Do not send it with `markdown_content`. |
| `markdown_content` | string or null | The body as Markdown. BYOMailer converts it to HTML. |
| `email_identity_id` | integer or null | The ID of a sender identity of your account. |

To add an email to a workflow:

1. Create the automation, or pause it if it is live.
2. Send the email with the ID that the node has, or will have.
3. Put the returned `id` in `data.value` of the `send_email` node.
4. Save the workflow with [Change a visual automation](#change-a-visual-automation).

```bash
curl -X PUT https://byomailer.example/api/v1/visual-automations/4/emails/action-2 \
  -H "Authorization: Bearer <your-token>" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "Welcome, {{ name }}",
    "markdown_content": "Hello\n\n[Unsubscribe]({{ unsubscribe_url }})",
    "email_identity_id": 3
  }'
```

Response `201` for a new email, or `200` for a changed email: the email, with the same fields as in [List the emails of a visual automation](#list-the-emails-of-a-visual-automation). If the automation is live, the response is `422`.
