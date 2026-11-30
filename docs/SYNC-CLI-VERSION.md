# Keep the CLI version current

The billing endpoints refuse a stale `x-command-code-version`, so
`packages/provider/src/cliVersion.ts` tracks the version npm publishes for
`command-code`. Do not hand-edit it in a pull request.

`pnpm sync:cli-version` rewrites the constant from the registry;
`pnpm sync:cli-version --check` exits non-zero when it drifts.

## The workflow

`.github/workflows/sync-cli-version.yaml` runs daily, and on demand through
`workflow_dispatch`. It commits the bump to `chore/sync-cli-version` and opens
or updates one pull request against the default branch.

Two repository settings have to stay on, or the run fails after it has already
pushed the branch:

- **Settings → Actions → General → Workflow permissions** must allow read and
  write, since the job pushes a branch.
- **Settings → Actions → General → Allow GitHub Actions to create and approve
  pull requests.** Without it `gh pr create` fails with
  `GitHub Actions is not permitted to create or approve pull requests`.

The branch survives either failure, so the next run opens the pull request once
the setting is back; nothing needs rebasing by hand.

## Reviewing the pull request

The `check` workflow runs `pnpm check` on it. For a pull request the bot opened,
GitHub may hold the run at `action_required` under **Settings → Actions →
General → Fork pull request workflows** even though the branch is in this
repository. Approve the run, or re-run it, and the two matrix jobs report.

The only expected change is the one line in `cliVersion.ts`; a pull request that
touches anything else is not the sync.
