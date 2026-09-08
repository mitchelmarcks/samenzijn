# Contributing

## Local Workflow

1. Open this repository folder in VS Code.
2. Start a local webserver from the repository root.
3. Develop and test changes locally in your browser.
4. Commit changes with a clear commit message.
5. Push changes to GitHub.

## Start Local Server (PowerShell)

Run this from the repository root:

```powershell
python -m http.server 5500
```

Then open:

- http://localhost:5500

If `python` is not available in your terminal, use any static server you already have installed.

## Git Commands (PowerShell)

Run these from the repository root:

```powershell
git status -sb
git add -A
git commit -m "describe your change"
git push origin master
```

## Branch and Remote

- Active branch: `master`
- Remote: `origin` -> `https://github.com/mitchelmarcks/samenzijn.git`

## Commit Message Tips

- Keep messages short and specific.
- Prefer action-oriented messages, for example:
  - `Update hero copy and countdown text`
  - `Fix mobile spacing in gallery`
  - `Add map recenter button behavior`

## Notes

- Test in both desktop and mobile viewport before pushing.
- If you remove files intentionally, verify with `git status -sb` before commit.
