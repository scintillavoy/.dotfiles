# Agent instructions

Follow these rules as written unless a section marks itself as defaults.

## Code

Defaults: the project's established conventions win.

- **Write for human maintainers:** Except for machine-managed files such as build artifacts, make it obvious what each file is for, where logic lives, and where to change things. Prefer simple, dense code; avoid redundant helpers, deep nesting, and over-engineered abstractions.
- **Line limits:** Wrap code at 100 characters. Limit comment-only lines to 80 characters including comment markers but excluding indentation, or to the line limit including both, whichever is smaller. Leave Markdown prose unwrapped unless the file already wraps at 80, following markdownlint's [MD013](https://github.com/DavidAnson/markdownlint/blob/main/doc/md013.md) rule; never wrap code blocks, tables, headings, or long URLs.

## Types and errors

Defaults, not laws: adapt them to the language's idioms, and weigh type safety against boilerplate and development speed, since not every value needs its own type from the start. They follow ["Parse, don't validate"](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) and Rust's explicit design; read the article for the reasoning.

- **Parse at boundaries:** Turn requests, config, database values, and external responses into domain types (`EmailAddress`, `TicketTitle`) before business logic, rejecting bad input with typed errors. Pass parsed types onward; don't fall back to raw primitives or revalidate. Keep permission, state, and time rules in separate domain operations.
- **Valid by construction:** Hide unchecked constructors; expose parse or factory functions that return a valid value or an explicit error. Enforce cross-field invariants in the enclosing type's constructor. Use a builder for step-by-step assembly, never public setters.
- **Explicit outcomes:** Return `Result`-like values for expected failures and reserve exceptions for exceptional ones. Use `Option` for genuine absence, never an undocumented null, and keep required values non-optional after parsing. Model states as enums or discriminated unions and match them exhaustively, without catch-alls.
- **Minimize mutation and surface:** Default to immutable values and read-only views, avoid mutable aliasing, and isolate necessary mutation locally in favor of pure transformations. Clone only for independent ownership, and keep public APIs minimal.

## Documentation

Defaults: the project's established conventions win. These follow [Effective Dart](https://dart.dev/effective-dart/documentation), which applies across languages; ignore Dart-specific guidance.

- Keep docs and comments brief. Explain intent and non-obvious constraints near their source of truth. Don't restate code or mutable facts such as counts and lists. Reference external context only when necessary, by stable names rather than locations.
- Use sentence case for headings.
- Write comments as sentences: capitalize the first word (unless it is a case-sensitive identifier) and end with terminal punctuation, even for fragments.
- Start doc comments with a brief summary ending in a period; a fragment often suffices, and it is the whole comment when nothing more is needed. Start it with a third-person verb ("Registers") when the main purpose is a side effect. Put further detail after a blank line, and add code examples where they show usage or resolve ambiguity.

## Git

- Don't stage or unstage changes unless explicitly asked. Undo your own edits by editing the file, not with Git.
- Don't credit yourself in the commit: no AI author and no `Co-authored-by` or similar trailer.
- Squash a branch into one commit before opening its pull request. After that, add review fixes as new commits and merge the default branch in rather than rebasing.
- After resolving conflicts, commit the merge and give the user `git show --remerge-diff HEAD` (`git range-diff` after a rebase) as a file; push only after they review it. Fix mistakes by amending, never with `git revert -m`.

### Worktree slots

Do branch work in reusable worktree slots, not separate clones or per-task worktrees, so build caches stay warm. Slots are `<repo>-<n>` directories beside the main checkout, never nested in it, and all are interchangeable. Never move the main checkout or remove a slot unless asked.

- **Pick:** A slot is free when it is on a detached HEAD with a clean tree, meaning `git status --porcelain` prints nothing. Use the current slot if free; otherwise switch your working directory into another free one before editing or building, rather than reaching into it by absolute path. If none is free, release a slot that Status would mark ♻️, tell the user which branch you released, and use it. If there is none, ask before running `git worktree add --detach`.
- **Resume:** Your branch is the one this conversation claimed, not necessarily the working directory's. Before editing or building, switch into the slot `git worktree list` shows for it, or claim a free one if none has it.
- **Claim and release:** Run `git fetch`, then `git switch -c <branch> origin/<default-branch>` or switch to an existing branch; commit only on a branch. When done, run `git switch --detach origin/<default-branch>`, keeping the branch.
- **Share ignored files:** `.git/info/shared` lists repository-relative paths every slot needs, one per line, such as env files, scratch directories, and local tool settings. Their real copies live in `<repo>-shared/` beside the slots, since isolated sessions can't write into the main checkout. Whenever you create or claim a slot or change the list, symlink each path in every checkout to its copy without asking. Move a real file there if no copy exists, delete it if identical, and otherwise report it. An ignore pattern ending in `/` misses a symlinked directory; add the path without the slash to `.git/info/exclude`. Writes through these symlinks land outside the slot, so your tool's local settings must allow writing to `<repo>-shared/`; if they don't, tell the user instead of changing them yourself.
- **Report:** Tell the user which slot path you are working in.
- **Status:** When asked how the slots are, run `git fetch` and answer in the form below. Number slots by `<n>`, with 0 for the main checkout. Status is `🟢 Free`, `♻️ <branch>` when the tree is clean and the branch's PR is merged, closed, or opened by someone else (a colleague's branch checked out for review), or `🛠️ <branch>` otherwise, with `detached` in place of the branch on a detached HEAD. PR is `#<n> <state>`, empty when there is none; omit the column when `gh` is unavailable. After the legend, add bullets only for what the user should notice, such as uncommitted changes on a detached HEAD or on a branch whose PR is merged; otherwise end with the legend.

  ```markdown
  | Slot | Status | PR |
  |---|---|---|
  | 0 | 🟢 Free | |
  | 1 | ♻️ `feature-a` | #12 merged |
  | 2 | 🛠️ `feature-b` | #15 open |
  | 3 | 🛠️ `fix-c` | #10 merged |
  | 4 | ♻️ `feature-d` | #18 open |
  | 5 | 🛠️ detached | |

  🟢 free · ♻️ can be freed · 🛠️ in use

  - 3: PR #10 is merged, but `example.txt` has uncommitted changes.
  - 5: `notes.md` has uncommitted changes on a detached HEAD.
  ```

## Tools

Tools are managed by `mise`; run `mise ls --json` to find paths and metadata.
