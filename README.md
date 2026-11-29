[![Post reel](https://github.com/smokeynoom/ig-bot/actions/workflows/post.yml/badge.svg)](https://github.com/smokeynoom/ig-bot/actions/workflows/post.yml)

# ig-bot

Posts a reel to Instagram on a schedule using GitHub Actions.

- `bot.py` picks the next queue video or writes a new Gemini quote, posts it, and saves progress to `posted_state.json`.
- `.github/workflows/post.yml` posts about once an hour. Each run starts the next one itself after `POST_EVERY_MIN` minutes, and the hourly cron is only a backup that restarts the chain if it ever stops. It can also be run by hand (Actions tab, Run workflow); a dry run never waits and never starts a chain.
- Quote reels are rendered with ffmpeg, which the workflow installs on each run. If a render ever fails, the bot posts a ready-made video instead of skipping the hour.
- The quote text is on screen from the first frame (no fade-in).
- To stop the bot: cancel the running workflow, then disable the workflow in the Actions tab (otherwise the backup cron restarts it).

Secrets needed (Settings, Secrets and variables, Actions): `IG_USER_ID`, `IG_ACCESS_TOKEN`, `GEMINI_API_KEY`. Optional: `GEMINI_MODEL`, `GRAPH_VERSION`.
