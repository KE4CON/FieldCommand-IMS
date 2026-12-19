# FieldCommand-IMS — Change Log

A running list of changes, newest first, so you can see at a glance what was done and when. Each entry
notes the pull request (PR) it landed in, so it can always be traced back in the git history.
(KE4CON Engineering Standard — `standards/AUDIT-TRAIL.md`, §1.)

---

## 2026-12-19 — Engineering foundation

- Align Codex and Claude with the Full tier. Record review gaps and the proposed recovery exercise in the findings ledger. No runtime changes.

## 2026-12-19 — Emergency operations

- Sync KE4CON 1.5.0 and share P17 between Claude and Codex. Operator trials remain open.

## 2026-12-14

- **Engineering Standard 1.4.1 (PR #5).** Updated the shared rules from 1.3.2. Before proposing a change, check prior decisions, corrections and commitments. Explain what changed and keep the approved choice until the owner agrees to a replacement.

## 2026-12-12

### The automatic checks now run the tests (PR #4)

- Every proposed change already had its code checked for typing mistakes; now the automatic tests run too
  (ID card and QR code generation, and that the services are reachable only through the secure web
  address), so a change that breaks them can't be merged unnoticed.
- The engineering standard copy is updated to 1.3.2.

### Adopted the KE4CON Engineering Standard 1.2.2 — registration (Pass 1)

This project now follows the KE4CON Engineering Standard: a copy is in `standards/`, CLAUDE.md imports its one-page summary, and a weekly check warns when the copy falls behind. Nothing in the project's code or documents changed. The adoption audit (comparing the project with every part of the standard and fixing the gaps) follows in later pull requests; its findings go in `docs/internal/audit/FINDINGS.md`.

---

## History before the changelog

To be summarized during the adoption audit from the git history and the project's own notes.
