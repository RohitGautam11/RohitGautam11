# GitHub Profile README — RohitGautam11

## Files included

- `README.md` — your profile page.
- `.github/workflows/snake.yml` — automatically generates and publishes the contribution snake animation.

## Install

1. Create a **public** GitHub repository named exactly `RohitGautam11`.
2. Make sure the repository owner is `RohitGautam11`.
3. Upload `README.md` to the repository root.
4. Upload `.github/workflows/snake.yml` while preserving the folder structure.
5. Open the repository's **Settings → Actions → General** and make sure Actions are enabled. The workflow has `contents: write` permission declared in the YAML.
6. Open the **Actions** tab, select **Generate contribution snake**, and click **Run workflow**.
7. When it succeeds, an `output` branch will be created. The snake animation will then appear in your profile README.

You can also push the files with Git:

```bash
git clone https://github.com/RohitGautam11/RohitGautam11.git
cd RohitGautam11
# Copy README.md and the .github folder into this repository
git add README.md .github/workflows/snake.yml
git commit -m "Add modern GitHub profile README"
git push origin main
```

## Before publishing

- Check that the featured project links are correct and that those repositories/projects are public or otherwise accessible.
- Replace or remove any project you do not want to feature.
- The profile stats, typing animation, visitor counter, and contribution snake use third-party services. They may occasionally be rate-limited or unavailable; your README and repositories will still work.
- The GitHub stats cards are community-hosted services, not official GitHub statistics. They may not display private-repository activity unless configured by their service.
