# Keito coding-agent capture adapters

These adapters connect selected Claude Code and Codex lifecycle events to the
Keito CLI's metadata-only capture core. The CLI owns exact interval accounting,
repository consent, the durable queue and canonical session delivery. Authorized
review controls whether activity becomes a client charge.

This branch is a capture-contract candidate. Installed files and passing local
adapter tests do not establish real harness dispatch, trusted hooks, successful
API delivery or demo readiness. Qualify exact CLI, adapter and harness artifacts
before use; the implementation does not claim usage capture or actual provider
costs without separate evidence.

## Install selected adapters

Use a CLI release that exposes `keito capture --help`. CLI installation defaults
to its bundled skill, so its tested payload and runtime travel together:

```bash
brew install osodevops/tap/keito
keito auth login
keito skill install --agent claude-code --agent codex
```

For an opt-in tester prerelease, use its exact checksum-verified archive in a
separate versioned directory and invoke that CLI explicitly. The stable bootstrap
and Homebrew do not select prereleases. Keep the verified stable CLI separately;
rollback requires disabling capture and removing the selected candidate adapters
before switching back, rather than running new hooks against an older CLI.

Select only `--agent codex` or `--agent claude-code` for a single harness. The
portable installer also requires explicit targets:

```bash
keito-time-track/installers/install.sh --agent claude-code --agent codex
```

Installers require Bash and a compatible native Keito CLI with its verified matching
`keito-capture-guard` executable. The optional setup picker uses jq. Production
capture, installation and mapping publication require no Python runtime. Native
artifact and real-harness qualification remain pending for this candidate. The
installer records the selected installed harness version when available. Record
exact versions alongside artifact and lifecycle qualification evidence; version
metadata alone is not a compatibility certification.

Existing unrelated hooks and plugin settings are preserved. Legacy Keito
financial hooks or a simultaneous Keito Claude plugin require an explicit
`--confirm-migration` after review. A legacy payload is retained in a hidden
backup beside the skill. Do not install both plugin and direct hooks to the same
harness. The shared core still must deduplicate repeated lifecycle delivery.

Codex `features.hooks`, managed configuration and hook-trust records are never
changed by these installers. Review/enable hooks through normal Codex settings
and trust prompts. Do not bypass trust. Updating executable hooks may require
renewed review. `capture-install.json` records trust as unknown and delivery as
unverified until a real qualification establishes them.

## Approve a repository mapping

From the intended repository, select existing records and approve the mapping:

```bash
keito-time-track/scripts/setup-wizard.sh --agent claude-code --agent codex --install-worker
```

For scripted setup, use the CLI directly with explicit project/task IDs and
confirmation after inspecting the capture policy:

```bash
keito --workspace <workspace-id> capture setup --agent codex \
  --client <client-id> --project <project-id> --task <task-id> \
  --write-hint --confirm --install-worker
```

`--install-worker` explicitly requests the local background uploader service on
macOS. The picker previews that request before confirmation. Omitting it approves
local queuing only; run the explicit worker setup before claiming automatic
healthy delivery. The CLI owns service installation and runtime-hash checks.

The user-owned consent ledger is outside the repository. Cloning an enabled
`.keito/config.yml` never approves collection. Changed or inaccessible mappings
hold uploads rather than choosing another client. Legacy config is a mapping
hint only; installation does not backfill historical sessions.

## Lifecycle and controls

| Harness event | Local capture operation |
| --- | --- |
| SessionStart | Preserve/open exact session identity |
| UserPromptSubmit | Open the observed turn |
| Stop | Checkpoint the completed turn |
| Codex Interrupt / Claude StopFailure | Preserve incomplete interval evidence |
| SessionEnd | Finalize without inventing a missing stop time |

`hooks/session-end.sh` remains a compatibility alias for **Stop**, because old
installations registered that filename at turn end. Actual SessionEnd uses
`session-finalize.sh`. All scripts are thin delegates; none calculates duration,
searches another session, reads transcripts or submits ordinary time entries.
The dispatcher directly becomes the verified native guard, preserving the owned
process identity. It starts no background shell watchdog or timer process. The
native guard/core enforce their existing admission and observation bounds;
silence does not mean capture or delivery passed. Inspect CLI status after a
refusal, timeout or interrupted handoff.

```bash
keito capture status --json
keito capture preview --session <session-id> --json
keito capture sync
keito capture pause --repo
keito capture resume --repo
keito capture disable --repo
keito-time-track/installers/uninstall.sh --agent codex
```

Installers first durably publish a checksummed hidden generation under the
selected harness's `.keito-capture-generations` directory. Registered commands
point there; a version update never overwrites an executable used by an existing
registration. The JSON switch precedes replacement of the discoverable skill.
A private journal restores interrupted skill discovery on the next invocation,
including after SIGKILL. Normal termination also performs recovery. Immutable
generations remain available across each publication boundary.

