# yawa-public

Public-facing parts of YAWA: feedback issues and the website (`docs/`), published at https://kevinweber.github.io/yawa-public/.

The app itself lives in a private repository.

## Website

Static HTML/CSS in `docs/`, no build step, no JavaScript, no external requests. Only public-safe content belongs here.

GitHub Pages: Settings > Pages > Deploy from a branch > `main` / `/docs`.

Placeholders for the owner to fill in are marked `class="todo"` (`grep -rn 'class="todo"' docs`). Remove them before publishing.
