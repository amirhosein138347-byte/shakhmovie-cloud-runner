# ShakhMovies Cloud Runner — Safe Validation

This public repository is a minimal, manual-only validation runner for the private ShakhMovies / Scene Finder runtime.

## What it does

The workflow downloads the private `Scene Finder Cloud Runtime v1.2.17` release, verifies its SHA-256 checksum and GitHub release digest, checks ZIP integrity and the version marker, installs dependencies, compiles the runtime, and runs its regression tests.

It does **not** publish to Telegram, scan Instagram, modify the private source repository, or schedule itself. No application source code, database, Telegram credentials, Instagram session, or private configuration belongs in this public repository.

A separate public-runner smoke test completed successfully on GitHub-hosted Ubuntu 26.04. It used the standard runner and did not access private code or secrets. This confirms that the public runner itself is available.

## One-time setup

Create a fine-grained personal access token in GitHub with:
- Resource owner: your GitHub account.
- Repository access: **Only select repositories** → `shakhmovie`.
- Repository permission: **Contents: Read-only**.
- No write permissions.

In this repository, open **Settings → Secrets and variables → Actions → New repository secret** and add:

- Name: `SF_PRIVATE_REPO_TOKEN`
- Value: the fine-grained token.

Never paste the token into chat or commit it to a file.

## Run

Open **Actions → ShakhMovies backup runtime validation → Run workflow** on branch `main`.

A successful run validates the published runtime package on this runner. It does not prove that live publishing is operational.

## Live failover safety

Do not turn this repository into a second live publisher yet. GitHub concurrency locks are repository-scoped, so a lock here cannot prevent a simultaneous run in the private repository. Running both publishers could create duplicate Telegram posts or conflicting state.

A live failover requires shared atomic delivery locking and one authoritative delivery-state store first. Until implemented and tested, keep this workflow manual and validation-only.
