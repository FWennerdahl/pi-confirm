# TODO

## Say why a tool call asks

Today the bash check only returns allowed or not (`bashIsAllowed` → `boolean`), so the dialog shows
the command but not what made it ask. Return a cause for every rejection and show it in the dialog,
and in the block reason when there is no UI (print/JSON mode). Causes to cover:

- The parser gave up (`parseBashCommands` → `undefined`): which construct, e.g. `$`, a redirection,
  an unfinished line, unsupported whitespace.
- `BASH_ENV` is set, or `shellPath` isn't bash or zsh (`shellIsSupported`).
- No allowed pattern matches a command, or an excluded pattern matches (its `reason`; missing or
  empty reasons are already replaced by one naming the pattern when the config is read).
- An argument points outside the session folder (which word, and where it resolves to).
- The folder a command runs in is unknown or outside, and which `cd` caused that.
- For other tools: not in `allowedTools`, or a declared path is outside the session folder.

This also lets the tests assert the cause, not just allowed/asks, so a case can't pass for the
wrong reason.

## A validator for find

`find` reads like `ls -R`, but some of its options do much more, so it isn't allowed today. A
validator (`validators/find.ts`, see "Validators" in README.md) could allow it safely:

- Ask on options that run programs (`-exec`, `-execdir`, `-ok`, `-okdir`), delete (`-delete`) or
  write files (`-fprint`, `-fprint0`, `-fprintf`, `-fls`).
- Ask on following symlinks: `-L`, and the older `-follow`.
- Starting points (the words before the first option or expression, e.g. `src` in
  `find src -name '*.ts'`) are paths and must be inside the session folder; so are file arguments
  like `-newer FILE`.
- Values that are patterns, not paths, don't need the path check: `-name`, `-iname`, `-path`,
  `-ipath`, `-regex`, `-iregex` (e.g. `-path '/tmp/*'` matches text, it doesn't read `/tmp`).

## A validator for sed

`sed` is often used to read (e.g. `sed -n '10,20p' file`), but it can also write files and run
commands, so it isn't allowed today. The generic argument check doesn't catch this:

- In-place edits are flags, and flags pass: `-i`, `-i.bak`, `-I` (BSD), `--in-place` (GNU).
- The script is one word that resolves inside the session folder, so `sed 's/a/b/w /tmp/out' f`
  passes the path check but writes to `/tmp/out`.
- Script commands that write: `w file`, the `w` flag on `s`, and in GNU `W file`.
- Script commands that run programs (GNU only): `e`, and the `e` flag on `s` (`sed '1e rm -rf ~'`).
  macOS `/usr/bin/sed` is BSD and has neither, but a GNU `sed` may come first in PATH.
- Script commands that read other files: `r file`, `R file` (`sed 'r ~/.ssh/id_rsa' f`).
- `-f script.sed` / `--file`: the script comes from a file that allowed edits can change.

GNU `--sandbox` turns off `e`/`r`/`w`, but BSD sed doesn't have it, so don't rely on it.

A validator (`validators/sed.ts`) could allow it safely:

- Ask on `-i`, `-I`, `--in-place*`, `-f`, `--file*`, and any option it doesn't know.
- Take the script from `-e`/`--expression` or the first non-option word. Parsing sed scripts
  exactly is fiddly (custom delimiters, escapes, `{}` blocks), so accept only simple forms: line
  addresses, `p`, `d`, `q`, and `s/…/…/` with flags from `[gpI0-9]`. Anything else asks.
- The remaining words are files and get the usual path check.

Simpler alternative, if only line ranges are needed: an `allowedBashCommands` pattern like
`^sed -n [0-9]+(,[0-9]+)?p [^ ]+$`.

## Allow npm test without a security gap

`npm run typecheck` is allowed, but `npm test` still asks. Tests run code, and the agent may write
test files without a dialog (`edit`/`write` inside the session folder), so allowing `npm test` would
open a gap: write `x.test.ts` that deletes or reads anything, then run `npm test`, with no dialog at
all. The `npm test` dialog is the last checkpoint between "the agent wrote code" and "it runs".

Ideas to explore:

- **Only when nothing changed unchecked:** remember the files edited or written without a dialog in
  this session, and allow `npm test` only if there are none since the last time a test run was
  confirmed. Then each new piece of agent-written code gets one dialog before it runs.
- **A sandbox:** run tests in a macOS sandbox (`sandbox-exec` with a profile) that blocks writing
  outside the session folder, network access and reading private files like `~/.ssh`. Then running
  agent-written code can do little harm. `sandbox-exec` is deprecated but still works; check what it
  can and can't block, and how the extension would wrap the command.
- **Protect test files:** make writing test files always ask. `protectedPaths` only takes exact names
  today, so this would need patterns (`*.test.ts`). Simple, but asks often, and other files the tests
  import can still be edited without a dialog.

## Override the config from the user's pi folder

Today the config is only read from `pi-confirm.json` next to the extension. Make it possible to
override it with a `pi-confirm.json` in the user's pi folder (`~/.pi/agent/`, or wherever
`PI_CODING_AGENT_DIR` points; pi exports `getAgentDir()`), so the repo's file holds the defaults.
To decide:

