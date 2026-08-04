# Agent instructions

- Read `PROJECT.md` first. Architecture, stack, vocabulary, phases, and
  security requirements are decided there — do not re-litigate items under
  "Decided".
- Use the vocabulary table in `PROJECT.md` exactly. Never "item", "article",
  "post", "tag", or "category".
- Tickets live in GitHub Issues. Every ticket follows
  `.github/ISSUE_TEMPLATE/ticket.md` — one ticket ≈ one PR, with out-of-scope
  and an estimate in implementation-days. Milestones map to phases.
- PRs follow `.github/PULL_REQUEST_TEMPLATE.md` — decisions the ticket left
  open get written down there, and actuals are recorded against the ticket's
  estimate.
- `CONTRIBUTING.md` is mechanics only (setup, commands, working loop) and
  must never restate a rule — rules live in `PROJECT.md`, link instead of
  copying.
