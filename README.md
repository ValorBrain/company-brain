# Company brain

A company brain for Claude: one repository with who you are, what you sell, what you may promise, the rules you follow and how you sound. Everyone's Claude reads it, in chat, in Cowork and in Claude Code.

Copy it with **Use this template**, make the copy private, and open it in Claude Code:

> Fill the brain with our company's facts. Our website is example.com.

Claude reads the site, asks you six questions and writes the pages. What nobody confirmed stays marked `[CHECK]`, and Claude doesn't say it to a customer.

## What is inside

| Path | What it is |
|---|---|
| `plugins/company-brain/skills/company-context/` | The brain. `context.md` is who you are, `claims.md` what you may promise, `rules.md` your limits and approvals, `brand.md` how you sound. This is the only part that reaches everyone. |
| `decisions/log.md` | Why each page says what it says: date, decision, who decided. |
| `raw/` | The sources, as they came in: the website, a price list, a call. |
| `AGENTS.md` | How an agent keeps the brain true: one owner for each page, a source for each promise, no two answers to the same question. |
| `.claude/skills/fill-the-brain/` | The six questions. |

## Give it to everyone

On a Claude Team or Enterprise plan, an Owner syncs the repository once:

1. In **Organization settings > Plugins & skills**, choose **Add**, then **Sync from GitHub**, and pick the repository.
2. Leave **Sync automatically** on, so that each push to the main branch reaches everyone.
3. Set the default access to **Installed by default** or **Required**.

Nobody else needs GitHub. [Claude's documentation](https://claude.com/docs/plugins/org-sync) has the details, and the steps for GitLab.

Without one of those plans, each person runs these two commands in Claude Code, and needs access to the repository:

```bash
claude plugin marketplace add your-company/company-brain
claude plugin install company-brain@company-brain
```

Then ask something that only the brain knows, in a new chat: "How much can I refund without asking?"

## When something changes

The sync goes one way. People read the brain, and what they tell their own Claude doesn't come back.

We tried 15 changes with a made-up cleaning company. One person told their Claude, in passing, that a rule had changed: "a 12-month contract now has 5% off". Then another person asked their own Claude something that depends on that rule. It used the old one in all 15.

So `SKILL.md` has a paragraph for that moment. With it, the first Claude wrote a message to the page's owner in all 15 runs, with the old line, the new one, who decided and when. The person sends it, the owner changes the page, and the next sync takes it to everyone.

If your rules change faster than people send messages, you need a memory that everyone's Claude also writes to. [`company-brain-with-valorbrain.md`](company-brain-with-valorbrain.md) shows how to add ours to this same plugin. In the same 15 changes, the second Claude then used the new rule in all 15.

[The script, the made-up company and every run](https://github.com/ValorBrain/shared-team-memory/tree/main/test/company-brain) are public.

## License

[MIT](LICENSE). Made by [ValorBrain](https://valorbrain.si). Some replies in the issues are written by an AI agent, which says so.
