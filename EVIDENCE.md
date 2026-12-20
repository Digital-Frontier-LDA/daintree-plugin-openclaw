# Authoring evidence

Static authoring record for this plugin candidate. Checked 2026-12-12 UTC.
Everything below is read-only evidence from the pinned OpenClaw source and the
pinned Daintree schema. Nothing here was executed: no invocation, no
installation, no environment edits, no runtime, no build, no test, no network
call, no credentials, and no validation of the manifest. Validation of the
exact files stays with the PA on exact disposable copies.

## Identity pins

| Item | Value | Source |
| --- | --- | --- |
| OpenClaw version | `2026.12.10` | [package.json:3](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/package.json#L3) (`"version": "2026.12.10"`) |
| OpenClaw tag | `v2026.12.10` | [official release tag](https://github.com/openclaw/openclaw/releases/tag/v2026.12.10) |
| OpenClaw commit (peeled) | `0f68edcaed4adacaf1ce2df4d887bf603949b664` | pinned in the authoring brief |
| OpenClaw distribution | npm package [`openclaw`](https://www.npmjs.com/package/openclaw), `bin: { "openclaw": "openclaw.mjs" }` | [package.json:36-38](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/package.json#L36-L38) |
| Daintree schema (pinned) | [plugin.schema.json @ 65dbea3](https://raw.githubusercontent.com/daintreehq/daintree/65dbea3a71e9cf6dc4f312cea5387f400000689e/schemas/plugin.schema.json) | `$schema` in `plugin.json`; a copy of that revision was read for this authoring |
| Daintree engine floor | `>=0.54.0` (open-ended, never a caret) | `plugin.json` `engines.daintree` |

## Pinned source files (all at tag `v2026.12.10`)

Every source citation in this record is a file path at that tag; each row is a
click-through link to the pinned revision.

| File (tag path) | Used for |
| --- | --- |
| [package.json](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/package.json) | version (line 3); npm `bin` (lines 36-38) |
| [docs/cli/tui.md](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md) | `--local` (line 40), `--url` (line 41), gateway auth options (lines 42-44), `--session` (line 45), `--deliver` (line 46), `--message` (line 48), `--thinking` (line 47); local-mode notes (lines 108-118) |
| [docs/cli/resume.md](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/resume.md) | bare-picker and fuzzy-matching rules (lines 20-31); Gateway-only, never auto-starts (lines 48-49) |
| [src/cli/tui-cli.ts](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts) | TTY requirement (lines 24-26); local detection and conflict checks (lines 28-41); `runTui` call carrying `session` (lines 68-75); command registration and `chat`/`terminal` aliases (lines 82-88) |
| [src/cli/resume-cli.ts](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/resume-cli.ts) | the `resume` verb's options (lines 16-36) |
| [src/cli/program/build-program.ts](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/program/build-program.ts) | root program uses positional options (lines 11-12) |
| [src/tui/tui.ts](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/tui/tui.ts) | `ensureTool("fd")` during setup (lines 661-669); initial-message readiness gate (lines 1518-1527) |
| [src/agents/utils/tools-manager.ts](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/agents/utils/tools-manager.ts) | helper-tool install behavior (lines 265-282) |
| [Commander 15.1.0 `lib/command.js`](https://github.com/tj/commander.js/blob/v15.1.0/lib/command.js#L1666-L1687) | option-value consumption (lines 1666-1687) |

## The registered surface, and only that

`plugin.json` declares exactly one contribution, `contributes.agents[0]`:

| Field | Value | Why |
| --- | --- | --- |
| `id` | `openclaw` | the agent ID fixed by the brief |
| `name` | `OpenClaw` | display label |
| `command` | `openclaw` | the npm `bin` name, bare, resolved on `PATH` (package.json:36-38) |
| `args` | `["tui", "--local"]` | the ordinary candidate: the local embedded terminal UI only |
| `color` | `#F97316` | required 6-digit hex brand color |
| `iconId` | `./icons/openclaw.svg` | custom SVG mark shipped in the package (`icons/openclaw.svg`) |
| `executableNames` | `[]` | claims no terminal-pane promotion: other uses of the same CLI (Gateway TUI, `resume`, one-turn commands, aliases) must not be promoted to this agent |
| `initialPromptForm.interactive.args` | `["--message", "{prompt}"]` | the named Daintree interactive projection of the prompt: one `--message` argument |
| `initialPromptForm.headless.args` | `["--message", "{prompt}"]` | the named Daintree headless projection slot declares the same form, so it projects the same interactive TUI; headless behavior itself is held |

No `detection` block, no `resume` block, no `launchMcp`, no
`permissionBypassArgs`, no `nativePaths`, no `packages`, no
`supportsContextInjection`.

### Why `tui --local` is the registered args

- `--local` "Run against the local embedded agent runtime instead of a
  Gateway" — [docs/cli/tui.md:40](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L40).
- Local mode "uses the embedded agent runtime directly. Most local tools work,
  but Gateway-only features are unavailable" —
  [docs/cli/tui.md:108-109](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L108-L109).
- The local TUI requires an interactive TTY —
  [src/cli/tui-cli.ts:24-26](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts#L24-L26)
  (`requireInteractiveTty(TUI_REQUIRES_TTY)` at the top of `runTuiCliAction`).
- The `chat`/`terminal` aliases are the same local surface
  ([src/cli/tui-cli.ts:82-88](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts#L82-L88),
  aliases; `isLocal` true for them at
  [src/cli/tui-cli.ts:27-28](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts#L27-L28)),
  but the registered command names the canonical subcommand `tui` with
  `--local` explicit.

### Why `--message {prompt}` is the prompt form

- `--message <text>`: "Send an initial message after connecting" —
  [docs/cli/tui.md:48](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L48).
- The message is carried after connecting; the TUI stays up. There is no
  flag in the registered surface that closes after a reply, so neither
  declared mode carries a `caveat`.
- Daintree projects the prompt as one quoted argument replacing `{prompt}`
  exactly once, added after the registered args, separately for its named
  interactive and headless projection slots (contribution-points.md, Agents →
  First prompt). A blank or whitespace-only prompt trims to no prompt, so the
  launch falls back to the bare registered args in both declared forms.

## Projection, native behavior, holds

`fixtures/launch-v1.json` (schemaVersion 1, stable case ids) records three
distinct kinds of statement, named per case:

- **`daintree-projection`** — what this manifest's registered args and
  `initialPromptForm` project at launch, named for the Daintree slot
  (`interactive` or `headless`). Both slots project the same interactive local
  TUI; the headless slot is projection only and headless behavior is held.
- **`vendor-native`** — static behavior of the pinned OpenClaw source, read
  and recorded, never executed.
- **`admission-hold`** — offline admission holds: requests and runtime facts
  this static record does not answer.

The documented-and-held list:

1. **No headless or one-shot claim.** Both Daintree projection slots project
   an interactive TUI (the headless slot holds the same `--message` form). The
   vendor CLI's independent one-turn agent command needs a session/agent
   target and is intentionally out of scope. No target or Gateway fallback is
   projected anywhere in the manifest or the fixture.
2. **`--session` reaches the local entry too — and its limits.** The earlier
   wording that `--session` only selects a Gateway session is corrected: the
   pinned source passes the `--session` key into local mode as well, not only
   to a Gateway. The key defaults to `main` (or `global` when scope is
   global), and "inside an agent workspace it auto-selects that agent unless
   prefixed" ([docs/cli/tui.md:45](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L45)); the CLI carries the key through in both
   modes ([src/cli/tui-cli.ts:28-41](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts#L28-L41):
   `isLocal`, the conflict checks, and `session: resolved?.sessionKey ?? opts.session`;
   [src/cli/tui-cli.ts:68-75](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts#L68-L75):
   `runTui` called with `local: isLocal` and that same `session` value). A
   positional session target conflicts separately: it cannot be combined with
   `--session` ([src/cli/tui-cli.ts:39-41](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts#L39-L41))
   nor with `--local`/`chat`/`terminal`
   ([src/cli/tui-cli.ts:29-33](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/tui-cli.ts#L29-L33)).
   Local selection and its limits: no proof is recorded here that a local
   `--session` key resumes, captures or restores a specific prior local
   conversation; no exact resume or capture behavior is claimed, and no
   `resume` block is declared.
3. **Bare `resume` is Gateway-only.** `openclaw resume` with no query lists up
   to 50 sessions active in the last seven days; with a query an exact session
   key wins, otherwise matching requires a unique substring or fuzzy match
   across session keys, display names and labels
   ([docs/cli/resume.md:20-23](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/resume.md#L20-L23)).
   It never starts a Gateway automatically
   ([docs/cli/resume.md:48-49](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/resume.md#L48-L49)).
   It is not the local entry, and no `resume` block is declared.
4. **State lock.** Local mode requires exclusive ownership of the configured
   state directory and refuses while a Gateway or another embedded writer owns
   it ([docs/cli/tui.md:110-113](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L110-L113)).
   No automatic recovery or cancellation is declared.
5. **No delivery, no auth options, no settings.** `--deliver`
   ([docs/cli/tui.md:46](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L46)),
   `--token`/`--password`/`--tls-fingerprint`
   ([docs/cli/tui.md:42-44](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L42-L44)),
   `--url` ([docs/cli/tui.md:41](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/docs/cli/tui.md#L41))
   and every Gateway credential rule are not projected. OpenClaw reads its own
   config and state, so the plugin declares no settings of its own.
6. **"Local" is not "offline" and not "unconfigured".** Local mode still runs
   the embedded agent runtime, which reaches model providers through the
   user's OpenClaw configuration. The effective Flynn route, policies and
   real Linux proof therefore stay held by the admission process; nothing in
   this package asserts either.
7. **Runtime no-install hold.** The pinned TUI calls `ensureTool("fd")` during
   setup ([src/tui/tui.ts:661-669](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/tui/tui.ts#L661-L669)),
   and the tools manager may install the missing helper unless a usable helper
   is already present or an offline gate is in effect
   ([src/agents/utils/tools-manager.ts:265-282](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/agents/utils/tools-manager.ts#L265-L282)).
   This record neither invokes, installs, edits the environment for, nor
   asserts the absence or presence of any tool; the runtime no-install
   question is held for admission (fixture case `hold-runtime-no-install-fd`).

## Projection is not delivery

Option/literal argv projection in the fixture remains distinct from complete
runtime delivery. Three pinned facts mark the boundary:

- Commander 15.1.0 consumes the next token for a known required option
  ([Commander 15.1.0 `lib/command.js:1666-1687`](https://github.com/tj/commander.js/blob/v15.1.0/lib/command.js#L1666-L1687)),
  so a projected `--message --help` delivers `--help` as the option's value
  rather than triggering help.
- The OpenClaw root program uses positional options
  ([src/cli/program/build-program.ts:11-12](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/cli/program/build-program.ts#L11-L12)),
  so a token's role depends on parser state, not only on its text.
- The pinned TUI can withhold an initial message until the session is ready
  ([src/tui/tui.ts:1518-1527](https://github.com/openclaw/openclaw/blob/0f68edcaed4adacaf1ce2df4d887bf603949b664/src/tui/tui.ts#L1518-L1527)),
  so delivery timing is not asserted.

Every `argv` in the fixture is therefore a projection of the manifest's
declaration, never a runtime-delivery guarantee, and the caller-suffix case
states exactly that its inert example records appended tokens verbatim without
asserting that all appended flags become positional.

## Package boundary

The package is the proposed manifest plus its icon and README:
`plugin.json`, `icons/openclaw.svg`, `README.md`. `.dntrignore` keeps
`EVIDENCE.md` and `fixtures/launch-v1.json` out of it. There is no `dist/`,
no build, and no install step: this is a data-only registration, so nothing
is compiled and nothing is loaded from disk by the host beyond the manifest
and the icon.

## What was not done (by design, per the authoring brief)

- No manifest validation, lint, parse or load test. JSON well-formedness was
  checked by direct read; the PA validates the exact files on exact
  disposable copies.
- No invocation of `openclaw`, no installation, no environment edits, no
  runtime, no network access, no credentials, no customer or production data.
- No detection patterns: the TUI's boot, prompt and completion output was not
  observed, so no state patterns are declared and the agent runs as a plain
  named terminal whose working/waiting state Daintree does not track
  (contribution-points.md, Agents).
- No `detection`, no `resume`, no `launchMcp`, no `permissionBypassArgs`:
  each is a claim about runtime behavior that this static record does not
  support.
