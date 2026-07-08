# Pokémon Through Every Era — Trainer Trivia

A single-file, self-contained HTML quiz (25 questions, Kanto → Legends: Z-A). No build step, no dependencies to install — it just needs to be served as a static file.

## Deploy with GitHub Pages

1. **Create a new repository** on GitHub (e.g. `pokemon-quiz`). Public repos get free Pages hosting.
2. **Add `index.html`** to the repo root — this file is already named `index.html` so GitHub Pages will serve it automatically at the site's root URL.
   - Easiest way: on the repo page, click **Add file → Upload files**, drag in `index.html`, then commit.
   - Or from the command line:
     ```bash
     git init
     git add index.html
     git commit -m "Add Pokémon trivia quiz"
     git branch -M main
     git remote add origin https://github.com/<your-username>/pokemon-quiz.git
     git push -u origin main
     ```
3. **Turn on Pages**: in the repo, go to **Settings → Pages**. Under "Build and deployment", set **Source** to `Deploy from a branch`, pick branch `main` and folder `/ (root)`, then save.
4. GitHub will publish the site within a minute or two, at:
   ```
   https://<your-username>.github.io/pokemon-quiz/
   ```
   That URL is what you share.

## Making changes later

Any edit to `index.html` just needs a `git add`, `git commit`, `git push` — GitHub Pages redeploys automatically, usually within a minute.

No `.gitignore`, package.json, or CI config needed — it really is just the one file.
