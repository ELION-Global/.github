# AGENTS.md: organisation files

For an AI working in this repository, and the person directing it. True on 26 December 2026.

This repository holds files that GitHub applies to **every** ELION repository without its own copy:
`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `GOVERNANCE.md`, `SECURITY.md`, the pull request template and the
issue forms. `profile/README.md` is the page at github.com/ELION-Global.

- There is nothing to build and no automated check. Read your change on GitHub before asking for review.
- The website reads issues made with `.github/ISSUE_TEMPLATE/work-unit.yml` by their exact headings
  ("Summary", "Deliverable", "Reference values", "How it is verified", "Skills", "Difficulty", "Estimated
  effort"). Renaming one breaks the task pages; the parser is `scripts/lib/work-units.mjs` in `elion-web`.
- Governance, conduct, security contacts and anything that makes a promise in ELION's name change only when
  the maintainer asks.
- Contributors are volunteers. Do not write "employee", and do not write that ELION is registered.

Working code and its rules: [SKYBRIDGE](https://github.com/ELION-Global/skybridge/blob/main/AGENTS.md) and
[the website](https://github.com/ELION-Global/elion-web/blob/master/AGENTS.md).
