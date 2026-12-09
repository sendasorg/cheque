# AGENTS.md

Guidance for agents (and people) working in this repository. What `cheque`
is and how to use it are in [README.md](README.md).

## Where work lives

Sendas keeps work in four places. Put each thing in its place, and link
instead of copying.

- **Product issues** (anything people will notice): Linear, team Technology.
  No project yet: this repo is a pilot.
- **Technical breakdowns, bugs and follow-ups:** GitHub issues in this repo.
  When one belongs to a Linear issue, link them both ways.
- **Design, product and technical** (RFCs, specs): Notion. Link the doc from
  here; don't copy it.
- **Agent-first docs** (setup, build, test, deploy, the rules that bite): this
  repo, in `AGENTS.md` and the README.

Keep them in sync:

- A PR that changes behavior also updates what it affects among the README,
  `AGENTS.md` and project settings (package scripts, env examples, CI config),
  in the same PR.
- File technical follow-ups as GitHub issues, not TODOs in code.
- If the work changes a product decision, note it on the Linear issue. If it
  contradicts the design doc, update the doc or ask; don't drift silently.
- A repo with no Linear project gets one in Technology once it is past
  experimenting or bootstrapping. Link it here.
