---
name: heptacert-basics
description: How to work with the HeptaCert tools. Use for any request about the user's HeptaCert events, attendees, sessions, certificates, e-mails, surveys or automations.
---

# Working with HeptaCert

## Finding the right record

- Tools take numeric IDs. When the user gives a name, look the ID up first, for example with `list_events`.
- If several records match, tell them apart by name, date or e-mail address and ask which one is meant before changing anything.
- If no tool offers what the user wants, say so and point to the HeptaCert website.

## Before a change

- Say briefly what will change when the user has not already said it clearly.
- Deleting, removing, revoking, issuing certificates and sending bulk e-mail have a preview: call the tool without `confirm`, show the result, and call it again with `confirm=true` only after the user agrees.

## Reporting results

- Summarize in plain language with counts, names and dates.
- Certificate and e-mail jobs run in the background. Say that they are queued, not finished.
- If a permission is missing, name it and explain that the user can connect again and allow it.
- If a feature needs another plan or is turned off for the event, say which one.
