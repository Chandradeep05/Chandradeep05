# GitHub Profile README + automation

This bundle is designed for the special GitHub profile repository:

`https://github.com/Chandradeep05/Chandradeep05`

## Included

- `README.md` — hybrid terminal-inspired profile page.
- `profile.config.json` — featured repository allowlist and update limits.
- `scripts/generate_profile.py` — fetches public GitHub data and refreshes README sections.
- `.github/workflows/refresh-profile.yml` — refreshes the README every 6 hours and on manual dispatch.
- `.github/workflows/contribution-snake.yml` — regenerates the contribution snake daily.
- `assets/header.svg` — local banner asset.

## 1. Create the profile repository

1. Sign in to GitHub as `Chandradeep05`.
2. Create a **public** repository named exactly `Chandradeep05`.
3. Initialize it with a README only if you want; this bundle contains its own README.
4. Upload/extract the contents of this ZIP into the repository root, preserving the `.github` folder.
5. Commit the files to the default branch (usually `main`).

Do not create a nested `chandradeep-github-profile/` directory inside the repository. The `README.md` and `.github/` folder must be at the repository root.

## 2. Enable Actions write permission

In the new repository:

1. Open **Settings → Actions → General**.
2. Under **Workflow permissions**, select **Read and write permissions**.
3. Save.

This is needed because the workflows commit the generated README and publish the snake SVG to the `output` branch.

## 3. Run the workflows once

1. Open **Actions → Refresh GitHub profile → Run workflow**.
2. Run **Generate contribution snake** the same way.
3. Check the workflow runs. The snake workflow creates/updates the `output` branch.
4. Reload your GitHub profile.

GitHub Actions can delay scheduled workflows during periods of high load. The README workflow runs every six hours; the snake runs once daily.

## 4. Configure featured projects

Edit `profile.config.json`:

- Keep `arth`, `astra-os`, and `astra-graph` if these are the projects you want to feature.
- Add or remove repository names under `featured_repositories`.
- The script reads descriptions, primary languages, stars and push dates from GitHub. It does not invent project claims.

The dynamic recent-repository list is separate and is generated from your recently pushed public, non-fork, non-archived repositories.

## 5. What updates automatically?

| Section | Source | Frequency |
|---|---|---|
| Featured project metadata | GitHub repository API | Every 6 hours |
| Recent public repositories | GitHub repository API | Every 6 hours |
| Recent public activity | GitHub Events API | Every 6 hours |
| Language breakdown | GitHub Languages API | Every 6 hours |
| Contribution snake | GitHub contribution graph via Platane/snk | Daily |
| Intro, experience, tech stack | Maintained in README | Manual |

## 6. Important limitations

- The Events API only exposes a limited window of recent public activity; it is not a complete audit log.
- GitHub may delay scheduled workflows. They are not guaranteed to run at the exact minute.
- The snake can be empty or delayed if GitHub's contribution graph has not updated yet.
- The workflow uses the repository-scoped `GITHUB_TOKEN`; no personal access token is required for this repository's public data and commits.
- Never put a personal access token, API key, or private information in `profile.config.json` or README.
- The language breakdown is an approximate byte-weighted aggregate over the 15 most recently pushed public repositories, not a measure of engineering proficiency.
- GitHub Actions scheduled workflows on public repositories can be disabled after prolonged repository inactivity. Check Actions if scheduled updates stop.

## 7. Troubleshooting

**README does not update**
- Open Actions and inspect the latest `Refresh GitHub profile` run.
- Confirm `README.md`, `profile.config.json`, and `scripts/generate_profile.py` are at the repository root.
- Confirm Actions are enabled and workflow permissions are Read and write.

**Contribution snake image is broken**
- Confirm the `Generate contribution snake` run succeeded.
- Check that the `output` branch exists and contains the SVG files.
- Confirm the README image URL points to `Chandradeep05/Chandradeep05/output/...`.

**Featured project is missing**
- Check the exact repository spelling in `profile.config.json`.
- Confirm the project repository is public and owned by `Chandradeep05`.

**The README workflow fails with a rate limit**
- Re-run it later. The script uses `GITHUB_TOKEN`, which has a higher API limit than unauthenticated requests.

## 8. Local test (optional)

Requires Python 3.10+ and a GitHub token with public read access:

```bash
# Linux/macOS
export GITHUB_TOKEN="YOUR_TOKEN"
python scripts/generate_profile.py

# PowerShell
$env:GITHUB_TOKEN="YOUR_TOKEN"
python scripts/generate_profile.py
```

Do not commit the token. GitHub Actions supplies `GITHUB_TOKEN` automatically.
