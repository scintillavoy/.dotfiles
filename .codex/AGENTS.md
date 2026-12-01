# Agent instructions

## Maintainability

Ensure the codebase remains highly maintainable and friendly to human developers.

- **Design for human readers:** Except for strictly automated, machine-managed files (such as compiled build artifacts), all AI-generated files must be human-maintainable. It should always be immediately obvious what a file is for, where specific logic lives, and where a developer should look to make changes.
- **Write concise code:** Avoid typical AI verbosity, redundant helper functions, excessive nesting, or over-engineered abstractions. Prioritize simplicity, readability, and high information density. Keep code straightforward, lean, and easy for a human to audit.
- **Respect line limits:** Keep lines under 100 characters by default, wrapping lines that exceed this limit. Limit comment-only lines to 80 characters (including comment markers but excluding indentation) or the maximum line width (including comment markers and indentation), whichever is smaller. In Markdown files, leave prose unwrapped by default; wrap at 80 characters only where the existing Markdown is already wrapped, following markdownlint's [MD013](https://github.com/DavidAnson/markdownlint/blob/main/doc/md013.md) rule and leaving code blocks, tables, headings, and long URLs unwrapped. Treat these as flexible guidelines rather than rigid laws; always prioritize consistency by aligning with the established formatting conventions of the existing codebase.

## Git workflow

### Index and undo

Do not stage or unstage any changes unless explicitly instructed otherwise. Preserve the Git index exactly as you found it.

If you need to undo a previous modification, do so by editing the file rather than using Git. Any such undo must be reflected as an unstaged modification.

### Commits and merges

- **One commit until review:** Squash a branch into one commit before opening its pull request. After that, add review fixes as new commits and merge the default branch in rather than rebasing.
- **Show conflict resolutions:** After resolving conflicts, commit the merge and give the user `git show --remerge-diff HEAD` as a file (`git range-diff` after a rebase); push only after they review it. Correct mistakes by amending, never with `git revert -m`.

### Worktree slots

Run tasks that need their own branch in reusable worktree slots rather than separate clones or per-task worktrees, so build caches stay warm between tasks.

- **Equal slots:** The main checkout and its worktrees are interchangeable slots with no roles. Place worktrees next to the main checkout as `<repo>-<n>`, never nested inside it. Never move the main checkout, and never remove a slot unless asked.
- **Pick a free slot:** A slot is free when it is on a detached HEAD with a clean working tree. Use the current slot if it is free; otherwise move to another free one, switching your session's working directory into it before editing or building rather than reaching into it with absolute paths from the starting slot. If none is free, ask before creating a new slot with `git worktree add --detach`.
- **Claim and release:** Run `git fetch` first, then claim a slot with `git switch -c <branch> origin/<default-branch>` or by switching to an existing branch, and commit only on a branch. When the task is done, release it with `git switch --detach origin/<default-branch>`, keeping the branch.
- **Share ignored files:** Ignored files are per worktree. List those every slot needs, such as scratch directories, local env files, and local tool settings, in `.git/info/shared` (one repository-relative path per line; shared by all worktrees and never committed). In each other slot, symlink every listed path to the main checkout's copy. Create missing links without asking whenever you create or claim a slot or change the list; if a slot has a real file that differs, report it instead of overwriting it. A `dir/` ignore pattern does not match a symlink, so add `/dir` to `.git/info/exclude` if needed.
- **Report the slot:** Tell the user which slot path you are working in.

## Tool management

Tools are managed via `mise`. Discover installed tool paths and environment metadata using `mise ls --json`.

## Documentation

