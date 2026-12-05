# The War Room: repo
Hugo + PaperMod blog. Brand rules and the writing workflow: ../CLAUDE.md.

## Facts
- Live: https://jamalmoutaib.github.io/
- Repo: github.com/jamalmoutaib/jamalmoutaib.github.io
- Local: ~/Documents/JAMAL-OS/VOICE-OS/war-room/site
- Deploy: GitHub Actions on push to `main`
- Commands and publishing gates: JAMO-VOICE-BLOG-PLAYBOOK.md

## Repo rules
1. Never edit `/public/` directly.
2. Never touch anything inside `.git/`.
3. Never push. Jamal publishes.
4. A publish only counts after the live HTTP check passes, not on `git push` alone.
5. Never add a category link to hugo.toml unless a post in that category exists.
6. No raw HTML `<div>` blocks in content; `grep -r "raw HTML omitted" public/` must be clean.
