# How to update the homepage

Live: https://jgesteves89.github.io/
Repo: https://github.com/JGEsteves89/JGEsteves89.github.io (personal account JGEsteves89, branch `main`). Local folder: ~/claude/homepage

## Add a new site (one line)
1. Open `links.json`. Add one line in the right section (Learning, Community, Tools, Projects). Add a new section if none fits:
   `{ "name": "Name", "desc": "Short plain description.", "url": "https://..." },`
2. Commit and push to `main` (`gh auth switch --user JGEsteves89` first if needed).
3. Wait about 1 minute. Open https://jgesteves89.github.io/ at phone size. Click the new link: it must open (no 404).

## Rules
- PUBLIC links only. Never add: private/link-mode/code-mode pages, kids' names, phone numbers, work (Hercules) links, personal or family data.
- If unsure that a link is public, do not add it. Ask Jose.
- One line per site: name, short plain description, link.
