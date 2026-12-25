---
name: fill-the-brain
description: Fills this company brain with the company's own facts. Reads the website, asks the person a few questions, writes the pages. Use it when the pages still have [CHECK] in them, or when the user asks to start, fill or set up the brain.
---

The person in front of you knows the company and may not know git. You do the writing. Ask, and write the pages, in the language that they use with you.

1. Ask for the company's website. Save the pages that say what it sells, its prices and its promises in `raw/website-<month>.md`, with the address of each one.
2. Ask these questions, one at a time, and wait for each answer:
   - What do you sell, and to whom?
   - What do new people get wrong about the company in their first week?
   - What may nobody promise a customer?
   - How much can someone refund or discount without asking? Who approves anything above that?
   - Which decision from the last three months does someone still get wrong?
   - Who owns prices, who owns the voice, who owns operations?
3. Write `context.md`, `claims.md`, `rules.md` and `brand.md` in `plugins/company-brain/skills/company-context/`. Every number and every promise carries its source: the page in `raw/`, or "confirmed by <name>, <date>". What nobody confirmed stays marked `[CHECK]`.
4. Write what the person decided in `decisions/log.md`, with the date and their name, and delete the example.
5. Show the person `claims.md` and `rules.md`, and correct what they say is wrong.
6. Replace "Your company" in `.claude-plugin/marketplace.json`, run `claude plugin validate .`, commit, and push to the main branch, the only one that the sync reads. If you work on another branch, open a pull request and tell the person to merge it.

Do not fill a gap with something plausible. An empty line is better than a wrong promise.