- Merge per field: does the user's list replace the default list, or add to it? Adding is handy for
  `allowedTools`, but then a default can't be removed.
- If the user's file is invalid: every tool call asks, as today for an invalid config, with a warning
  that names the file.
- Read both on every tool call, as today, so changes apply immediately.
- Protect the user's config file from edits as well (`configFiles` in `toolPathIsAllowed`).

## Project-specific configs

Allow a `pi-confirm.json` in a project's `.pi/` folder (pi's folder for project configuration,
next to `.pi/settings.json`), so each project can allow its own commands and protect its own paths.
Example: allow `npm run typecheck` only in repos whose script is plain `tsc`. Allowed globally, it
runs whatever each repo's script says; that's why it was removed from the config.

To decide:

- **Trust.** A cloned repo could ship a config that allows anything. Options: only use it when pi's
  project trust is granted (see `docs/security.md` in `@earendil-works/pi-coding-agent`; check whether
  extensions can read that decision); or an own "allow" step pinned to the file's content, like
  `direnv allow`, that asks again when the file changes; or let project configs only restrict (more
  `protectedPaths` and `excludedBashCommands`), which is safe without trust.
- **Merging** with the global config (and the user's, see above): per field, add or replace.
- **Protection.** `.pi` is in `protectedPaths` already; also add the project config to `configFiles`,
  so the protection doesn't depend on the user's list.
- **Errors.** An invalid project config makes every tool call ask, with a warning naming the file.

## Validate the config with a schema

Some invalid configs are accepted today, and they quietly remove checks:

- `{ "name": "read", "paths": null }` is treated like no `paths`, so `read /etc/passwd` is allowed
  (`entry.paths ?? {}` in `toolRuleList` turns `null` into `{}`).
- Unknown top-level fields are ignored: a typo like `"protectedPath": [".git"]` protects nothing.
- A top-level array or `false` is accepted (harmless: it allows nothing).

Instead of more hand-written checks, describe the config once as a TypeBox schema (already a
dependency, used in `bash-summary.ts`), with `additionalProperties: false` on every object, and
derive the `AllowList` input type from it with `Static<typeof …>`. Validate with `Value.Check` and
report `Value.Errors`. Don't use `Value.Parse`: with the `correctiveParse` setting on, it removes
unknown keys and converts types instead of failing. Checks the schema can't express stay as code
after it: compiling the regexes, names in `protectedPaths` without `/`, loading the validators.

Add tests for the cases above, and update "Fallbacks" in README.md: unknown fields make the config
invalid.

## Parallel tool calls that ask at the same time

When the model makes several tool calls in one turn, more than one can need a dialog at the same
time (e.g. two `bash` calls that both ask). They should be queued, so each dialog is shown and
answered on its own, in order.

Investigate first:

- Does pi call the `tool_call` handler for parallel calls at the same time? `docs/extensions.md` in
  `@earendil-works/pi-coding-agent` says "Tool calls from one assistant message can run in
  parallel"; check the agent loop to be sure.
- What does terminal Pi do with a second `ctx.ui.confirm` while one is open: queue it, replace the
  first, or show both? Try it with two bash calls that ask, in one turn. Pi Desktop queues them
  itself (`src/main/pi-event-router.ts`).

Then implement: if neither queues, keep a queue in the extension (e.g. chain each dialog onto a
shared promise) so only one dialog is open at a time. Add tests for two calls that ask at once.

## A validator for codemode

pi's `codemode` tool (https://pi.dev/docs/latest/codemode) takes a JavaScript script as input, run
in a QuickJS sandbox. The script calls other tools (`tools.<name>(args)`), looks up tools
(`describeNamespace(name)`, `describeTool(name)`, `searchTools(query)`, `ALL_TOOLS`), runs non-LLM
models (`models.classify()`, `models.generateImages()`) and keeps values across calls
(`store`/`load`). `allowedTools` can only allow all scripts or none, so every script asks, even one
that only lists an MCP server's tools.

Add a validator for `codemode` that decides from the script. First rule: allow a script that only
calls `describeNamespace` (it reads nothing but tool descriptions, e.g. to find an MCP tool's
parameters before calling it). Anything else asks.

To find out first:

- Do the tool calls inside a script reach extension `tool_call` handlers? The docs say a call that
  "is blocked" rejects, which suggests yes. If so, each inner call is already checked on its own,
  and the validator only has to judge what isn't a tool call: `models.*` (sends data to a
  provider, costs money) and `store`. Then many more scripts could be allowed.
