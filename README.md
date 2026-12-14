# inbox-triage

Sorts finance emails into action, waiting, FYI and archive, and drafts replies for approval. It never sends, deletes or forwards anything.

Part of the Finance Ops Skills Pack. Sample data is synthetic and the company is fictional.

## Principles

1. Every number is checked against its source (bank statement, ledger, trial balance, tax portal).
2. Anything that does not match is flagged to you, never silently fixed.
3. Nothing is posted, paid, filed or sent without your sign-off.

## How to use it
**1. Get it.** Click the green **Code** button, then **Download ZIP** and unzip it, or run `git clone`.

**2. Choose where to use it.**
- **Claude Project (easiest):** create a Project, upload `SKILL.md` as project knowledge, then ask in plain words.
- **Claude Code:** copy this folder to `~/.claude/skills/inbox-triage/` (all projects) or `<your project>/.claude/skills/inbox-triage/` (one project). The folder must be named `inbox-triage` and contain `SKILL.md`. Claude uses it automatically when you ask for the task.
- **Claude app skills upload:** zip the folder so `inbox-triage/SKILL.md` is inside the zip, then upload it under Settings, Skills.

**3. Ask for the task.** Attach your files and try prompts like:
- "Sort these finance emails into action, waiting, FYI and archive, and draft replies for me to approve."
- "Flag anything that looks like a payment or bank-details risk."

**4. Review and approve.** The skill lists every mismatch in a table (item, amount, reason, suggested action) and stops at its sign-off point. Nothing is posted, paid, filed or sent until you approve it.

**Your data:** keep your files on your own machine and check every flag yourself. Tax and accounting treatment depends on your circumstances, so confirm judgements with a qualified adviser where needed.

## About the author
Financial Reporting Manager (AFA, ICMAP) with seven years in financial reporting, FP&A, month-end close, VAT and Power BI.
LinkedIn: https://www.linkedin.com/in/muhammad-shahab-shoukat/ | Upwork: https://www.upwork.com/freelancers/~016c3cb8c0e7b55967

## Disclaimer
This skill, its documentation and its sample data were generated with the help of AI and may contain mistakes. It is provided free, as it is, for general information only. It is not accounting, tax or financial advice, and the author accepts no liability for errors in the skill or its output. Check all figures and results yourself before relying on them.
