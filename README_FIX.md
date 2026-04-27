# 🔧 Railway Deploy Fix Pack

These 7 files are byte-perfect, JSON-valid replacements for the corrupted
config files in your GitHub repo. Drag-drop them onto GitHub's web UI to
overwrite whatever broke.

## How to apply (90 seconds, no terminal)

1. Open your repo on github.com
2. Click **Add file → Upload files** (top right)
3. Drag every file from THIS folder into the upload box
4. Commit message: `fix: restore valid railway.json + boot.sh`
5. Click **Commit changes**
6. Railway will auto-redeploy in ~30 s — bot will be live in ~60 s

## Files included

| File | Purpose |
|---|---|
| `railway.json` | Railway build/deploy config (valid JSON, no shell content) |
| `nixpacks.toml` | Nixpacks builder phases |
| `Procfile` | Heroku-style process definitions (web + worker) |
| `Dockerfile` | For Docker hosts that don't use Nixpacks |
| `boot.sh` | The shell entrypoint — defaults to MODE=bot |
| `.gitignore` | Keeps secrets out of git (excludes `.env`) |
| `.env.example` | Template for env vars (safe to commit) |

## Verify after Railway redeploys

In your Railway service → **Deployments** tab → click the latest →
**Deploy logs** tab. You should see:

```
[boot] MODE=bot PORT=... BOT_STANDALONE=1
bot.standalone - INFO - Standalone runtime ready
bot - INFO - Starting DataLine bot — instance=railway bot_id=...
telegram.ext.Application - INFO - Application started
```

DM your bot `/start` on Telegram → welcome screen → you're live.

## What was broken before

The contents of `boot.sh` (a shell script) had ended up inside `railway.json`
(which must be valid JSON). Railway's parser hit the `#` comment characters
in the shell script and bailed with: `invalid character '#' looking for
beginning of value`.

## Future-proofing

JSON does **not** allow comments. If you need to leave a note about a
config setting, put it in `README.md` or use the `railway.toml` format
(TOML allows `#` comments).
