# Claude Code macOS Setup — Tools & Installation Guide

> A practical guide to setting up Claude Code on macOS with three token-optimization and design-extraction tools: **Caveman**, **Code Burn**, and **Design Extract (designlang)**.

---

## Overview

This guide documents the full setup process for Claude Code on macOS, including troubleshooting real installation errors and finding the correct repositories for three community tools featured in a viral social post by Charles J Dove.

---

## 1. Claude Code — Installation on macOS

### System Requirements
- macOS 10.15 (Catalina) or later
- A Claude **Pro, Max, Team, Enterprise, or Console** account (free plan does not include Claude Code)
- Internet connection + Bash or Zsh shell

### Install Methods

**Native installer (recommended — auto-updates):**
```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Homebrew (does not auto-update):**
```bash
brew install claude-code
# To update manually:
brew upgrade claude-code
```

**npm (requires Node.js 18+):**
```bash
npm install -g @anthropic-ai/claude-code
# Do NOT use sudo — causes permission issues
```

### Post-Install Steps

```bash
# 1. Verify installation
claude doctor

# 2. Check version
claude --version

# 3. Authenticate (opens browser OAuth flow)
claude

# 4. Navigate to your project and start
cd ~/your-project && claude
```

Authentication supports Anthropic Console (default), Claude.ai Pro/Max/Team accounts, and third-party providers like Amazon Bedrock and Google Vertex AI.

---

## 2. Tool 1 — Caveman

**Repo:** [github.com/JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman)

Caveman is a Claude Code skill that forces the agent to respond in compressed, caveman-style prose — cutting ~65–75% of output tokens while keeping full technical accuracy. Code blocks, URLs, file paths, and commands pass through untouched; only English prose is compressed.

**Token savings:** 22–87% across prompts (measured against real Claude API token counts).

### Installation

> ⚠️ `npx skills add caveman` fails — the short name does not resolve. Use the full GitHub path.

**Method 1 — Claude Code plugin (recommended):**
```bash
claude plugin marketplace add JuliusBrussee/caveman
claude plugin install caveman@caveman
```
This wires hooks automatically, giving you auto-activation at session start, the `/caveman` slash command, mode switching, and a statusline badge.

**Method 2 — npx skills (full path required):**
```bash
npx skills add JuliusBrussee/caveman
```

**Method 3 — Standalone hook installer:**
```bash
bash <(curl -s https://raw.githubusercontent.com/JuliusBrussee/caveman/main/hooks/install.sh)
```

### Usage

| Command | Effect |
|---|---|
| `/caveman` or `/caveman full` | Default mode (~65–75% token reduction) |
| `/caveman lite` | Light compression, still readable |
| `/caveman ultra` | Maximum compression, terse fragments |
| `stop caveman` / `normal mode` | Deactivate |

**Bonus skills installed alongside:**
- `caveman-commit` — compressed git commit messages
- `caveman-review` — terse code reviews
- `caveman-compress` — compresses your `CLAUDE.md` (~45% input token reduction)
- `caveman-help` — quick reference card

---

## 3. Tool 2 — Code Burn

**Repo:** [codeburn](https://www.npmjs.com/package/codeburn) (npm)

Code Burn is a token analytics tool that shows exactly where tokens are being wasted in Claude Code sessions — tracking one-shot success rates, identifying wasteful edit/test/fix loops, and surfacing ready-to-paste fixes sorted by urgency.

### Installation

```bash
npm install -g codeburn
```

### Usage

```bash
# Run inside any project directory after a Claude Code session
codeburn
```

- Reads session files directly from disk — no proxy, no API key, no cloud
- Shows token waste broken down by activity type
- Compares per-tool one-shot success rates
- Works alongside other AI tools (Cursor, Windsurf, etc.), not just Claude Code

---

## 4. Tool 3 — Design Extract (designlang)

**Repo:** [github.com/Manavarya09/design-extract](https://github.com/Manavarya09/design-extract)

> ⚠️ The repo is NOT at `github.com/charlesjdove/design-extract` — that URL returns 404. The correct repo is maintained by `Manavarya09` and the CLI tool is called `designlang`.

Design Extract reverse-engineers any website's complete design system — colors, typography, spacing, shadows, motion tokens, component anatomy, brand voice, and more — and packages it into AI-ready output files for use directly in Claude Code.

### Installation

**Option 1 — No install needed (fastest):**
```bash
npx designlang https://example.com
```

**Option 2 — Global install:**
```bash
npm install -g designlang
```

**Option 3 — As a Claude Code / agent skill:**
```bash
npx skills add Manavarya09/design-extract
```

**Option 4 — Clone directly:**
```bash
git clone https://github.com/Manavarya09/design-extract.git
cd design-extract && npm install
```

### Usage

Inside Claude Code:
```
/extract-design https://stripe.com
```

Or from the terminal:
```bash
npx designlang https://stripe.com
npx designlang https://stripe.com --full   # includes screenshots, interactions, responsive
```

### Output Files Generated (17+)

| File | Contents |
|---|---|
| `*-design.md` | AI-optimized markdown (colors, typography, spacing, motion, components) |
| `*-preview.html` | Visual HTML preview |
| `tailwind.config.js` | Tailwind configuration |
| `react-theme.js` | React theme |
| `shadcn-theme.json` | shadcn/ui theme |
| `figma-variables.json` | Figma variables |
| `tokens.json` | W3C design tokens (DTCG format) |
| `variables.css` | CSS custom properties |
| `*-prompts/` | Ready-to-paste prompts for v0, Lovable, Cursor, Claude Artifacts |
| `*-anatomy.tsx` | Typed React component stubs |

---

## 5. Installed Plugin Summary

After completing this setup, the following plugins are active in Claude Code:

| Plugin | Source | Purpose |
|---|---|---|
| `caveman@caveman` | JuliusBrussee/caveman | Token compression (~65–75% output reduction) |
| `extract-design` | Manavarya09/design-extract | Website design system extraction |
| `find-skills` | vercel-labs/skills | Helps Claude discover and suggest relevant skills |
| `claude-mem@thedotmack` | thedotmack | Persistent memory across sessions |
| `warp@claude-code-warp` | claude-code-warp | Warp terminal integration |

---

## 6. Troubleshooting

| Error | Cause | Fix |
|---|---|---|
| `repository 'caveman' does not exist` | Short name not supported by skills CLI | Use full path: `npx skills add JuliusBrussee/caveman` |
| `repository 'charlesjdove/design-extract' not found` | Wrong GitHub username in the original post | Correct repo: `github.com/Manavarya09/design-extract` |
| `sudo npm install -g` permission errors | Running npm with sudo | Never use sudo; fix npm permissions instead |
| Homebrew not auto-updating Claude Code | Homebrew casks don't auto-update | Run `brew upgrade claude-code` manually |

---

## Resources

- [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code/overview)
- [Claude Code Setup Guide](https://docs.anthropic.com/en/docs/claude-code/setup)
- [Caveman GitHub](https://github.com/JuliusBrussee/caveman)
- [Design Extract GitHub](https://github.com/Manavarya09/design-extract)
- [skills CLI](https://skills.sh)
- [Claude Code Marketplace](https://claudemarketplaces.com)

---

*Conversation date: April 2026*
