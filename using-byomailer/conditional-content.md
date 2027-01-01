---
title: Conditional content and Liquid
description: Show a part of an email only to some contacts, with a section in the editor or with Liquid code.
order: 10
---

# Conditional content and Liquid

An email can show a part of its content only to some contacts. There are two ways to do this:

| Way | Who it is for | Where it works |
|---|---|---|
| Conditional section | A person who uses the email editor. No code is necessary. | Newsletters, sequence steps, automation emails and opt-in emails |
| Liquid code | A person who writes Markdown or HTML, or uses the API or the MCP server. | The same emails, and also blocks and email templates |

An email with a section or with Liquid code sends one message to each contact. Thus it sends more slowly than a plain email.

## Conditional sections

1. Open the email in the editor.
2. Select the blocks that only some contacts must see.
3. Click **Show only to…**.
4. In **Who sees this section?**, pick contact attributes, tags, lists, topics or a segment.
5. Save.

Only the contacts that match the condition see the section. BYOMailer checks the condition when it sends the email.

If BYOMailer cannot check a condition, it hides the section. This occurs, for example, when the segment does not exist.

One email can have 10 different conditions. A section can be inside a section, to a depth of 3.

Send a test email to see the result. The message after the test tells you how many sections are hidden for your own contact record.

API and MCP authors write the same section as HTML:

```html
<div data-bm-condition='[{"segment_id": 12}]'>
  <p>Only the contacts of segment 12 see this text.</p>
</div>
```

The value is a list of audience filters. See [Filters](../api/filters.md).

## Liquid

Liquid is a small template language. This example shows a different greeting when the contact has no name:

```liquid
{% if name %}Hello {{ name }}{% else %}Hello{% endif %}
```

This example uses a filter to give a default value:

```liquid
Hello {{ name | default: "friend" }}
```

You can write Liquid in the subject, the preview text and the content. A loop works in Markdown and HTML content, but not in the editor.

BYOMailer runs Liquid with limits:

- Each value is escaped in the HTML.
- The tags `include`, `render`, `echo`, `liquid`, `cycle` and `ifchanged` are not available.
- The time, the size of the output and the number of loops have a limit.

If you save a tag that is not valid, BYOMailer refuses the save and tells you the line.

If the code fails for one contact, that contact does not get the email. The other contacts get it. The report shows the failure.

CAUTION: After the render, BYOMailer looks for unsafe HTML in the email. A value of a contact that looks like code, for example `Data: Analytics`, makes the email of that contact fail. This applies only to emails that use Liquid or a section.

## Emails from before the update

Before this feature, `{% if %}` and `{{ name | upcase }}` were only text in an email. An email that you stored before the update sends the same as before. Liquid starts for that email after you change its content.

To list these emails, run this command:

```bash
php artisan messages:liquid-check
```

Before you update, read the upgrade notes in `CONTRIBUTING.md` of the [app repository](https://github.com/amedina068/byomailer/blob/main/CONTRIBUTING.md#upgrade-notes). An old audience filter that BYOMailer cannot read reaches nobody after the update.
