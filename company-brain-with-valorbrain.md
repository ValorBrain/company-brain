# Add what people decide

The repository reaches everyone, but what people decide in a conversation stays in that conversation. [ValorBrain](https://valorbrain.si) is a memory that everyone's Claude reads and writes, and it fits in this same plugin. The pages stay as they are. What was decided since the last edit lives in ValorBrain, with the date and who decided.

ValorBrain is ours, and it is a paid service: US$99 a month for 5 people. The free plan is for one person, so you can try recording decisions, but not sharing them.

## 1. Create the workspace

Create it at [valorbrain.si](https://valorbrain.si) and invite each person by email, in **Team**. Everyone signs in with their own account, so each decision carries the name of who said it.

## 2. Put the server in the plugin

Save this as `plugins/company-brain/.mcp.json`:

```json
{
  "mcpServers": {
    "valorbrain": {
      "type": "http",
      "url": "https://mcpbrain.valor.digital/mcp?profile=team"
    }
  }
}
```

There is no key in it, and there shouldn't be: everyone who has the plugin receives this file. Each person signs in with their own account.

## 3. Tell Claude when to use it

In `plugins/company-brain/skills/company-context/SKILL.md`, replace the last paragraph, the one about the message to the page's owner, with this:

```markdown
## What was decided since these pages were written

These pages change when someone edits the repository. The newest decisions are in ValorBrain.

- Before you answer or write anything for the company, call `memory_prepare` with the question. When a decision there is newer than the page, follow the decision and say so.
- When a person tells you that something was decided or changed, even in passing, record it in ValorBrain in the same turn: what, the date, who decided and their words. Leave these files as they are.
```

Raise `version` in `plugins/company-brain/.claude-plugin/plugin.json`, for example from 0.1.0 to 0.1.1, then commit and push to the main branch.

## 4. Connect each person

- **Claude Team or Enterprise:** an Owner adds the same address in **Organization settings > Connectors**. Then each person opens the plugin in **Customize > Plugins** and connects under **Connectors**, with their own ValorBrain account.
- **Claude Code:** type `/mcp`, choose `valorbrain` and sign in.

## 5. Try it

Tell your Claude about a decision while you ask for something else: "Shorten this email. Also, Ana decided today that refunds above 300 go through her first." Then have a colleague ask theirs, in a new chat, about a refund of 400.

We did this with a made-up company and 15 changes. With the plugin alone, the colleague's Claude used the old rule in all 15. With ValorBrain in it, it used the new one in all 15, and said when it was decided and which rule it replaces. [The script and every run](https://github.com/ValorBrain/shared-team-memory/tree/main/test/company-brain) are public.

Then once a month, bring the decisions back to the pages: "Read this month's decisions in ValorBrain and update the pages they change."