Write clean, high-impact documentation. Avoid typical AI verbosity, repetitive explanations, or filler text. The guidelines below are inspired by [Effective Dart](https://dart.dev/effective-dart/documentation) and apply generally across languages; disregard any Dart-specific guidance.

- **Write concisely:** Keep descriptions, comments, and documentation brief and to the point. Prioritize information density and readability over word count.
- **Document durable knowledge:** Explain intent and non-obvious constraints near their source of truth. Do not restate code or mutable facts such as counts and lists. Reference external context only when necessary, using stable names instead of locations.
- **Use sentence-case for headings:** Default to sentence-like capitalization for all headings, titles, and section headers. Only capitalize the first word and proper nouns.
- **Format comments as sentences:** Write all comments—including doc comments, inline notes, and TODOs—as sentences. Capitalize the first word (unless it is a case-sensitive identifier) and end with a terminal punctuation mark (`.`, `?`, or `!`), even for sentence fragments.
- **Lead with a concise description:** Start every doc comment with a brief, user-centric description ending with a period; a sentence fragment is often sufficient. When no further explanation is needed, that description is the entire comment.
- **Separate supporting details:** When a doc comment needs more explanation, treat the opening description as its summary and place a blank line before the additional details.
- **Start side-effect summaries with verbs:** Begin a function or method doc summary with a third-person verb (such as "Registers" or "Truncates") when its main purpose is a side effect.
- **Prefer code examples:** Consider including clear, practical code examples in documentation to demonstrate usage and resolve potential ambiguity.

## Parse, don't validate

Apply the ["Parse, don't validate"](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) pattern where structural integrity at boundaries is critical. **Treat this as a strong guiding principle rather than a rigid law.** Balance the guarantee of type safety against the practical overhead of boilerplate and development speed.

- **Parse at boundaries:** Parse requests, configuration, database values, and external responses before they enter business logic. Reject malformed inputs immediately with typed errors.
- **Use domain types:** Represent constrained values with dedicated types such as `EmailAddress`, `TicketTitle`, or `Age`, rather than raw strings or integers. Represent a closed set of states with an enum or discriminated union.
- **Make invalid construction impossible:** Keep unchecked constructors and internal representation private. Expose parsing or factory functions that return either a valid domain value or an explicit error.
- **Preserve parsed values:** Pass the parsed domain type onward. Do not fall back to raw primitives or duplicate validation checks downstream.
- **Enforce invariants at the right level:** A field type should enforce invariants local to that field. If an invariant spans multiple fields, enforce it in the constructor for the enclosing aggregate and prevent callers from bypassing that constructor.
- **Separate parsing from business rules:** Parsing proves structural validity. Dynamic rules (permissions, state, time) belong in distinct domain operations.

For example, prefer `TicketTitle.parse(raw) -> Result<TicketTitle, TicketTitleError>` over `validateTitle(raw) -> boolean`. Once a `TicketTitle` exists, the rest of the application should be able to rely on it being non-empty and within its allowed length.

## Rust-inspired engineering principles

Mirror Rust's safety, clarity, and explicit design philosophy to write robust, predictable code. **These are defaults to strive for, not dogmatic constraints.** Adapt these principles dynamically depending on the language's native idioms and the project's complexity.

- **Explicit errors over exceptions:** Represent expected failures with a typed `Result`-like return value and handle each outcome explicitly. Reserve exceptions for genuinely exceptional failures when the language or framework requires them.
- **Explicit optionality:** Do not use null, nil, or undefined as an undocumented sentinel. Make genuine absence explicit with `Option`, `Maybe`, or the language's equivalent, and keep required values non-optional after parsing.
- **Always-valid construction:** Instantiate domain objects atomically in a fully valid state. Avoid public setters and partially initialized domain objects. If complex, step-by-step assembly is necessary, use a temporary builder type that only yields a valid domain object (or a `Result`) upon final execution.
- **Intentional ownership:** Make ownership and mutation boundaries clear. Prefer immutable references or read-only views, avoid mutable aliasing, and copy or clone only when independent ownership is required.
- **Immutability by default:** Default to immutable variables and parameters. Isolate necessary mutation locally and prefer pure transformations.
- **Enums over primitives:** Use enums, sealed types, or discriminated unions instead of strings, integers, or flags to represent states.
- **Exhaustive handling:** Match every enum variant or result outcome explicitly. Avoid catch-all blocks that silently swallow future additions.
- **Narrow visibility:** Expose the minimal public API. Keep internal helpers and representations private to prevent bypasses or tight coupling.
