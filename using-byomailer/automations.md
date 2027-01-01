---
title: Automations
description: Change the tags, lists and sequences of a contact when an event happens to that contact.
order: 9
---

# Automations

An automation does actions on a contact when an event happens to that contact. For example: when a contact gets the tag `customer`, add the contact to the sequence "Onboarding".

BYOMailer has two kinds of automations:

| Kind | Menu item | What it is |
|---|---|---|
| Automation | **Automations** | One trigger and its actions, in a form. |
| Visual automation | **Visual Automations** | A workflow on a canvas, with conditions, delays and branches. |

An automation belongs to your account, and your team members see it. The records that it uses, for example lists, tags and sequences, must belong to the same account.

## Automations

### Create an automation

1. Open **Automations** and click **New automation**.
2. Enter a **Name**.
3. In **Condition**, select the trigger and its value. See [Triggers](#triggers).
4. In **Actions**, select the action and its value. See [Actions](#actions).
5. Click **Save automation**.

The dashboard form has one action. The MCP server accepts a list of actions. BYOMailer runs the actions in the order of the list. See [MCP tools reference](../mcp/tools-reference.md).

A new automation is live at once.

### Triggers

| Trigger | Label in the form | When it runs |
|---|---|---|
| `contact_added_to_list` | Contact added to list | The contact joins the selected list. |
| `removed_from_list` | Contact removed from list | The contact leaves the selected list. |
| `tag_added` | Tag added | The contact gets the selected tag. |
| `removed_tag` | Tag removed | The contact loses the selected tag. |
| `added_to_sequence` | Added to sequence | The contact joins the selected sequence. |
| `sequence_finished` | Sequence finished | The contact completes the selected sequence. See [Sequences](sequences.md). |
| `attribute_changed` | Attribute changes | A custom attribute of the contact changes. |
| `link_clicked` | Link clicked | The contact clicks a link with the name that you enter. See [Link clicks](link-clicks.md). |

The form shows **Added to sequence** and **Sequence finished** only when you have a sequence. It shows **Attribute changes** only when your account has a custom attribute.

The `attribute_changed` trigger has two operators:

| Operator | Label | When it runs |
|---|---|---|
| `changed_to` | changes to | The attribute gets the value that you enter, and the old value was different. The value has a limit of 255 characters. |
| `changed` | changes | The attribute gets any new value. |

### Actions

| Action | Label in the form | What it does |
|---|---|---|
| `add_tag` | Add tag | Adds the tag to the contact. |
| `remove_tag` | Remove tag | Removes the tag from the contact. |
| `add_list` | Add to list | Adds the contact to the list. |
| `remove_list` | Remove from list | Removes the contact from the list. |
| `add_sequence` | Add to sequence | Adds the contact to the sequence. |

An action can start other automations. For example, the action **Add tag** can start an automation with the trigger **Tag added**.

The action **Add to sequence** obeys the enrollment rules of the sequence. If the contact does not match the sequence filters, or is in the sequence already, BYOMailer does not add the contact. See [Sequences](sequences.md).

### When an automation runs

BYOMailer runs automations on the `automations` queue. Queue workers must run. See [Queues and Horizon](../self-hosting/queues-and-horizon.md).

An automation reacts only to events that happen while it is live. It does not run for contacts that matched the trigger before.

### Statuses

| Status | Label | Meaning |
|---|---|---|
| Live | Live | The automation runs when its trigger happens. |
| Paused | Paused | The automation does not run. |

To pause or start an automation, open it and use the status switch. BYOMailer asks you to confirm the change.

An automation with the action **Add to sequence** can go live only when the sequence is live. If the sequence is not live, BYOMailer shows this error: `The selected sequence must be live before it can be used in an automation.` The dashboard form also checks this rule when you save.

The MCP server can save a paused automation that points to a draft sequence. Make the sequence live before you make the automation live.

Each automation has the type `simple`. The dashboard, the MCP server and the validation accept no other type.

## Visual automations

A visual automation is a workflow on a canvas. The workflow has nodes and the lines between them.

### Node types

| Node | What it does |
|---|---|
| Trigger | Starts the workflow. A workflow has 1 to 5 triggers. Each trigger is an entry point with its own path. |
| Action | Does one action on the contact. |
| Condition | Checks the contact and continues on the `yes` branch or the `no` branch. |
| Delay | Waits for a time before it continues. |

#### Triggers

| Trigger | Label |
|---|---|
| `contact_added_to_list` | Contact added to list |
| `removed_from_list` | Removed from list |
| `tag_added` | Tag added |
| `removed_tag` | Tag removed |
| `added_to_sequence` | Added to sequence |
| `sequence_finished` | Sequence finished |
| `attribute_changed` | Custom attribute changed |
| `contact_subscribed` | Contact subscribed |
| `contact_resubscribed` | Contact resubscribed |
| `api` | API call |
| `link_clicked` | Link clicked |

- **Custom attribute changed** takes the name of an attribute. With no name, it starts for each attribute.
- **Link clicked** takes a link name. The name is necessary. See [Link clicks](link-clicks.md).
- **API call** starts when your code sends a request for a contact. See [Start a visual automation for a contact](../api/visual-automations.md#start-a-visual-automation-for-a-contact).

#### Actions

| Action | Label | What it does |
|---|---|---|
| `add_tag` | Add tag | Adds the tag to the contact. |
| `remove_tag` | Remove tag | Removes the tag from the contact. |
| `add_list` | Add to list | Adds the contact to the list. |
| `remove_list` | Remove from list | Removes the contact from the list. |
| `add_sequence` | Add to sequence | Adds the contact to the sequence, then waits. See below. |
| `remove_from_sequence` | Remove from sequence | Ends the sequence for the contact and skips its pending mails. |
| `send_email` | Send email | Sends one email to the contact. See below. |
| `set_attribute` | Set attribute | Saves a value in a custom attribute of the contact. |
| `webhook` | Send webhook | Sends the contact data to an `https` address. See below. |
| `start_automation` | Start another automation | Adds the contact to another live visual automation. |
| `exit_automation` | Exit automation | Ends the workflow for the contact. |
| `unsubscribe_contact` | Unsubscribe contact | Unsubscribes the contact and ends the workflow for the contact. |

After the action **Add to sequence**, the workflow waits until the contact completes the sequence. The workflow continues at once in these cases:

- The contact is not in the sequence, for example because the sequence filters did not match.
- The sequence has no live step.
- The contact already got the last live step, or skipped it.

You write the email of a **Send email** action in the workflow. The email needs a subject, content and a verified sender before the workflow goes live. If the email of a contact fails, the workflow ends for that contact.

A **Send webhook** action sends a signed `POST` request to a public address. The workflow does not wait for the response. If the request fails, BYOMailer tries again two times. To get the signing secret, save the visual automation, then click **Copy signing secret** in the node. The signature has the same format as for a webhook endpoint. See [Verify the signature](webhooks.md#verify-the-signature).

**Start another automation** skips the contact in these cases:

- The other visual automation is not live.
- The contact entered the other visual automation in the last 10 minutes.
- The re-entry setting of the other visual automation does not let the contact enter again.

#### Conditions

| Condition | Label |
|---|---|
| `has_tag` | Has tag |
| `not_has_tag` | Does not have tag |
| `in_list` | In list |
| `not_in_list` | Not in list |
| `subscribed_to_topic` | Subscribed to topic |
| `not_subscribed_to_topic` | Not subscribed to topic |
| `in_sequence` | In sequence |
| `not_in_sequence` | Not in sequence |
| `opened_email` | Opened an email |
| `clicked_email` | Clicked an email |
| `attribute` | Attribute matches |
| `in_segment` | In segment |
| `not_in_segment` | Not in segment |
| `random_split` | Random split |

- **Opened an email** and **Clicked an email** look back 1 to 365 days. You can select a sequence, and then only the mails of that sequence count.
- **Attribute matches** compares a custom attribute with a value.
- **Random split** sends a percentage of the contacts, 1 to 99, to the `yes` branch.

#### Delays

A delay node has a duration of 1 or more, and a unit: `minutes`, `hours` or `days`. The maximum is 365 days.

### Goals and exit conditions

A visual automation can have goals and exit conditions. These rules end the workflow for a contact before the last node:

- A goal ends the workflow for a contact as a conversion.
- An exit condition ends the workflow for a contact with no conversion.

Each rule has a type and a tag, list, topic or sequence of your account:

| Rule | Label | The contact meets the rule when the contact |
|---|---|---|
| `has_tag` | Has tag | has the tag. |
| `in_list` | In list | is in the list. |
| `subscribed_to_topic` | Subscribed to topic | is subscribed to the topic and did not unsubscribe from it. |
| `in_sequence` | In sequence | is in the sequence. |

A workflow can have 10 goals and 10 exit conditions. BYOMailer stores them in the workflow, in the `goals` and `exit_conditions` keys.

To add a rule:

1. Open the visual automation.
2. If the visual automation is live, pause it.
3. Below the canvas, in **Goals** or in **Exit conditions**, click **Add**.
4. Select the type and the value.
5. Save.

When a contact meets a rule, BYOMailer does these steps:

1. It skips the remaining nodes of the contact. The contact gets no more actions from the workflow.
2. It ends the enrollment and stores the reason: `goal` or `exit_condition`.

BYOMailer checks the rules before each node. It also checks them every minute for each contact that waits in a delay node or after **Add to sequence**. If a contact meets a goal and an exit condition at the same time, the goal wins.

A sequence that the workflow started does not stop when the contact leaves the workflow. To stop the sequence emails for these contacts, use the sequence filters. See [Sequences](sequences.md).

The re-entry setting decides if a contact that left at a goal or at an exit condition can enter again. See [Re-entry](#re-entry).

You cannot delete a list or a topic that a goal or an exit condition uses. Remove the rule first.

### Re-entry

The **Re-entry** setting decides if a contact can enter the workflow again:

| Setting | Effect |
|---|---|
| **Only one time** | A contact enters one time only. This is the default. |
| **Again after the contact leaves** | A contact can enter again after its earlier run ends. You can set a wait of 0 to 365 days. |

A contact is never in the same workflow two times at once.

### Build a visual automation

1. Open **Visual Automations** and create a visual automation.
2. Enter a name.
3. Add one trigger node or more, and select the value of each one.
4. Add action, condition and delay nodes. Connect them with lines.
5. Save.

BYOMailer does not save the workflow in these cases:

- The workflow has no trigger or more than 5 triggers: `A workflow must have 1 to 5 triggers.`
- Two lines end at the same node, or the lines make a loop.
- A line points to a node that does not exist.
- A node uses a tag, list, topic, sequence or segment that does not belong to your account.
- The workflow has more than 10 goals or more than 10 exit conditions.
- A goal or an exit condition uses a tag, list, topic or sequence that is deleted or does not belong to your account.

### Statuses

A visual automation has the status `draft` or `live`. A new visual automation has the status `draft`. Before a visual automation goes live, BYOMailer checks these conditions:

- Each trigger has a node after it.
- The sequences of its **Add to sequence** nodes are live.
- The email of each **Send email** node has a subject, content and a verified sender.

You cannot change the workflow of a live visual automation. Pause it first.

### How a contact enters a workflow

A contact enters when its trigger event occurs:

| Trigger | Event |
|---|---|
| `contact_added_to_list` | The contact joins the list. |
| `removed_from_list` | The contact leaves the list. |
| `tag_added` | The contact gets the tag. |
| `removed_tag` | The contact loses the tag. |
| `added_to_sequence` | The contact joins the sequence. |
| `sequence_finished` | The contact finishes the sequence. |
| `attribute_changed` | A custom attribute of the contact changes. |
| `contact_subscribed` | The contact confirms the subscription to a list for the first time. |
| `contact_resubscribed` | An unsubscribed contact subscribes again. |
| `link_clicked` | The contact clicks a link with this name. |
| `api` | A request to the REST API names the contact. |

Only live workflows of the account of the contact enroll the contact. A trigger without a value matches each list, tag or sequence. The listeners run on the `automations` queue, so the queue worker must run.

### How a workflow runs

Each run of a contact in a workflow is one enrollment. A contact has at most one active enrollment in a workflow.

Every minute, the scheduler runs `visual-automations:process`. The command finds the enrollments of live workflows that have a step ready to run. It also finds the enrollments whose contact meets a goal or an exit condition. It puts one job for each enrollment on the queue.

The job moves the contact through the nodes:

1. An action node runs its action. Then the contact goes to the next nodes.
2. A condition node checks the contact. Then the contact goes to the nodes on the `yes` line or on the `no` line.
3. A delay node waits until its time is over.
4. When the contact has no more nodes, the enrollment is complete.

If the contact unsubscribes, BYOMailer ends the enrollment and skips the remaining nodes. If the contact meets a goal or an exit condition, BYOMailer does the same. See [Goals and exit conditions](#goals-and-exit-conditions).

If you pause a workflow, the steps of its contacts wait. They continue when the workflow is live again.

The page of a workflow shows the number of contacts that wait at each node. The **Contacts** page of a workflow lists the enrolled contacts. It has these filters:

| Filter | Contacts |
|---|---|
| All contacts | Each contact that entered the workflow. |
| Active | The contacts that are in the workflow now. |
| Completed | The contacts that left the workflow: at the end, at a goal, at an exit condition, or when they unsubscribed. |
| Converted | The contacts that met a goal. |
| Exited | The contacts that met an exit condition. |
