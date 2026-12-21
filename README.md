# Sollama123.github.io

The account's GitHub Pages root: **https://sollama123.github.io/** serves the
[FocusLock AI](https://github.com/Sollama123/FocusLockAI) product website
(`website/` in that repository).

No website files live here. `.github/workflows/pages.yml` checks out
`Sollama123/FocusLockAI@main` and deploys its `website/` folder with the Pages
Actions pipeline (same artifact as the project site at
<https://sollama123.github.io/FocusLockAI/>). It runs on push to this repo, on a
schedule (hourly, to pick up FocusLock AI website changes), and on manual dispatch.

The ClearMic site remains at <https://sollama123.github.io/ClearMic/>.
