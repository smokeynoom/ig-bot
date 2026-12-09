[![Post reel](https://github.com/smokeynoom/ig-bot/actions/workflows/post.yml/badge.svg)](https://github.com/smokeynoom/ig-bot/actions/workflows/post.yml)

# ig-bot

Posts a reel to Instagram on a schedule using GitHub Actions.

- `bot.py` picks the next queue video or writes a new Gemini quote, posts it, and saves progress to `posted_state.json`.
- `.github/workflows/post.yml` posts 3 times a day: one post per 8 hour slot, with slots starting at 00:00, 08:00 and 16:00 UTC (08:00, 16:00 and 00:00 in Malaysia). The workflow wakes up about every hour (each run starts the next one itself after `CHECK_EVERY_MIN` minutes, and the hourly cron is only a backup that restarts the chain if it ever stops). A wake-up posts only if the current slot has no post yet, otherwise it exits straight away. Change `SLOT_HOURS` or `SLOT_OFFSET_HOURS` (environment variables of the Post step) to change the rhythm or the times.
- It can also be run by hand (Actions tab, Run workflow). A manual run still follows the slot rule; set `force` to 1 to post right now. A dry run never waits and never starts a chain.
- Quote reels are rendered with ffmpeg, which the workflow installs on each run. If a render ever fails, the bot posts a ready-made video instead of skipping the hour.
- The quote text is on screen from the first frame (no fade-in).
- To stop the bot: cancel the running workflow, then disable the workflow in the Actions tab (otherwise the backup cron restarts it).

Secrets needed (Settings, Secrets and variables, Actions): `IG_USER_ID`, `IG_ACCESS_TOKEN`, `GEMINI_API_KEY`. Optional: `GEMINI_MODEL`, `GRAPH_VERSION`.
