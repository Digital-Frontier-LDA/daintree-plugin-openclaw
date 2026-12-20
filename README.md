# OpenClaw — Daintree plugin

Registers the OpenClaw CLI as a named Daintree agent. Data-only: a manifest
and an icon. No build, no worker, no panels, no commands of its own.

Maintained by Digital Frontier. The OpenClaw CLI is an OpenClaw Foundation
project.

## What it declares

One `contributes.agents` entry, `openclaw`:

- **Launch:** `openclaw tui --local` — the local embedded terminal UI. Local
  mode runs the embedded agent runtime directly; Gateway-only features are
  unavailable in it, and it requires an interactive TTY.
- **Prompt form:** `--message {prompt}`, in both the interactive and the
  headless slot. A launch that carries a prompt gets the prompt projected as
  a single quoted `--message` argument after the registered args. `--message`
  sends an initial message after connecting, so the projection is always the
  interactive TUI. A blank or whitespace-only prompt trims to no prompt, and
  the launch is the bare `openclaw tui --local`.
- **No pane promotion:** `executableNames` is `[]`, so running the same CLI
  for any other purpose in a plain terminal — a Gateway TUI, `resume`, a
  one-turn command, the `chat`/`terminal` aliases — is not promoted to this
  agent.

Pinned to OpenClaw `2026.12.10` (npm `openclaw`, tag `v2026.12.10`, commit
`0f68edcaed4adacaf1ce2df4d887bf603949b664`), read against the Daintree plugin
schema pinned in `plugin.json` (`engines.daintree >=0.54.0`).

## What it deliberately does not declare

- **No detection.** The TUI's screen output was not observed, so no
  working/waiting patterns are declared; the agent runs as a plain named
  terminal whose state Daintree does not track.
- **No resume.** Bare `openclaw resume` is Gateway-only (it lists up to 50
  sessions active in the last seven days, matches an exact session key first,
  then a unique substring or fuzzy match, and never starts a Gateway
  automatically), so it is not this registration's local entry and no
  `resume` block is declared. The TUI's `--session` key, by contrast, is
  passed to the local entry as well as to a Gateway (default `main`, or
  `global` when scope is global, auto-selecting the agent of the current
  workspace unless prefixed); this record claims no local resume, capture or
  restore of a prior conversation by that key, and a positional session target
  conflicts with both `--session` and `--local`.
- **No headless claim.** One-shot use of the local runtime is not projected;
  the vendor CLI's independent one-turn agent command needs a session/agent
  target and is out of scope.
- **No recovery or cancellation.** Local mode refuses to start while a
  Gateway or another embedded writer owns the configured state directory;
  what happens then is the vendor CLI's own business, not this plugin's.
- **No settings, delivery or auth options.** Gateway credentials,
  `--deliver`, `--url` and the like are not projected.

Projected launch argv is not complete runtime delivery: the pinned vendor
parser consumes the next token for a known required option (Commander 15.1.0,
`lib/command.js:1666-1687`), the root program uses positional options
(`src/cli/program/build-program.ts:11-12`), and the TUI can withhold an initial
message until the session is ready (`src/tui/tui.ts:1518-1527`). The runtime
no-install question is held: the TUI setup calls `ensureTool("fd")`
(`src/tui/tui.ts:661-669`), which the tools manager may install unless a
usable helper or an offline gate is present
(`src/agents/utils/tools-manager.ts:265-282`) — no invocation, install or
environment edit is made or asserted by this package.

"Local" does not mean offline or unconfigured: local mode still runs the
embedded agent runtime through the user's own OpenClaw configuration, so
provider routing and policies stay with that configuration. The admission
record behind this package, including the inert launch fixture, is
`EVIDENCE.md` and `fixtures/launch-v1.json` — kept out of the distributed
package by `.dntrignore`.
