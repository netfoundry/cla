# CLA Setup Guide for Repository Maintainers

This guide explains how to enable CLA checking on repositories in the NetFoundry, OpenZiti, or OpenZiti-Test-Kitchen organizations.

## How It Works

- Contributors sign the CLA **once** by commenting on any PR
- Their signature is stored in a versioned JSON file (e.g., `v1.2/cla.json`) in this repo
- All future PRs from that contributor automatically pass
- Organization members/owners are automatically skipped (covered by employment agreements)

## Quick Start (per repo)

Once your org is set up (see below), enabling CLA on a repo is just:

```bash
mkdir -p .github/workflows
curl -so .github/workflows/cla.yml https://raw.githubusercontent.com/netfoundry/cla/main/workflow-template/cla.yml
```

That's it. The workflow calls the reusable workflow in this repo, so all logic is centralized.

## Prerequisites

### 1. GitHub App (one-time setup)

A GitHub App named "NetFoundry CLA" (or similar) with:
- **Permissions:** Contents (read and write)
- **Installation:** Installed on all three organizations

### 2. Organization Secrets

Each organization needs these secrets:

| Secret | Description |
|--------|-------------|
| `CLA_APP_ID` | The GitHub App's numeric ID |
| `CLA_APP_PRIVATE_KEY` | The GitHub App's private key (PEM format) |

## Adding a New Organization

To enable CLA checks for a new organization (e.g., openziti, openziti-test-kitchen):

### Step 1: Install the GitHub App

1. Go to the GitHub App settings: https://github.com/organizations/netfoundry/settings/apps
2. Click on the CLA app
3. Click "Install App" in the left sidebar
4. Select the organization to install on
5. Choose repository access:
   - "All repositories" (recommended) - automatically covers new repos
   - Or select specific repositories

### Step 2: Add Organization Secrets

1. Go to Organization Settings → Secrets and variables → Actions
2. Click "New organization secret"
3. Add `CLA_APP_ID`:
   - Name: `CLA_APP_ID`
   - Value: (the App ID from the GitHub App settings page)
   - Repository access: "All repositories" or select specific ones
4. Add `CLA_APP_PRIVATE_KEY`:
   - Name: `CLA_APP_PRIVATE_KEY`
   - Value: (the private key PEM content, including BEGIN/END lines)
   - Repository access: Same as above

### Step 3: Add Workflow to Repositories

**This is all you need to do per repo** - just copy one file:

```
workflow-template/cla.yml  →  .github/workflows/cla.yml
```

The workflow is minimal (just calls the reusable workflow in this repo). All logic lives in `netfoundry/cla`, so updates happen in one place:

```yaml
name: "CLA Check"
on:
  issue_comment:
    types: [created]
  pull_request_target:
    types: [opened, closed, synchronize, labeled]

permissions:
  actions: write
  contents: read
  pull-requests: write
  statuses: write

jobs:
  cla:
    uses: netfoundry/cla/.github/workflows/cla-workflow.yml@main
    secrets:
      CLA_APP_ID: ${{ secrets.CLA_APP_ID }}
      CLA_APP_PRIVATE_KEY: ${{ secrets.CLA_APP_PRIVATE_KEY }}
```

**Using gh CLI to add to multiple repos:**

```bash
for repo in repo1 repo2 repo3; do
  gh repo clone "openziti/$repo" "/tmp/$repo"
  mkdir -p "/tmp/$repo/.github/workflows"
  cp workflow-template/cla.yml "/tmp/$repo/.github/workflows/cla.yml"
  cd "/tmp/$repo"
  git add .github/workflows/cla.yml
  git commit -m "Add CLA check workflow"
  git push
  cd -
done
```

## Testing

1. Add the workflow to a test repository
2. Create a PR from an account that hasn't signed the CLA
3. Verify the bot comments asking for a signature
4. Sign by commenting: `I have read the CLA Document and I hereby sign the CLA`
5. Verify the signature appears in the versioned `cla.json` (e.g., `v1.2/cla.json`) in this repo
6. Verify the PR status check passes

## Who Is Exempt

The workflow automatically skips the CLA check for anyone with **write**,
**maintain**, or **admin** permissions on the repository — even if they open a
PR from a fork. This covers org members in teams with write access, direct
collaborators, and repo owners.

## Bot Allowlist

These accounts bypass the CLA check:
- `dependabot[bot]`
- `renovate[bot]`
- `github-actions[bot]`

To add additional users (e.g., contractors not in the org), either:
- Add them to the allowlist in `cla-workflow.yml`
- Or add them directly to the current version's `cla.json`

## Waiving the CLA on a single PR (`cla-waived` label)

