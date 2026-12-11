---
description: "Module and component structure of the Go Alfred workflow: the single entry binary and its subcommands, the two Alfred triggers, the role of each directory, and key dependencies."
---
# Architecture

## Overview

An Alfred Workflow (Go): `cmd/clean-invisible-text-alfred` is the single
universal (amd64+arm64) binary `workflow/info.plist` invokes. Selected text
arrives as a script argument; clipboard text arrives via Alfred's own
`{clipboard}` placeholder (an Arguments and Variables node sets it into the
same `text` variable, so the Go side never reads the pasteboard itself).
Either way the binary writes that text to a temporary file, invokes the
pinned `clean-invisible-text` binary against it, and prints Alfred Script
Filter JSON. Clean's own clipboard replacement happens inside that same
process, since it's a required side effect of computing the result row;
Copy report instead flows out through `report`, an Alfred item variable,
into a native Copy to Clipboard output object in `workflow/info.plist` — no
script involved.
`scripts/build-workflow.sh` packages all of this into a signed, notarised
`.alfredworkflow`, verified inside Alfred's own Workflow debugger on
Apple Silicon. Testing on real Intel hardware remains open but is
optional/best-effort, not a blocker (issue #4) — Intel Macs are
increasingly rare, and the universal binary is already verified via
`lipo` at build time.

## Entry Points

- `cmd/clean-invisible-text-alfred` — subcommands `list`, `run`, one per
  `workflow/info.plist` Script Filter node (see the package doc comment in
  `main.go`). Copy report has no subcommand — it's a native Copy to
  Clipboard output object reading the `report` variable directly.

Two Alfred triggers reach it, per
[docs/specification.md](specification.md#entry-points), both fully wired
in `workflow/info.plist` with no manual setup required: a keyword (`cit`,
clipboard) and a Universal Action trigger (selected text) connected to the
keyword-less Script Filter node. See
[docs/alfred-workflow-notes/workflow-object-schema.md](alfred-workflow-notes/workflow-object-schema.md) for how the
Universal Action Trigger object's plist form was reverse-engineered (Alfred
doesn't document it) and a gotcha worth knowing if this wiring is ever
touched: two of this workflow's Script Filter nodes have no keyword, and
only one of them is the correct connection target.

## Directory Structure

| Directory | Role |
|---|---|
| `cmd/clean-invisible-text-alfred/` | The binary Alfred invokes; dispatches to `internal/action` and prints Script Filter JSON |
| `internal/action/` | Check/Reveal/Clean/Copy report orchestration and the Alfred result rows for each |
| `internal/cliinvoke/` | Runs the pinned CLI's `check`/`explain`/`fix --json`; classifies the Clean/Cleaned/Warning/Error state |
| `internal/scriptfilter/` | Alfred Script Filter JSON response types |
| `internal/clipboard/` | Writes the macOS pasteboard's plain-text representation only; never logs content. Reading is Alfred's own job (`{clipboard}` in `workflow/info.plist`) |
| `internal/tempinput/` | The private, single-use temp file `check`/`explain`/`fix` require as input ([ADR 0002](decisions/0002-file-based-cli-invocation.md)) |
| `internal/cliasset/` | Pinned CLI version/checksums and runtime binary selection ([docs/dependency-policy.md](dependency-policy.md)) |
| `workflow/` | `info.plist` (the Alfred object graph), `icon.png` |
| `scripts/fetch-cli-binaries.sh` | Downloads and verifies the pinned CLI release, stages it into `assets/bin/` (gitignored) |
| `scripts/build-workflow.sh` | Builds the universal binary and packages `workflow/` + `assets/bin/` into `dist/*.alfredworkflow` |
| `docs/` | Specification, dependency policy, ADRs |
| `docs/dev-charter/` | Shared dev-charter (`git subtree`) |

## Key Dependencies

| Library / Module | Purpose |
|---|---|
| [go-clean-invisible-text](https://github.com/y-marui/go-clean-invisible-text) | Pinned, checksum-verified CLI binary that performs all Unicode detection/cleaning ([docs/dependency-policy.md](dependency-policy.md)) |
| `pbcopy` (macOS system binary) | Pasteboard write (`internal/clipboard`) — no third-party Go module. Pasteboard reads use Alfred's own `{clipboard}` placeholder instead |
