# TikTok AI

Find the TikToks that are working in your niche, understand why, and get new concepts written for your brand.

It scrapes a list of competitors' recent videos, flags the outliers, has an AI watch them and break them down, then writes fresh concepts adapted to you.

Full walkthrough: **[oleg.ae/claude-tiktok](https://oleg.ae/claude-tiktok)**

---

## Setup

You need [Node.js](https://nodejs.org) (LTS) and three API keys.

```bash
# 1. get the code
git clone https://github.com/melnikoff-oleg/tiktok-ai.git
cd tiktok-ai

# 2. make your .env from the template
cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env

# 3. open .env and paste your keys in

# 4. install and run
cd app
npm install
npm run dev
```

Then open http://localhost:3000

Keep `.env` at the **project root**, the folder with this README in it, not inside `app/`. The app is wired to read it from there.

### The keys

| Key | What it does | Where to get it | Cost |
|---|---|---|---|
| `APIFY_API_TOKEN` | scrapes competitors' TikTok videos | [apify.com](https://apify.com) → Settings → Integrations → Personal API token | free plan includes $5 of usage a month |
| `GEMINI_API_KEY` | watches the videos and writes the breakdown | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) | has a free tier |
| `ANTHROPIC_API_KEY` | generates the new concepts | [platform.claude.com](https://platform.claude.com) → API keys | pay per token, needs prepaid credit |

**The Apify one is `APIFY_API_TOKEN`, not `APIFY_API_KEY`.** That is the single most common setup mistake, and it fails quietly.

---

## Troubleshooting

These are the questions people actually asked under the video.

### "There is no .env file in the folder"

Right, and that is deliberate. `.env` holds your private keys, so it is gitignored: a public repo with someone's API keys in it would be a gift to whoever found it. Copy the template instead:

```bash
cp .env.example .env          # macOS / Linux
Copy-Item .env.example .env   # Windows PowerShell
```

Or make it by hand in VS Code: click the new file icon and name it exactly `.env`, dot and all. No quotes, no spaces around the `=`.

### "zsh: command not found: claude"

Installing the **Claude Code extension in VS Code does not give you the `claude` terminal command.** The extension keeps its own private copy for its chat panel. Install Claude Code itself:

```bash
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

Then **close the terminal completely and open a new one**, and check with `claude --version`. If a Mac still cannot find it:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

`claude doctor` prints a full health report. Note Claude Code needs a paid Claude plan (Pro or higher); the free plan does not include it.

### "cr: command not found"

`cr` is a shell shortcut, not a Claude command. It is lowercase (`CR` is a different word to a terminal), and a shortcut typed into a terminal window dies when you close it, so it has to live in `~/.zshrc`.

On Windows, `alias` does not define anything: in PowerShell `alias` means `Get-Alias`, hence the `ItemNotFoundException`. Use functions:

```powershell
function cs { claude "/prime" }
function cr { claude --dangerously-skip-permissions "/prime" }
```

Or skip the shortcut and run the real thing:

```bash
claude --dangerously-skip-permissions "/prime"
```

That flag turns off the ask-before-acting prompt, so Claude can edit files and run commands without checking each time. Fine in a project folder like this one; drop the flag (`claude "/prime"`) any time you would rather approve each step.

### "Gemini error 429"

You hit a quota on your Google AI key, not a bug here. Analyse fewer videos per run, or wait: the daily quota resets at midnight Pacific. Your real limits are at [aistudio.google.com/rate-limit](https://aistudio.google.com/rate-limit), which is now the only accurate source since Google stopped publishing the free numbers.

If you get a **404 saying the model does not exist**, Google retired it. List what your key can reach and use one of those:

```bash
curl "https://generativelanguage.googleapis.com/v1/models?key=YOUR_KEY"
```

### "Credit balance too low. Add funds"

That is the **Anthropic API** bill, which is prepaid pay per token and completely separate from a Claude Pro or Max subscription. A subscription never funds an API key. Add credit at [platform.claude.com](https://platform.claude.com) → Billing.

### "Will this get my TikTok banned?"

This never touches your account. It reads **public** competitor videos through Apify: no login as you, no posting, no following, no messaging. Automating your own logged-in account is a different thing with a different risk profile, and this is not that.

### "Apify says I exceeded the limit"

The free plan gives $5 of usage a month and it does not roll over. Most scrapers bill per result, so check the pricing line on the actor's own store page before a big run.

---

## How it works

1. **Scrape** — pulls each competitor's recent videos via Apify
2. **Rank** — flags the outliers, the ones that beat that account's own average
3. **Watch** — Gemini describes what actually happens in the top videos
4. **Generate** — Claude turns the patterns into new concepts for your brand

Everything runs locally. `.env` never leaves your machine.

---

Built by [Oleg Melnikov](https://oleg.ae). More free guides and tools: [oleg.ae](https://oleg.ae)
