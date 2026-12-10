# Publishing Less Is More

One clean GitHub repository distributes **Less Is More** across every major AI agent marketplace and CLI.

---

## 1. Push to GitHub

1. Create a new public repository on GitHub named **`less-is-more`** under your account (`https://github.com/BrandoCovi/less-is-more`).
2. From `C:\Users\brand\Projects\less-is-more`, link the remote and push `main` plus the `v1.0.0` release tag:

```powershell
git remote add origin https://github.com/BrandoCovi/less-is-more.git
git branch -M main
git push -u origin main
git tag -a v1.0.0 -m "v1.0.0 — Calm Surface, Power On Demand"
git push origin v1.0.0
```

3. *(Optional)* Enable **GitHub Pages** (`Settings > Pages > Deploy from a branch > main / (root)`) so the live interactive demo is reachable at:
   `https://brandocovi.github.io/less-is-more/demo/`

4. Add GitHub repository topics for discoverability:
   `antigravity-plugin`, `claude-code-plugin`, `agent-skills`, `gemini-cli-extension`, `minimalism`, `ui-design`, `ux`

---

## 2. Google Antigravity Marketplace

1. Verify zero errors and zero warnings locally:
   ```powershell
   & "$env:USERPROFILE\.gemini\bin\agy.exe" plugin validate --strict "C:\Users\brand\Projects\less-is-more"
   ```
2. Anyone can already install directly from your public GitHub URL:
   ```bash
   agy plugin install https://github.com/BrandoCovi/less-is-more
   ```
3. To list officially in the **Antigravity Agent Marketplace**, submit your public GitHub repository URL (`https://github.com/BrandoCovi/less-is-more`) through the Antigravity Marketplace partner/publisher intake form at `https://antigravity.google`.

---

## 3. Claude Code Plugin Marketplace (Live Automatically on Push)

Because `.claude-plugin/marketplace.json` and `.claude-plugin/plugin.json` are included, your GitHub repo works immediately as a self-hosted Claude Code marketplace:

```text
/plugin marketplace add BrandoCovi/less-is-more
/plugin install less-is-more@less-is-more-marketplace
```

---

## 4. `skills.sh` / Codex / Cursor / Multi-Agent (`npx skills`)

Because all skills live under `skills/<name>/SKILL.md` with valid YAML frontmatter, your repo works immediately with the open Agent Skills CLI:

```bash
npx skills add BrandoCovi/less-is-more
```

Running that once also registers your repo on `skills.sh` leaderboards automatically.

---

## 5. Gemini CLI Extensions (Live Automatically on Push)

Because `gemini-extension.json` points directly to `rules/AGENTS.md`, Gemini CLI users can install straight from GitHub:

```bash
gemini extensions install https://github.com/BrandoCovi/less-is-more
```
