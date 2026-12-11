# Fork maintenance (`avencera/iroh`)

This fork tracks upstream `n0-computer/iroh` releases with one atomic commit that adds borrowed QUIC address discovery (`RelayQuicConfig::host`) for relays behind HTTP-only proxies.

## Branch layout

- `base-v1.X.Y`: upstream `n0-computer/iroh` tag `v1.X.Y` (merge target for the release PR).
- `qad-host-v1.X.Y`: 1 atomic commit on top of `v1.X.Y`. Keep the latest `qad-host-v1.*` branch intact so the sync workflow can cherry-pick its tip commit onto future tags.

## Required repository setup

To let `.github/workflows/sync-qad-host.yml` push releases that touch `.github/workflows/*` and open failure issues automatically:

1. **Repository secret `SYNC_PAT`:** Add a fine-grained PAT (scoped to `avencera/iroh` with **Contents**, **Pull requests**, **Issues**, and **Workflows** read/write permissions) or classic PAT (`repo`, `workflow`). Without `SYNC_PAT`, the workflow falls back to `GITHUB_TOKEN`, which GitHub rejects whenever an upstream tag updates `.github/workflows/*`.
2. **GitHub Issues enabled:** Enable **Issues** under **Settings → General → Features** on `avencera/iroh` so cherry-pick, test, or push failures can open/update a tracking issue. When Issues are disabled, failures are still written to the Actions job summary and fail the run, while successful syncs skip issue cleanup cleanly.

## Automated upstream sync

`.github/workflows/sync-qad-host.yml` runs daily at 06:00 UTC and supports manual `workflow_dispatch` with an optional `tag` input (`v1.X.Y`).

1. Finds the latest stable upstream `v1.X.Y` tag. If `base-<tag>` and `qad-host-<tag>` already exist without a PR (for example after a transient PR-creation error), resumes PR creation directly.
2. Verifies the latest `origin/qad-host-v1.*` branch is a single non-merge commit on top of its matching upstream tag, then cherry-picks it onto `<tag>`.
3. Runs `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `relay_map` and `net_report` unit tests, and `wasm32-unknown-unknown` build checks across `iroh-relay` and `iroh`.
4. If clean, pushes `base-<tag>` and `qad-host-<tag>` atomically and opens a PR (`base-<tag>` <- `qad-host-<tag>`) on `avencera/iroh`.
5. If the cherry-pick, verification, or push fails, writes details to the workflow summary and opens or updates a single GitHub issue titled `Failed to sync borrowed-QAD patch to <tag>` (when Issues are enabled).

## Manual conflict resolution

If a release needs manual adaptation:

```sh
git fetch upstream --tags
git checkout -b base-v1.X.Y v1.X.Y
git checkout -b qad-host-v1.X.Y base-v1.X.Y
git cherry-pick origin/qad-host-v1.<prev>
# resolve conflicts and squash to 1 atomic commit on top of base-v1.X.Y
git push origin base-v1.X.Y qad-host-v1.X.Y
```
