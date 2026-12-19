# RohitGautam11 — GitHub Profile README (v2)

## What changed in this version

- Updated the project showcase to use the live AI Centralized System repository URL verified on GitHub.
- Improved the layout with a two-column project showcase.
- Added a corrected snake workflow using `Platane/snk/svg-only@v3`.
- Added both light and dark snake SVG outputs.
- Added a GitHub `blob/...?...raw=true` image fallback in the README.
- Kept stats cards, technology icons, animated typing, and profile-view counter.

## Install / update

1. Download and extract this ZIP.
2. Open `https://github.com/RohitGautam11/RohitGautam11`.
3. Replace the repository's root `README.md` with this package's `README.md`.
4. Upload `.github/workflows/snake.yml` and preserve the exact folder path.
5. Commit both files to the repository's default branch (`main`).
6. Open **Settings → Actions → General**.
7. Under **Workflow permissions**, choose **Read and write permissions**, then save.
8. Open **Actions → Generate contribution snake → Run workflow**.
9. Wait for the run to complete successfully. It should create/update the `output` branch.
10. Refresh your profile. The snake image should then load.

## Git commands

From a local clone of your profile repository, copy the package files into it, then run:

```bash
git add README.md .github/workflows/snake.yml
git commit -m "Improve GitHub profile and add contribution snake workflow"
git push origin main
```

## Snake troubleshooting

- The SVG URL cannot work until the workflow has completed successfully and published the `output` branch.
- If the workflow fails with a permission error, check **Settings → Actions → General → Workflow permissions** and enable read/write access.
- Open the failed Actions run and inspect its logs. Do not create the `output` branch manually with an empty file.
- After a successful run, verify these files exist in the `output` branch:
  - `github-contribution-grid-snake.svg`
  - `github-contribution-grid-snake-dark.svg`

## Notes

- External image services (typing SVG, skill icons, stats cards, visitor counter, banner) can have outages or rate limits. They are decorative and do not affect your GitHub repository.
- Review the project descriptions and remove anything you do not want to showcase.
