# Company brain

Everyone's Claude reads `plugins/company-brain`. Whoever works in this repository keeps it true.

- Each page has one owner, named at the top. A change to a page needs the owner's yes.
- A number or a promise goes into `claims.md` only with its source in `raw/`, or with the name of the person who confirmed it.
- When a person tells you a decision, write it in `decisions/log.md` in the same turn, and change the page that it touches. Your own memory does not reach the other agents or the team.
- When a decision replaces another, strike the old one and correct the page. Two answers to the same question is the worst state for this repository.
- Raise `version` in `plugins/company-brain/.claude-plugin/plugin.json` when a page changes.
- Never write a password, a token or a customer's personal data here.
