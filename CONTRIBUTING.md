# Contributing to Learning OOP

Thanks for helping improve Learning OOP. To keep the app stable, all changes go through a pull request and are reviewed by the maintainer (@bilalahmad0081) before merging. Nobody pushes directly to `main`.

## Who should contribute
This project welcomes contributors with experience in HTML, CSS and JavaScript. If you're newer, you're welcome to open an **issue** with an idea or bug report instead.

## How to contribute
1. **Open an issue first** for anything bigger than a small fix, so we can agree on the approach.
2. **Fork** the repository and create a branch: `fix/short-name` or `feature/short-name`.
3. Make your change in `index.html` (the whole app lives in this one file).
4. **Test it** in a browser:
   - the setup flow (subject → skills → target → plan)
   - a test or assignment, using your own API key in Settings → AI connection
   - light, dark and a custom theme, on a phone-width and a computer-width window
5. Open a **pull request** that explains what changed and why, with a screenshot for visual changes.

## Rules
- Keep it one self-contained file with no build step.
- Never commit API keys or personal data.
- Treat all AI replies and user input as text, never as HTML (use the existing `esc()` helper).
- Don't break saved data: if you change the stored structure, update `migrate()` so old progress still loads.
- Keep the focus feature: the AI should only work on the learner's chosen subject.

## Review
The maintainer reviews every pull request and may ask for changes. Pull requests that skip testing or break existing saved progress won't be merged.
