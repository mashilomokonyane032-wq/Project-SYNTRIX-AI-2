# SYN-001 — Safe ChatGPT / Manus collaboration workflow

**Status:** BLOCKED — Manus repository access is not independently verified.  
**Date checked:** 29 November 2026.

## Roles

- **Owner:** final authority for consequential decisions, spending, external communications and publication.
- **ChatGPT:** strategy, planning, research, documentation and quality review.
- **Manus AI:** implementation, production drafts and testing, if its access is verified.
- **GitHub:** shared source of truth.

## Safe handover workflow

1. Owner provides Manus the exact repository URL and asks it to confirm repository visibility, current branch and whether it can read and write.
2. Manus must report the exact repository name, branch, current commit SHA, and one non-sensitive test file it successfully read. It must not paste credentials or private customer information.
3. Before its first write, Manus creates a dedicated branch such as manus/SYN-001-collaboration-check from main; it must not force-push or overwrite Owner-authored rules.
4. Manus writes only files assigned in the task brief and records changed paths, tests run, results, blockers and commit SHA.
5. Manus opens a pull request to main for review. ChatGPT checks the diff against the task acceptance criteria and operating rules.
6. Owner approves merge and any external action. No spending, outreach, publishing, contractual promise, account permission grant or payment action is delegated implicitly.
7. If access fails, Manus returns the exact error. Do not switch accounts, use a different repository, or expose tokens as a workaround.

## Evidence required to close SYN-001

- [ ] Manus explicitly confirms access to mashilomokonyane032-wq/Project-SYNTRIX-AI-2.
- [ ] Manus confirms it can read main and reports the current commit SHA.
- [ ] A safe test branch or pull request proves write access without changing protected Owner-authored files.
- [ ] Owner/ChatGPT can inspect the resulting evidence.
- [ ] No secrets or customer data are exposed.

## Current blocker

The GitHub connection available to ChatGPT can read the repository and prepare documentation. It does not prove Manus has access, and no Manus connector/session is available in this work session to obtain Manus's confirmation. Therefore SYN-001 must remain BLOCKED until Manus itself reports the required evidence.

**Exact unblock action:** Ask Manus to follow the first two steps above and paste its confirmation or exact access error into the project handover. Do not mark SYN-001 complete based solely on ChatGPT's GitHub connection.