- Validators exist only for bash commands today (`bashValidators`). Add the same idea for tools,
  e.g. a `validator` field on an `allowedTools` entry, with the same contract: allow or reject, and
  say why.
- How to tell that a script only calls `describeNamespace`: parsing JavaScript safely is hard.
  Fail safe: accept only fixed forms, e.g. `return await describeNamespace("<name>")` with a plain
  string (and an optional `// @options` first line), and ask for everything else.
- Next candidates: `describeTool`, `searchTools`, `ALL_TOOLS`.

Scripts can also run tool calls in parallel, so this ties into "Parallel tool calls that ask at the
same time".

## Suggestions for pi

Changes for pi itself (`@earendil-works/pi-coding-agent`), to propose or open a PR for, not for this
repo. Before proposing, find the pi repository and look at how the relevant part works today.

### Export the path resolution used by the built-in tools

pi's tools resolve their `path` argument with `resolveToCwd` (`dist/core/tools/path-utils.js`), which
uses `normalizePath` (`dist/utils/paths.js`): it strips a leading `@`, turns `file://` URLs into
paths, expands `~` and normalizes Unicode spaces. Neither function is exported (not in
`dist/index.d.ts`, and the package's `exports` field only allows the main entry), so an extension that
checks paths before a tool runs, like pi-confirm, has to copy these rules and keep them in sync.

Proposal: export `resolveToCwd` (or `resolvePath`/`normalizePath`) from the package's main entry, so
extensions can resolve a tool's path exactly as the tool will.

## Suggestions for Pi Desktop

Changes for Pi Desktop (https://github.com/FaqFirebase/pi-desktop), to propose or open a PR for, not
for this repo. Before proposing, look at how the relevant part works on its latest main.

### Code blocks in confirmation dialogs

The dialog for `ctx.ui.confirm(title, message)` shows the message as plain text: `PromptBody` in
`src/renderer/src/components/extension-ui-dialog.tsx` renders it in a `<p>` with
`whitespace-pre-wrap`, in the normal font. Line breaks are kept, but a codemode script or a long
command is hard to read, and a ```` ``` ```` fence shows up as literal backticks.

Proposal: render fenced blocks (```` ``` ```` lines) in the message as `<pre>` in a monospace font,
with horizontal scrolling, and keep all other text plain. Plain-text messages from other extensions
look the same as before. Full Markdown (with the chat's renderer) would also give syntax
highlighting, but then links and especially images must be turned off, so an extension can't make
the dialog load a remote image.

Once it lands, change pi-confirm's dialog text: wrap the command or codemode script in a fence
and keep the summary and the reason it asks as plain lines above it. Other front ends then show the
fences as text, which still reads fine.
