# Smith-Atlas Contract Redline Direct (SA-1009-V2)

**Contract review that comes back as a real Word redline, not a summary of one.**

Upload your contract as a Word (.docx) file, pick one of your organization's playbooks, and get your own document back with native tracked changes and margin comments. The markup follows your organization's positions, the way an attorney or contracting professional would do it in Word's Review pane. Accept or reject each change one at a time, the way you already work.

Built by an attorney and contracts professional for the people who do this work every day: attorneys, small business owners, procurement and purchasing offices, contract managers, and research administrators.

## What it does

- **Produces real tracked changes.** Every edit is a genuine Word revision that can be accepted, rejected, and attributed. It is not colored text pretending to be a redline, and it is not a chat window full of advice you then implement by hand.
- **Returns your document, not a retyped copy.** It edits your file in place: formatting, numbering, tables, bookmarks, existing comments, and every word it isn't deliberately changing pass through untouched. A built-in validation gate proves it on every run: rejecting every tracked change reproduces your original text and formatting exactly. Inserted text matches your contract's own font and heading style.
- **Marks up the way a lawyer or contracting professional does.** It amends the section that already covers a topic instead of bolting a contradictory clause onto the end. Liability caps land inside your liability section as a proviso. It strikes the fewest words necessary rather than gutting whole paragraphs. New clauses go beside the terms they relate to.
- **Never drops anything silently.** Any change it can't apply safely becomes an "ACTION NEEDED" margin comment containing the full suggested language, so you can place it yourself. You always see everything it wanted to do.
- **Applies your rules, not generic ones.** Every legal position comes from a playbook, and each playbook names the organization being represented and the AI's persona. Mandatory rules are always applied; optional rules are applied only where the contract contains a conflicting clause.
- **Keeps your playbooks where you manage them.** Playbooks are plain Markdown (.md) files kept in your AI assistant's Knowledge, either uploaded directly or synced from a GitHub repository, so your team can edit and version them like any other document. The assistant lists the playbooks it finds and asks which one to use; users only upload the contract.

## What it does not do

- **It is not a lawyer, and its output is not legal advice.** Every redline is AI-generated and must be reviewed by a qualified attorney or contracting professional before any contract is finalized or executed. It does not create an attorney-client relationship.
- **The playbooks are a starting point, not your positions.** The included playbooks reflect common contracting postures, and they are written to be edited by your organization. Before relying on them, coordinate with your own legal counsel and contracting professionals to adapt each playbook to your organization's requirements, risk tolerance, and governing law. A playbook you haven't reviewed is a playbook you haven't approved.
- **It does not decide your legal positions.** It enforces the ones written in the playbook. If your position isn't in the playbook, the tool won't invent it.
- **It does not review PDFs or other formats.** Contracts must be uploaded as Word (.docx) files; PDFs are refused, so the output is always your own document with its formatting intact.
- **It may not renumber your sections.** Where a contract uses typed (non-automatic) numbering, new sections are inserted unnumbered and flagged for you, because a wrong number silently breaks every cross-reference in the document.
- **It will not catch everything.** It reviews against your playbook's rules. A human still must read the contract.
- **It is not a hosted service.** It runs inside your own AI assistant subscription.

## What you'll need

- A subscription to an AI assistant that supports Agent Skills, with code execution and file creation enabled. You are STRONGLY ENCOURAGED to obtain an ENTERPRISE-licensed tool with engineered controls or a contractual commitment not to use your contracts to train your provider's models.
- Your playbooks in the assistant's Knowledge, either uploaded as .md files or connected from a GitHub repository.
- Contracts in Word (.docx) format.

## What's included

- The Contract Redline Direct skill (smith-atlas-contract-redline): the assistant instructions, the redline engine, and an engine reference, in one installable package
- Contracting playbooks in Markdown (.md) format
- Setup-and-use documentation

---

Copyright 2026 Smith-Atlas LLC (SA-1009-V2). Licensed under the MIT License.
