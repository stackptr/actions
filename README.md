# actions

Shared composite GitHub Actions and reusable workflows for [stackptr](https://github.com/stackptr) repos.

## slack-notify

Posts a status message to Slack as the Hypha bot with `chat.postMessage`: one format for CI failures, releases and deploys.

```yaml
notify:
  needs: [lint, build]
  if: failure()
  runs-on: ubuntu-latest
  # Main-only environment holding SLACK_BOT_TOKEN, so branch code never sees it
  environment: notify
  permissions:
    actions: read
  steps:
  - uses: stackptr/actions/slack-notify@<sha> # v1.0.0
    with:
      token: ${{ secrets.SLACK_BOT_TOKEN }}
      status: failure
      failed-jobs: true
```

In repos under stackptr/ops's baseline, `SLACK_BOT_TOKEN` lives in a main-only `notify` environment, never as a repository secret, so the job declares `environment: notify`. That also means only runs on `main` notify; failures on PRs show on the PR.

Pin a release's commit SHA with its version as a comment, as above; Dependabot bumps both when a newer release is tagged. Releases are listed on the repo's Releases page. The preview for that call is `:x: CI failed for Stroma (PR #659)`, with Failed and Trigger fields and links to the repo, commit and run.

A success message from a release workflow, which shouldn't fail the release if Slack is down:

```yaml
  - uses: stackptr/actions/slack-notify@<sha> # v1.0.0
    continue-on-error: true
    with:
      token: ${{ secrets.SLACK_BOT_TOKEN }}
      status: success
      title: llm-profile ${{ steps.release.outputs.tag }} released
      fields: |
        Release: <${{ github.server_url }}/${{ github.repository }}/releases/tag/${{ steps.release.outputs.tag }}|${{ steps.release.outputs.tag }}>
```

### Inputs

| Input | Default | Notes |
|---|---|---|
| `token` | required | Bot token (`xoxb-…`) with `chat:write`, plus `chat:write.public` or an invite to each channel. Not needed with `dry-run`. |
| `status` | required | `success`, `failure`, `cancelled` or `info`. Pass it explicitly: `job.status` isn't available in input defaults. |
| `channel` | `#updates` | Name or ID. |
| `title` | derived | Headline and notification preview. Derived as `<title-prefix> for <failed jobs> (<origin>)`; the `for …` part appears only with `failed-jobs`. |
| `title-prefix` | workflow name + `succeeded`/`failed`/`cancelled` | `info` uses the workflow name alone. |
| `fields` | | One `Label: value` per line. The value is mrkdwn: escape `&`, `<` and `>` in untrusted text. |
| `failed-jobs` | `false` | `true` lists the run's failed jobs and adds **Failed** and **Trigger** fields. Needs `permissions: actions: read`. |
| `github-token` | `github.token` | Used only for listing jobs. |
| `thread-ts` | | Reply in this message's thread. |
| `broadcast` | `false` | With `thread-ts`, also show the reply in the channel. |
| `dry-run` | `false` | Build the payload, skip the Slack call. |

Outputs: `ts` and `channel` of the posted message (feed them to a later call's `thread-ts` and `channel`), and `payload` in dry-run mode.

### Message format

- `text` is `<emoji> <title>` and is both the notification preview and the headline: success `:white_check_mark:`, failure `:x:`, cancelled `:warning:`, info `:information_source:`.
- One attachment colored by status (`#2EB67D`, `#CC0000`, `#ECB22E`, `#439FE0`) with a section of fields (`*Label*` over the value) and a context line `repo · short sha · View run`. A message with no fields and no context is plain text.
- Link unfurling is off.

`origin` in the title is `PR #<n>` for pull requests, `<branch> @ <short sha>` for pushes, the tag for releases, and `<ref> (<event>)` otherwise. **Trigger** is the PR link, the head commit's first line, the release link, or the event. Labels in **Failed** use a job's first matrix value when its name has one (`build (Stroma, aarch64-darwin, macos-latest)` shows as `Stroma`), otherwise its name.

User text (PR titles, commit messages, job names) is escaped, and everything is built with `jq` from `$GITHUB_EVENT_PATH`, so a quote or backslash in a title can't break the payload.

### Outside Actions

`notify.sh` is the sender and knows nothing about GitHub; the flake packages it for services (a systemd unit, for example):

```bash
SLACK_TOKEN_FILE="$CREDENTIALS_DIRECTORY/slack-token" SLACK_CHANNEL='#alerts' \
  NOTIFY_STATUS=failure NOTIFY_TITLE='backup failed on glyph' \
  NOTIFY_FIELDS=$'Unit: restic.service\nExit: 1' \
  nix run github:stackptr/actions#slack-notify
```

The variables are documented at the top of [`slack-notify/notify.sh`](slack-notify/notify.sh).

## approve (reusable workflow)

Approves PRs the repository owner authors, as the teleoid GitHub App, so they can auto-merge once CI passes under a ruleset that requires an approval. Agents' PRs, bots' PRs, drafts and forks are skipped. The caller needs an `approve` environment limited to `main`, with `APPROVER_CLIENT_ID` as a variable and `APPROVER_PRIVATE_KEY` as a secret, and teleoid installed with Contents and Pull requests read/write (its approval counts toward required reviews only with Contents: write).

```yaml
name: Approve my PRs

on:
  pull_request_target:
    types: [opened, reopened, synchronize, ready_for_review]

permissions: {}

jobs:
  approve:
    uses: stackptr/actions/.github/workflows/approve.yml@<sha> # v1.1.0
    secrets: inherit
```

`secrets: inherit` is required. A reusable workflow's `secrets` holds only what its caller passes, even in a job that declares an environment, so without it `APPROVER_PRIVATE_KEY` arrives empty and the token step fails. It also passes the caller's repository-level secrets; repos under stackptr/ops's baseline have none.

`pull_request_target` runs the caller from the default branch, so a PR can't change it; the reusable workflow never checks out the PR. A later push dismisses the approval and the next run approves again.

## update-flake (reusable workflow)

Updates the caller's `flake.lock` as the teleotrope GitHub App, opens a PR, waits for the required checks and merges it. Only for repos whose required checks build or check the flake: teleotrope bypasses the approval ruleset, so CI is the only gate on what it merges. The caller needs:

- an `update` environment limited to `main`, with `UPDATER_CLIENT_ID` as a variable and `UPDATER_PRIVATE_KEY` as a secret;
- teleotrope installed with Contents and Pull requests read/write;
- teleotrope as a bypass actor on the approval ruleset only, never on the one requiring CI.

For repos under stackptr/ops, its `flakeUpdates` option sets up the environment, the variable and the bypass; teleotrope's install and its sealed key are by hand. This repo calls its own copy by local path (`update.yml`).

```yaml
name: Update flake inputs

on:
  schedule:
    - cron: "10 5 * * *"
  workflow_dispatch:
    inputs:
      inputs:
        description: Flake inputs to update, separated by spaces or commas (blank updates all)
        type: string
        default: ""

permissions:
  contents: read
  checks: read
  pull-requests: read

jobs:
  update:
    uses: stackptr/actions/.github/workflows/update-flake.yml@<sha> # v1.2.0
    with:
      flake-inputs: ${{ inputs.inputs }}
    secrets: inherit
```

`secrets: inherit` is required, as for `approve`: without it `UPDATER_PRIVATE_KEY` arrives empty. The job asks for `contents`, `checks` and `pull-requests` read, to check out the repo and wait on the PR's checks; a reusable job's token gets no more than its caller grants, so the run fails unless the caller grants all three. Opening and merging the PR uses the app's token.

| Input | Default | Notes |
|---|---|---|
| `flake-inputs` | | Inputs to update, separated by spaces or commas. Blank updates every input on `gh/update-flake`; otherwise each name is checked against `flake.lock` (an unknown one fails the run) and the PR comes from `gh/update-flake-<run id>`, so neither the daily run nor another partial update overwrites it. |

The PR is titled `chore: update flake inputs` (or `chore: update <inputs>`), with `nix flake update`'s commit message as its body, and squash-merged with `--match-head-commit`. If nothing changed, no PR is opened. A failing required check fails the run and leaves the PR open; if the next run has nothing new to push, it restarts the PR's CI.

## Development

`nix flake check` runs shellcheck, builds the package and diffs every fixture in `slack-notify/test/cases` against its expected dry-run payload. `smoke.yml` posts real messages when dispatched.