Uninstall removes recognized integration-owned registrations and an unmodified
installed discovery payload. Generations are deliberately retained for recovery
and rollback; review all remaining configurations before manually removing them.
Commands that merely mention an adapter path, or combine it with another
executable, are preserved for review rather than silently deleted. Unrelated hooks
remain intact even when they share a registration group.
Modified files, malformed settings, symlinked harness/skills parents or leaves, and concurrent installation fail
with recovery instructions. Configuration replacement is atomic per file;
unrelated applications do not participate in the installer's lock. The installer
checks the original bytes again immediately before publication, after journal
and temporary-file fsync. Detected changes are preserved and reported. A writer
can still race between that final comparison and replacement: this is not
cross-application compare-and-swap. Avoid editing the selected settings during
installation and review any reported conflict before retrying. No API keys or raw event
payloads are stored in the installer manifest.

Repository setup holds a separate local lock and records private recovery data
before publishing its candidate hint. A core refusal restores the exact previous
hint, including a disabled mapping. SIGTERM restores it; the next setup recovers
a SIGKILL journal without replaying consent, then stops for status inspection.
If core consent committed just before failure, the restored hint differs from
that binding and the CLI holds capture until explicit review/reapproval. A
detected external mapping edit is preserved and reported with its recovery
journal retained for inspection. Candidate publication and restoration recheck
the expected bytes after temporary-file fsync, immediately before replacement;
as with settings, an unrelated writer can still race that final comparison and
rename. Avoid editing the mapping during setup. On a detected conflict, preserve
the hint and journal, inspect `keito capture status`, then explicitly reconcile
the intended mapping and recovery metadata before reapproving. Never delete the
journal or retry consent blindly.

## Claude plugin candidate

The root `hooks/hooks.json` supplies the same five Claude lifecycle boundaries.
Plugin installation uses Claude's normal marketplace workflow; do not combine
it with direct installation. The native guard/core pair is configured by managed
direct installation. A plugin-only installation does not establish that pair
and remains unqualified. Plugin hooks use `KEITO_HARNESS_VERSION` when set,
otherwise `unknown`; an unknown version cannot satisfy the real-harness release
gate. Direct installation pins the observed version in its registered command.

## Privacy and financial meaning

Each lifecycle handoff first publishes a private, content-free invocation flag
before starting the CLI. The guard passes stdin through without reading it and
does no accounting, transcript parsing or network work. Only the CLI's exact
private durable acknowledgement permits flag removal; process exit alone does
not. Cleanup checks the held marker's exact bytes, size, ownership and inode;
detected edits remain retained. An unrelated writer can still race the final
check and unlink, so this is not universal filesystem compare-and-swap. The guard
runs as a small native Rust executable with no network or database runtime.
Managed installation binds the exact release core/guard paths and SHA-256 hashes
in its local receipt and immutable hook generation. These local identities are
operational metadata and are not included in outbound capture evidence. The
main CLI verifies the release pair; a local manifest alone does not grant trust.
The dispatcher requires the selected absolute `KEITO_CAPTURE_GUARD_BIN` and
`KEITO_CLI_BIN` paths and never substitutes an unverified runtime from PATH.
A missing executable,
timeout or pre-handler death after publication therefore leaves evidence
for the next core run. Live flags block delivery; abandoned flags require the
core to hold uncertain evidence for inspection and recovery. Do not manually
delete these flags to resume collection. Inspect `keito capture status` and use
the documented `keito capture recover --confirm` workflow.

The guard uses the effective OS user's capture directory (or an explicit
operational `KEITO_CAPTURE_HOME` override), rejects symlinked parents, and retains
only a random nonce plus fixed classification bytes. Its short publication lock
protects flag creation and acknowledgement cleanup; no SQLite or network work
runs under that lock. A killed preparation remains classifiable. The dispatcher preserves the guard's directly owned PID; there is no shell
timeout signal or background watchdog. Native bounds do not preempt a
nonreturning OS operation. This cannot certify a boundary before the guard
executes its first durable filesystem instruction, or when
storage cannot retain any failure evidence. Such unrecordable startup/storage
failures remain qualification limits, not successful capture.

Raw hook JSON flows only through transient local stdin to the CLI allowlist.
These scripts never persist it, read the transcript path or emit CLI output into
model context. Default outbound evidence excludes prompts, assistant prose,
code, full paths, branches and secrets. Exact observed duration may include tool
or approval waits within a turn; it is not human effort or vendor cost.

New capture must remain nonbillable pending server-authorized review. Token
usage, estimated provider cost, actual expenditure and client charges are
separate facts. Installing these adapters proves none of those financial facts.
See the qualified product release and review UI before claiming a working
end-to-end billing workflow.

## Local verification

```bash
tests/run.sh
find keito-time-track tests -name '*.sh' -print0 | xargs -0 -n1 bash -n
find keito-time-track tests -name '*.sh' -print0 | xargs -0 shellcheck -P keito-time-track
npx --yes skills-ref@0.1.5 validate keito-time-track
jq empty .claude-plugin/plugin.json .claude-plugin/marketplace.json hooks/hooks.json
```

Shell delegation tests use an explicitly isolated temporary HOME/capture root and
fake native executables. Native filesystem, ownership, recovery and publication
fault tests live with the Rust CLI. Historical Python tests are retained as
development-only reference outside the installed skill. No local tests qualify
real Claude/Codex dispatch, provider usage, network delivery or invoices.
