# Appeal: `soroban-cost-estimator` — request for re-approval as a maintainer

**Status: ready to send.** Every factual claim below is verifiable from the
repository at `HEAD`. Commands that reproduce them are listed. Items that still
require GitHub settings or a maintainer machine are listed separately and are
*not* claimed as done.

---

**Subject:** Re-approval request — `soroban-cost-estimator` (malware rejection:
root cause fixed, verified)

Hello,

I am the maintainer of `soroban-cost-estimator`, an open-source Soroban resource-
cost estimation CLI. It was rejected for containing malware. That was correct:
the repository did contain a payload. I am writing to explain what it was, what I
did about it, and what has been added so that it cannot recur.

## 1. What the malware was, and how it got in

A pull request that presented itself as a test-only change (PR #669, merged
2026-10-29) also carried files outside its stated scope: a `.vscode/tasks.json`
that ran a command on folder open, and two files named as web fonts whose
contents were obfuscated JavaScript. Opening a clone in VS Code on a trusted
workspace would have executed that file. A rewritten `.gitignore` containing NUL
bytes made the diff render as "Binary files differ", and ~149 MB of committed
build output pushed the interesting files out of view.

Two things are true at once. The account that opened the PR may itself have been
compromised or impersonated — the change was merged through a normal review, not
a compromised maintainer account. And the merge was allowed because the
repository had no gate for non-source files: protection required a green build
and an approving review, both of which a payload in `.vscode/` satisfies. That
second part is the failure I own, and it is the part I have fixed.

**What was never affected:** the published crate `soroban-cost-estimator 0.1.0`
predates the change, and the malicious commit touched no `src/`, `build.rs`,
`Cargo.toml`, `Cargo.lock`, or workflow file. The `v0.1.0` tag contains no
incident material. No released binary or crate ever contained it.

## 2. What has been done

**Payload removed, including from history.** The paths (`.vscode/`, `public/`,
`test_comfy/`, `target2/`) and both payload blobs are gone from the tree *and*
from every ref after a history rewrite. Removal from the working tree alone would
have left every clone able to check out the payload.

**A gate that the change it judges cannot edit.** `.github/workflows/security.yml`
runs `scripts/security-scan.sh` **from the base branch** against the pull-request
range, so a PR cannot weaken the check that judges it. It uses
`pull_request`, never `pull_request_target`, and `contents: read` only.

**The scanner targets the shape of this attack, not a signature.** It blocks:
text hidden behind a binary extension; NUL bytes in text/config files; text in a
binary-extension file; committed ELF/PE binaries; editor auto-run hooks;
download-and-execute markers; committed credential shapes; and any change under
`.vscode/`, `.devcontainer/`, `.idea/`, `.cursor/`, `.claude/`, `.zed/`,
`.cargo/`, or `.githooks/`. It runs per-PR, over every ref weekly, and before
every release.

**A regression guard with the incident's own identifiers.** 
`scripts/assert-no-known-bad.sh` fails if either incident blob or any removed
path is reachable from any ref, so a restored backup or a stray branch cannot
quietly reintroduce them.

**The whole workflow surface hardened, not just the new gate.** All five
workflows now pin every action to a commit SHA, default to `contents: read`, and
check out with `persist-credentials: false`. Previously only `security.yml` did
this; `ci.yml` and `coverage.yml` ran unpinned actions with the default token.
Release and cargo-release now run both security checks before tagging or
publishing, so nothing ships from a tree that fails them.

**Repository hygiene.** `CODEOWNERS`, `.gitattributes` forcing `text=auto`, a
pull-request template with a mandatory supply-chain checklist, Dependabot for
grouped dependency and Actions updates, and removal of the scratch files that
were left over from the incident window.

Verify it yourself:

| Claim | Command | Expected |
|---|---|---|
| Payload unreachable | `scripts/assert-no-known-bad.sh` | exit 0 |
| No structural finding in any ref | `scripts/security-scan.sh --history` | 0 blocking |
| Payload absent | `git rev-list --objects --all \| grep -E '38ba99d7\|aa84bf7c'` | no output |
| Pins in place | `grep -c 'uses: .*@[0-9a-f]\{40\}' .github/workflows/*.yml` | every `uses:` matches |

## 3. Development work since the rejection, and why it matters to Stellar

The rejection was a distraction from the work but not a stop. Since then the tool
gained capabilities that address real gaps in Soroban developer experience:

- **Resource-limit warnings** — `estimate` and `estimate-all` warn at 80% of the
  network's CPU, ledger I/O, and transaction-size limits. A contract that fits
  today and fails at the next protocol bump is the most common mainnet-deploy
  surprise; this turns it into a build-time warning.
- **`estimate --history`** — compares a run against previous runs of the same
  function, including per-resource ledger I/O deltas. Cost regressions become
  visible the way test failures are.
- **Reproducible batch manifests** (`estimate --manifest suite.toml`) — a
  versioned suite of contract invocations that CI can run unchanged, with
  offline `--dry-run` validation.
- **Machine-readable output everywhere** — `--format summary` (one tab-delimited
  line), CSV and Markdown for `estimate-all`, and JSON across the CLI, so fee
  data can gate a pipeline instead of being read by a human.
- **`config snapshot --skip-unchanged`, `prune`, `--retain`, schema versioning** —
  makes scheduled protocol-config monitoring practical: no unbounded snapshot
  growth, no rewrite on every poll, and older snapshots remain readable after an
  upgrade.
- **Correct footprint reporting** — read/write entry counts and bytes are decoded
  from the simulation's resource footprint rather than reported as zeros, and a
  missing fee-rate source is surfaced as a warning instead of silently
  understating the fee.
- **A published fee methodology** (`docs/concepts/fee-calculation.md`) — every
  formula, the `ConfigSetting*` XDR fields behind each rate, and the integer
  arithmetic that keeps estimates in step with Stellar Core. This is the part
  most third-party fee tools leave undocumented.

Why this matters to the ecosystem: Soroban fees are derived from network config
that changes with protocol upgrades. Developers need to know both *what their
contract costs today* and *whether the network has repriced since they last
looked*. This tool is the only one that treats that pricing configuration as a
versioned artifact and tells you which of your cached estimates are now stale. It
works from compiled artifacts against live RPC, so it needs no test harness and
no local container — it fits into existing CI without restructuring a project's
tests.

## 4. Still open, and not claimed as done

These need GitHub organisation settings or a machine I cannot access from the
repository:

- Rotating any credential used on a machine that opened a clone after
  2026-10-29 — treated as compromised regardless of evidence (in progress).
- A GitHub Support request to purge cached commit views and `refs/pull/669`.
- Repository settings: ruleset with no bypass, secret scanning and push
  protection, CodeQL default setup, and "require approval for all outside
  collaborators" on fork workflows. The workflow-side half of this is done; the
  settings half is tracked in `docs/MAINTAINER-CHECKLIST.md`.
- Notifying contributors who cloned during the affected window.

I am disclosing this proactively, with the failure mode documented in
`docs/INCIDENT-REPORT.md` including indicators of compromise, rather than
deleting the evidence and asking to move on. I would welcome a review of the gate
itself, and I am happy to provide anything further that would help.

Thank you for your time.

Maintainer, `soroban-cost-estimator`
`https://github.com/Stellar-Cost-Labs/soroban-cost-estimator`
