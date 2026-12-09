---
name: slot-status
description: Reports the state of every Git worktree slot as a table. Use when the user asks how the slots are or for slot status.
---

# Slot status

Run `git fetch` and answer in the form below, numbering slots by `<n>` with 0 for the main checkout. 🟢 marks a free slot. ♻️ marks a releasable slot. 🛠️ marks a slot in use, with `detached` in place of the branch on a detached HEAD. The "Worktree slots" rules define these states. Drop the PR column without `gh`. After the legend, add bullets only for what the user should notice.

```markdown
| Slot | Status | PR |
|---|---|---|
| 0 | 🟢 Free | |
| 1 | ♻️ `feature-a` | #12 merged |
| 2 | 🛠️ `fix-c` | #10 merged |
| 3 | ♻️ `feature-d` | #18 open |
| 4 | 🛠️ detached | |

🟢 free · ♻️ can be freed · 🛠️ in use

- 2: PR #10 is merged, but `example.txt` has uncommitted changes.
- 4: `notes.md` has uncommitted changes on a detached HEAD.
```
