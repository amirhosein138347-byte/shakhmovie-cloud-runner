# ShakhMovies Cloud Runner

This repository hosts the **public GitHub Actions runner definitions** for the ShakhMovies / Scene Finder system. The application source, SQLite database, configuration, reports, media state, and delivery history remain in the private repository `amirhosein138347-byte/shakhmovie`.

The standard GitHub-hosted Ubuntu runner was smoke-tested successfully. Standard GitHub-hosted runners in public repositories are free; this is why the runner repository is public while all operational data stays private.

## How it works

- Hourly Scene Finder runs at :17 and :47, with the existing 30-post daily cap and 60/40 editorial preferences.
- Photoshoot Radar checks every 10 minutes and retains its immediate, strict gallery and image-quality gates.
- Instagram competitor monitoring runs every six hours.
- All three workflows share one concurrency group in this repository. They check out the private source, load the same private SQLite state, and write state/report updates back to the private source repository.
- Runtime v1.2.17 is downloaded from the private release and verified against both SHA-256 and GitHub's release digest.
- Public job logs deliberately do not print raw captions, profile results, media URLs, database records, or Telegram message identifiers.

**Do not run the old private-repository schedules at the same time.** The private workflows are being switched to an inert dispatch event so the public runner is the sole scheduled writer. The private source and its state are not copied into this public repository.

## Required Actions secrets

GitHub does not expose the values of existing Actions secrets, so their values cannot be copied or recovered through the GitHub connection. Add the same existing values manually from your secure records. Never paste them into chat or commit them into files.

Open **Settings → Secrets and variables → Actions → New repository secret** and add:

| Secret name | Value / permission |
|---|---|
| `SF_PRIVATE_REPO_TOKEN` | Fine-grained PAT limited to the single private repo `shakhmovie`, with **Contents: Read and write**. Required to check out code, download the private release, and commit SQLite/report state back to the private repo. |
| `GEMINI_API_KEY` | Existing Gemini API key used by Scene Finder. |
| `TELEGRAM_BOT_TOKEN` | Existing Telegram bot token used by the publisher. |
| `TELEGRAM_CHAT_ID` | Existing Telegram archive/group chat ID. |

Do not give the PAT access to other repositories or any permissions beyond Contents read/write. Set an expiry and rotate it when needed.

## Start safely

1. Configure all four secrets.
2. Open **Actions → ShakhMovies hourly content engine → Run workflow** and leave `dry_run=true` for the first complete pipeline check.
3. Run **ShakhMovies immediate photoshoot publisher** manually with `dry_run=true` as a separate validation.
4. Review the run summaries before relying on scheduled delivery.

**Automatic schedules are currently paused** because the destination repository has no credentials yet. After all four secrets are added and the read-only preflight passes, the scheduled triggers can be enabled. Until then, these workflows stay manual-only and no automatic Telegram publishing will run.

## Fifteen-day rotation

A private-repository Actions allowance is shared at the GitHub account/billing-cycle level, so switching between two private repositories every 15 days does not refresh it. Standard GitHub-hosted runners in public repositories are free. This runner can therefore stay active continuously; rotating the repositories is unnecessary.

## Safety and privacy

- Keep `shakhmovie` private.
- Never commit the private database, configuration, reports, runtime ZIP, tokens, cookies, or Instagram sessions here.
- Do not upload raw logs or artifacts from the private pipeline to this public repository.
- Do not create a second active publisher in the private repository. The public runner workflows are the only scheduled state writers.
