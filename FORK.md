# AgentsView fork notes

Personal fork of `kenn-io/agentsview`. `main` carries upstream `main` plus this
fork's Delta and Zed additions. Last synced with upstream `main` on 2026-12-22
(parser data version 240).

## What this fork adds

- **Delta provider** (`internal/parser/delta*.go`): reads Delta threads,
  agent-spawned subagents, and forked threads from `<data dir>/data.sqlite`
  through the `delta` CLI (`AGENTSVIEW_DELTA_CLI` overrides the executable).
  Corpus fixtures are under
  `internal/parser/testdata/data-version-corpus/delta/`.
- **Zed subagent sessions**: subagent runs appear as linked sessions instead of
  being filtered out (`internal/parser/zed_helpers.go`).
- **Delta UI mark**: the sidebar uses the local `DeltaIcon.svelte` glyph and the
  coral agent accent.

## Running it locally

Only run it while using it, from a terminal:

```bash
agentsview daemon status    # should report no daemon running
agentsview serve            # foreground; opens the browser; Ctrl+C stops it
# or:
agentsview serve --no-browser   # then open http://127.0.0.1:8080
```

There is no launchd service. Closing the server (Ctrl+C) stops the web UI, sync,
and watchers. `agentsview daemon start|restart|stop` still exists if a
background server is wanted later.

Ordinary CLI commands (`agentsview session list`, `agentsview source sync`, …)
automatically start a background daemon when none is running; it exits after
`daemon_idle_timeout` (default 20m). To prevent that and stay strictly manual,
put this in the shell profile:

```bash
export AGENTSVIEW_NO_DAEMON=1
```

With that set, CLI commands use the foreground `serve` while it is running and
refuse to start a background daemon when it is not.

## Installing a build

From the repo root:

```bash
make install
```

This builds the frontend and Go binary and atomically installs
`~/.local/bin/agentsview`. It expects Bun 1.4.5 and a Go toolchain with CGO. If
the default `bun` is not 1.4.5, put the right Bun bin directory first on `PATH`
for that command only.

## Updating from upstream

1. Stop the foreground server (Ctrl+C) or run `agentsview daemon stop`.
1. Update `main` by merging (`git fetch upstream && git merge upstream/main`);
   avoid rebasing an already-pushed `main`.
1. Resolve conflicts. `docs/changelog.md` is the usual one: keep upstream's
   changelog and re-add the fork's Delta and Zed bullets under **New
   features**.
1. Run `make install`.
1. Start `agentsview serve` once and let startup finish.

Updating the Git checkout alone is not enough: the installed binary and any
running process stay old until `make install` and a restart/relaunch.

If `prek`/`mdformat` complains after a merge, format the changed markdown with
the invocation from `prek.toml` (`README.md` and
`docs/internal/session-format-sources.md` are checked; several docs pages,
including `docs/changelog.md`, are excluded there). `make docs-check` should
pass.

### Parser data-version bumps

Upstream periodically bumps the parser data version. If
`TestParsedOutputMatchesDataVersion` reports that `delta` needs a digest at the
new version, move Delta's record in
`internal/parser/testdata/data-version-output-digests/` from
`<old>-<digest>.json` to `<new>-<digest>.json` and update its `version` field.
Delete the old file. Keep upstream's records; the full rule is in
`docs/agents/storage.md`. If Delta's output changed, the test prints the new
digest/filename to use.

## Schema and parser upgrades

On first start, the new binary opens `~/.agentsview/sessions.db` and applies
schema/column migrations, index/FTS setup, and parser data-version upgrades
automatically. Do not delete or recreate `sessions.db`; an older binary will
refuse to open a newer archive rather than corrupt it. For a large parser
upgrade, startup may take longer or run a resync in the background; wait for it
to finish before judging missing sessions.

For a safety copy before a major update, stop the server and copy the archive
and config:

```bash
cp -a ~/.agentsview ~/.agentsview.bak-$(date +%F)
```

## Checks after a merge

```bash
go test ./internal/parser/
go test -tags fts5 ./internal/sync/
go test -tags fts5 ./internal/db/
go vet ./internal/parser/ ./internal/sync/ ./internal/db/
make docs-check
bun run --cwd frontend check
make test-frontend
```

Known macOS-only noise in the full suite, not caused by fork changes:
`TestMakefileRunsGoFromGOROOT` fails with `/usr/bin/make` 3.81, and
`TestPrepareHTTPSyncRecordsLockPathFailure` fails on macOS lock behavior. The
full `cmd/agentsview` package can hit Go's 10m timeout under parallel load;
focused tests in that package pass.