Sometimes a PR should not require a CLA at all: a docs-only change, an `adopters.md`
entry, a contribution a maintainer is willing to vouch for, etc. Apply the
**`cla-waived`** label to the PR and the CLA check is skipped for that PR.

- The label is a maintainer vouch: only users with **triage**, **write**, **maintain**,
  or **admin** on the repo can apply labels, so the waiver is inherently gated.
- Applying the label fires a `pull_request_target` `labeled` event, which re-runs the
  workflow and clears the check. (This requires `labeled` in the caller's
  `pull_request_target` types -- it is included in the template. Older caller files
  without it still work via a `recheck cla` comment.)
- The waiver is per-PR. It does not record a signature, so the contributor will still be
  prompted on their next PR unless they sign or get allowlisted.
- Create the `cla-waived` label in each repo where you want to use it (GitHub does not
  share labels across repos). Any color/description is fine; only the exact name
  `cla-waived` is matched.

## Recording Offline Signatures

When a contributor (typically a corporate contributor) signs the CLA out-of-band -- emails us a
signed PDF, signs on paper, etc. -- they have no PR comment for the bot to record. Use the
**Record offline CLA signature** workflow in this repo to add them to the ledger:

1. Go to the Actions tab in `netfoundry/cla`.
2. Select "Record offline CLA signature" -> "Run workflow".
3. Fill in:
   - **username** -- the contributor's GitHub handle (with or without `@`).
   - **reason** -- short justification, e.g. `Signed ICLA emailed 2026-05-17, Acme Corp`. This is
     stored in the JSON entry as a `note` field and in the commit message, so future maintainers
     can answer "why is this person in the ledger without a sign comment?".
   - **cla_version** -- defaults to `v1.2`; change when a new version is current.
4. Run. The workflow resolves the user's numeric GitHub id, appends an entry to
   `<version>/cla.json`, and commits to `main` as `nf-cla-bot[bot]`.

The workflow refuses to add a duplicate (it matches by numeric id, so a later username change does
not bypass the check) and fails loudly if the GitHub user does not exist.

### Running locally

All logic lives in `scripts/add-cla-signature.sh`, so you can preview a change before pushing:

```bash
GH_TOKEN=$(gh auth token) bash scripts/add-cla-signature.sh \
    --username someone \
    --reason "Signed ICLA emailed 2026-05-17, Acme Corp" \
    --no-push
```

`--no-push` leaves the commit local. Drop the flag (and use a token with write access to
`netfoundry/cla`) to push directly.

## CLA Documents

The workflows link to the official NetFoundry CLA PDFs:
- **Individual CLA:** https://github.com/netfoundry/cla/raw/main/v1.2/NetFoundry-ICLA-v1.2.pdf
- **Corporate CLA:** https://netfoundry.io/docs/assets/files/NetFoundry-CCLA-a68e768031f697589e7d435f17e0cf31.pdf

If these URLs change, update the `path-to-document` value in `cla-workflow.yml`.

## Updating the CLA Version

When you release a new version of the ICLA (e.g., v1.3, v2.0), no changes are needed in any other repository - the
reusable workflow handles everything centrally.

1. Add the new PDF to a new version directory, named to match: `vX.Y/NetFoundry-ICLA-vX.Y.pdf`
2. Set `CLA_VERSION` at the top of `.github/workflows/cla-workflow.yml` to `vX.Y`
3. Set the default `cla_version` in `.github/workflows/add-cla-signature.yml` and `scripts/add-cla-signature.sh`
4. Commit and push to `main`

New signatures go to `vX.Y/cla.json`, which is created automatically when the first contributor signs.

Signatures on earlier versions stay valid. On each fork PR, the workflow reads every other `v*/cla.json` in this repo
and adds committers whose numeric GitHub id appears there to the allowlist, so they are not asked to sign again. To
force everyone to re-sign a new version instead, remove that lookup from the `check-perms` step.

## Troubleshooting

**"Failed to create token for cla: Not Found"**
- The GitHub App is not installed on the organization
- Or the App doesn't have access to the `netfoundry/cla` repository
- Go to the App's installation settings and ensure `cla` is included

**"Resource not accessible by integration"**
- The `CLA_APP_ID` or `CLA_APP_PRIVATE_KEY` secrets are missing
- Or the secrets aren't accessible to the repository running the workflow
- Check organization secret settings and repository access

**Bot doesn't comment on PRs**
- Check that the workflow file is in `.github/workflows/cla.yml`
- Check the Actions tab for workflow run errors
- Ensure `pull_request_target` trigger is present (not just `pull_request`)

**Signatures not being recorded**
- The GitHub App needs Contents (read and write) permission on `netfoundry/cla`
- Check that the App is installed with access to the `cla` repository
