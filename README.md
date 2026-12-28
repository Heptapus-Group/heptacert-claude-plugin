![HeptaCert](assets/banner.png)

# HeptaCert

Run your HeptaCert events from a conversation with Claude. HeptaCert is an event platform
for registration, tickets, check-in, digital certificates, surveys and follow-up e-mails.

## Install

In Claude Code:

```
/plugin install heptacert --marketplace Heptapus-Group/heptacert-claude-plugin
```

In the Claude app, open Settings, Connectors, add a custom connector with the address
`https://heptacert.com/mcp` and sign in.

## What you can ask

- "Which of my events are open for registration this week?"
- "Add these twelve people to the Python workshop."
- "How many people came to yesterday's sessions?"
- "Prepare the certificates for everyone who attended, but show me first."
- "Is the certificate with this code still valid?"

Claude shows you a preview before it deletes something, sends a bulk e-mail, or issues or
revokes certificates, and goes on only after you agree.

## Before you start

You need a HeptaCert organizer account with a paid plan. When you connect, you sign in on
heptacert.com and choose what Claude may see and change. You can end the connection at any
time in Claude's connector settings.

## Data

The plugin has no code of its own. It connects Claude to `https://heptacert.com/mcp`, which
reads and changes the events of the account that you signed in with. Results can contain
personal data of your attendees, such as names and e-mail addresses. Requests that change
something are listed in HeptaCert under Settings, Agent Logs.

Privacy policy: https://heptacert.com/gizlilik
Terms: https://heptacert.com/kullanim-kosullari
Support: https://heptacert.com/iletisim
