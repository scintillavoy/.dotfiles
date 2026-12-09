# Agent instructions

Follow these rules as written, except in sections marked as defaults, where the project's established conventions win.

## Code

Defaults.

- **Write for human maintainers:** Make it obvious what each file is for, where logic lives, and where to change things, except in machine-managed files. Prefer simple, dense code; avoid redundant helpers, deep nesting, and over-engineered abstractions.
- **Line limits:** Wrap code at 100 characters, and comment-only lines at 80 characters excluding indentation but never past 100. Leave Markdown prose unwrapped unless the file already wraps at 80, as markdownlint's [MD013](https://github.com/DavidAnson/markdownlint/blob/main/doc/md013.md) does; never wrap code blocks, tables, headings, or long URLs.

## Types and errors

Defaults after ["Parse, don't validate"](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) and Rust's explicit design. Adapt them to the language's idioms and weigh type safety against boilerplate; not every value needs its own type from the start.

- **Parse at boundaries:** Parse requests, config, database values, and external responses into domain types such as `EmailAddress` before business logic, rejecting bad input with typed errors. Pass parsed types onward without revalidating. Keep permission, state, and time rules in separate domain operations.
- **Valid by construction:** Hide unchecked constructors behind parse or factory functions that return a valid value or an explicit error, and enforce cross-field invariants in the enclosing type. Use a builder for step-by-step assembly. A setter must validate its value, and fields that share an invariant change together in one operation.
- **Explicit outcomes:** Return `Result`-like values for expected failures and keep exceptions for exceptional ones. Use `Option` for genuine absence, never an undocumented null, and keep required values non-optional after parsing. Model states as enums or discriminated unions matched exhaustively, without catch-alls.
- **Minimize mutation and surface:** Prefer immutable values, read-only views, and pure transformations; isolate necessary mutation locally and avoid mutable aliasing. Clone only for independent ownership, and keep public APIs minimal.

## Documentation

Defaults after [Effective Dart's documentation guide](https://dart.dev/effective-dart/documentation), without the Dart-specific parts.

- Keep docs and comments brief: explain intent and non-obvious constraints near their source of truth, without restating code or mutable facts such as counts and lists. Reference external context only when needed, by stable names rather than locations.
- Use sentence case for headings. Write comments as sentences, even fragments: capitalize the first word unless it is a case-sensitive identifier, and end with terminal punctuation.
- Start doc comments with a summary ending in a period; a fragment often suffices and may be the whole comment. Start with a third-person verb ("Registers") when the main purpose is a side effect. Put detail after a blank line, with code examples where they show usage or resolve ambiguity.

## Git

- Don't stage or unstage unless asked, and undo your own edits by editing files, not with Git.
- Don't credit yourself in commits: no AI author or `Co-authored-by`-style trailer.
- Squash a branch into one commit before opening its PR. After that, add review fixes as new commits and merge the default branch in instead of rebasing.
- After resolving conflicts, commit the merge and give the user `git show --remerge-diff HEAD`, or `git range-diff` after a rebase, as a file; push only after they review it. Fix mistakes by amending, never with `git revert -m`.

### Worktree slots

Do branch work in reusable worktree slots, not separate clones or per-task worktrees, so build caches stay warm. Slots are interchangeable `<repo>-<n>` directories beside the main checkout, never inside it. Never move the main checkout or remove a slot unless asked.

- **States:** A slot is free on a detached HEAD with empty `git status --porcelain`, releasable when its tree is clean and its branch's PR is merged, closed, or someone else's, and in use otherwise.
- **Pick:** Use the current slot if free; otherwise switch your working directory into another free one before editing or building, rather than reaching in by absolute path. If none is free, release a releasable one and tell the user which branch you released; if none is releasable, ask before `git worktree add --detach`. Tell the user which slot path you work in.
- **Resume:** Your branch is the one this conversation claimed, not necessarily the working directory's. Before editing or building, switch into its slot from `git worktree list`, or claim a free one.
- **Claim and release:** Run `git fetch`, then `git switch -c <branch> origin/<default-branch>` or switch to an existing branch; commit only on a branch. When done, run `git switch --detach origin/<default-branch>`, keeping the branch.
- **Share ignored files:** `.git/info/shared` lists repository-relative paths every slot needs, such as env files, scratch directories, and local tool settings. Their real copies live in `<repo>-shared/` beside the slots, since isolated sessions can't write into the main checkout. Whenever you create or claim a slot or change the list, symlink each path in every checkout to its copy without asking: move a real file there if no copy exists, delete it if identical, and otherwise report it. Ignore a symlinked directory in `.git/info/exclude` without a trailing slash. If your tool's local settings don't allow writing to `<repo>-shared/`, tell the user instead of changing them.
- **Keep working files:** Keep files the user may want, such as plans, PR drafts, diffs, and screenshots, in the repository's shared scratch directory, usually `temp`, following any layout the project's notes give; use session or system temp directories only for throwaway files. If the repository has none, ask whether to create one; if the user agrees, share it as above and ignore it in `.git/info/exclude`, not `.gitignore`.
- **Status:** When asked how the slots are, use the `slot-status` skill.

## Tools

Tools are managed by `mise`; run `mise ls --json` to find paths and metadata.
