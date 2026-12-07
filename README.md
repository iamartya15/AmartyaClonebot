<div align="center">
  <h1>AmartyaClonebot</h1>
  <p><strong>A Telegram bot that clones media and text from any chat to your own chat</strong></p>
  <p><em>Pick a source chat, a target chat and a message range; the bot copies everything in between — documents, videos, audio, photos, voice and text — with duplicate detection, caption control and a live progress report.</em></p>

  [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
  [![Python](https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white)](https://www.python.org/)
  [![Pyrogram](https://img.shields.io/badge/Pyrogram-2.x-2CA5E0?logo=telegram&logoColor=white)](https://docs.pyrogram.org/)
  [![Telegram Bot](https://img.shields.io/badge/Telegram-Bot-2CA5E0?logo=telegram&logoColor=white)](https://core.telegram.org/bots)
</div>

<br />

| | |
|---|---|
| **Live bot** | None public — you deploy your own instance with your own Telegram credentials (see [Setup](#setup)) |
| **Repository** | https://github.com/iamartya15/AmartyaClonebot |
| **Demo video** | [Watch the 21-second code and verification walkthrough (MP4)](https://drive.google.com/file/d/1F-z3eRmYrUq5jkrRkuf6TcfnSGSSarjk/view) |
| **All README media** | [Screenshots and video (Google Drive folder)](https://drive.google.com/drive/folders/153NRvEm7y_XgRIMK19eQ1FgcoigeedXR) |

AmartyaClonebot is a fork of [m4mallu/clonebot](https://github.com/m4mallu/clonebot). It pairs a **bot account** (the button-driven interface you talk to) with a **user session** (which does the actual reading and copying, so the bot can clone from chats the bot account itself is not in). Everything is controlled from one inline-keyboard home menu inside Telegram: set the source chat, the target chat, an optional message range, which file types to copy and how captions should be handled, then press **Clone Messages**. Before cloning, the bot indexes the target chat so files that are already there are skipped (or purged, if you choose), and during the run it edits a live progress message with a percentage bar. A final report is sent to your Saved Messages when the run ends.

This README documents everything in the code, **including what works and what does not**. The bot needs real Telegram credentials (`APP_ID`, `API_HASH`, a bot token and a user session string), and none were used for this documentation — so on 7 December 2026 the code was verified **offline**: every file compiles, every plugin imports and registers its handlers, the settings database was exercised end to end, and a startup attempt with dummy credentials was run to show exactly where a real deployment takes over. Live cloning against real Telegram chats is marked ⚠️ (code-complete, not run), never claimed as tested.

**Status legend:** ✅ Working (verified offline, 7 Dec 2026) · ⚠️ Partial / code-complete but not run against live Telegram · ❌ Not working / not available

---

## Table of contents

1. [Demo video](#demo-video)
2. [Feature list A–Z](#feature-list-az)
3. [Screenshots — terminal and code](#screenshots--terminal-and-code)
4. [What works (verified offline)](#what-works-verified-offline-7-dec-2026)
5. [What does NOT work / partial](#what-does-not-work--partial-honest-list)
6. [Commands and buttons](#commands-and-buttons)
7. [How a clone run works](#how-a-clone-run-works)
8. [Tech stack](#tech-stack)
9. [Setup](#setup)
10. [Environment variables](#environment-variables)
11. [Credits](#credits)

---

## Demo video

**Walkthrough (21 seconds, MP4):** the offline verification output → `bot.py` → the home-menu keyboards → the clone engine → the settings database → the startup attempt with dummy credentials stopping at the Telegram connection.

▶️ **[Watch / download the walkthrough](https://drive.google.com/file/d/1F-z3eRmYrUq5jkrRkuf6TcfnSGSSarjk/view)** · [Direct MP4 link](https://drive.google.com/uc?export=view&id=1F-z3eRmYrUq5jkrRkuf6TcfnSGSSarjk)

There are no GIF tours: the bot's interface lives inside Telegram, and no live instance was run for this documentation, so there is nothing honest to animate.

---

## Feature list A–Z

| Feature | What it does | Status |
|---|---|---|
| /start and /help | Opens the bot with a Start button that leads to the home menu | ✅ handler registered and verified offline (live reply ⚠️) |
| Caption modes | Keep the original caption, use the file name as caption (FNAC), set one custom caption for everything, or copy with no caption | ⚠️ toggles verified in the database layer; live copying not run |
| Clone engine | Walks the source chat's history and copies each message to the target chat with the user session, keeping the original reply markup | ⚠️ code-complete, not run live |
| Clone report | When a run finishes or is cancelled, a report (counts per type, source/target, time taken) is sent to your Saved Messages | ⚠️ |
| Custom caption | Send any text to the bot and confirm it as the caption applied to every cloned file | ⚠️ |
| Delayed clone | Slows the copy delay from 3 s to 10 s between messages (kinder to Telegram rate limits) | ⚠️ toggle verified in DB |
| Duplicate detection | Files are matched by Telegram `file_unique_id` against an index, so the same file is never cloned twice | ⚠️ |
| File-type filter | Choose any mix of document, video, audio, photo, voice and text | ✅ toggle logic verified offline |
| Forwarded-message ID lookup | Forward a message from a chat to the bot and it replies with that chat's ID and the message ID, then deletes the forward | ⚠️ |
| Home menu (inline keyboard) | One menu for Source, Target, Fr. Id, To Id, Types, Delayed, Caption, FNAC, View, CC, Close, Reset, Restart and Clone | ✅ keyboard builds (6 rows verified) |
| Indexing the target chat | Before cloning, the target chat is scanned so existing files are recognised; indexing can be skipped mid-run | ⚠️ |
| Live progress | The status message edits in place with message count, total copied, a 10-block progress bar, percentage and elapsed time; FloodWait is handled by sleeping | ✅ percentage/bar helpers verified offline |
| Message range | Optional start (Fr. Id) and end (To Id) message IDs; out-of-range IDs are rejected with an overflow message | ⚠️ |
| Purge duplicates | Optionally deletes the duplicate copies already sitting in the target chat before cloning | ⚠️ |
| Restart button | Restarts the bot process in place (owner only) | ⚠️ |
| Settings database | Per-user source/target/range/option settings stored in SQL (SQLAlchemy) | ✅ CRUD verified end to end (see the PostgreSQL note below) |
| Stop button | Cancels a running clone; partial progress is reported | ⚠️ |
| Terminate button | Stops the bot from the session-start message (owner only) | ⚠️ |
| View config | Shows the current source, target, range, delay and caption settings as an alert | ⚠️ |
| Database on SQLite / other non-PostgreSQL | — | ❌ the engine is created with a PostgreSQL-only option (see honest list) |
| One-click Heroku deploy button | — | ❌ removed upstream for security reasons; deploy from your own fork (see Setup) |

---

## Screenshots — terminal and code

*Rendered on 7 Dec 2026 from the real terminal output and the real source files of this repo. Click any image to open the full-resolution file.*

#### Offline verification run
Presets and keyboards load, the settings database round-trips real values, the progress helpers compute, all five plugins import, and the Bot client constructs. ✅

<a href="https://drive.google.com/file/d/1XGBE_dx7-iegz7d5R9bAe5_MZNKk4fdx/view"><img src="https://drive.google.com/thumbnail?id=1XGBE_dx7-iegz7d5R9bAe5_MZNKk4fdx&sz=w1280" alt="Offline verification output" width="880" /></a>

#### Startup with dummy credentials
`python3 main.py` gets as far as Pyrogram's Telegram connection and stops there (`OSError: Connection lost`) — a real bot token and user session are required from this point. ⚠️

<a href="https://drive.google.com/file/d/16cnfXFOhYoxHjpgEHkn43-UE603votlr/view"><img src="https://drive.google.com/thumbnail?id=16cnfXFOhYoxHjpgEHkn43-UE603votlr&sz=w1280" alt="Startup attempt with dummy credentials" width="880" /></a>

#### `bot.py` — the bot client
Builds the Pyrogram bot client, loads plugins from the `plugins` folder, starts the user session, and announces the session start. ✅

<a href="https://drive.google.com/file/d/1N927PWMClUb2ms_L8xAItwCOE6TkRv8o/view"><img src="https://drive.google.com/thumbnail?id=1N927PWMClUb2ms_L8xAItwCOE6TkRv8o&sz=w1280" alt="bot.py source" width="880" /></a>

#### `library/buttons.py` — the home menu
Every button of the Telegram interface is defined here: Source, Target, message range, Types, Delayed, Caption, FNAC, View, custom caption, Reset, Restart and the Clone button itself. ✅

<a href="https://drive.google.com/file/d/1c5KXGE3SwbgemlkZUGmElWwA4yenayF2/view"><img src="https://drive.google.com/thumbnail?id=1c5KXGE3SwbgemlkZUGmElWwA4yenayF2&sz=w1280" alt="buttons.py source" width="880" /></a>

#### `plugins/clone.py` — the clone engine
History walk, duplicate check, caption selection, progress edits, cancel handling and the final report. ⚠️ code-complete, not run live

<a href="https://drive.google.com/file/d/14uIB9LehVyBURVkqwxZbgnitjAXSy0Tk/view"><img src="https://drive.google.com/thumbnail?id=14uIB9LehVyBURVkqwxZbgnitjAXSy0Tk&sz=w1280" alt="clone.py source" width="880" /></a>

#### `library/sql.py` — settings storage
The per-user settings table and the in-memory keys for cancel/skip state, custom captions and the master file index. ✅ logic verified

<a href="https://drive.google.com/file/d/1gFFFwHta8yYgExJHK6xBDR619kDcFGh4/view"><img src="https://drive.google.com/thumbnail?id=1gFFFwHta8yYgExJHK6xBDR619kDcFGh4&sz=w1280" alt="sql.py source" width="880" /></a>

---

## What works (verified offline, 7 Dec 2026)

| # | Item | Evidence |
|---|------|----------|
| 1 | All code compiles | `python3 -m py_compile` passed on all 13 Python files (bot, main, user, presets, 3 library modules, 5 plugins, sample configs) |
| 2 | Dependencies install | Pyrogram 2.0.106, TgCrypto, pytz and feedparser installed and imported cleanly |
| 3 | Plugins load | All 5 plugin modules (`commands`, `clone`, `index_files`, `cb_button`, `cb_input`) import and register their handlers without errors |
| 4 | Keyboards build | The home inline keyboard builds with 6 rows; the start and types keyboards build too |
| 5 | Settings database CRUD | With a test database: `add_user` → set source chat → set target chat → set from-ID → toggle delayed clone → read back returned exactly the written values; `reset_all` restored the defaults |
| 6 | Progress helpers | `calc_percentage(0, 100, 25)` returned 25.74; `calc_progress(50)` returned the 10-block bar (5 filled, 5 empty) |
| 7 | Bot client constructs | `Bot()` builds the Pyrogram client with plugin loading configured; no connection is made until `run()` |
| 8 | Deploy files present | `Dockerfile`, `docker-compose.yml`, `Procfile`, `app.json`, `start.sh` and `run.bat` are all in the repo |

## What does NOT work / partial (honest list)

| # | Item | Status | Detail |
|---|------|--------|--------|
| 1 | Live cloning (and every live Telegram behaviour: indexing, purge, duplicate skip, reports, restart, terminate) | ⚠️ | Code-complete but **not run** for this README. The bot needs the owner's real `APP_ID`, `API_HASH`, bot token and a user session string; none were used. A startup attempt with dummy credentials reached Pyrogram's Telegram connection and stopped with `OSError: Connection lost`. |
| 2 | Database on anything except PostgreSQL | ❌ | `library/sql.py` creates the engine with `client_encoding="utf8"`, a PostgreSQL-only option. Point `DATABASE_URL` at SQLite and startup fails immediately with a `TypeError`. On Heroku this is invisible because the Postgres add-on supplies the URL. (The offline CRUD test above used SQLite with that one argument filtered out by the test harness — the repo code itself was not changed.) |
| 3 | Old Python pins | ⚠️ | `runtime.txt` targets Python 3.9.13 and `requirements.txt` pins `sqlalchemy~=1.3.23`. The offline test ran on Python 3.12 with SQLAlchemy 1.4.49; the pinned combination is the Heroku-era setup and was not re-tested. |
| 4 | Heroku deploy button | ❌ | The upstream project abolished deploying to Heroku directly from this repository for security reasons. Fork first, point `app.json` at your fork, then deploy (see Setup). |
| 5 | Destination permission check quirk | ⚠️ | In `plugins/commands.py` the group/supergroup test is written as `in ('SUPERGROUP' or 'GROUP')`, which in Python only ever matches `SUPERGROUP`. Channel targets take the other branch and check `can_post_messages`. Noted from code reading; behaviour on a plain group target was not live-tested. |
| 6 | Public demo bot | ❌ | There is no hosted instance of this fork. Anyone can deploy their own with their own credentials. |

---

## Commands and buttons

**Commands** (private chat with the bot):

| Command | What it does |
|---|---|
| `/start` | Greeting with a Settings button that opens the home menu |
| `/help` | Same as `/start` |

**Home menu buttons** (inline keyboard):

| Button | Action |
|---|---|
| 🌏 Source | Asks for the source chat (username, invite link, chat ID, or a forwarded message) |
| 🎯 Target | Asks for the destination chat; checks the user session can post there |
| ⬇️ Fr. Id / ⬆️ To Id | Optional first / last message ID of the range to clone |
| Types ➡ | Toggle document / video / audio / photo / voice / text |
| Delayed | Toggle the slower 10 s copy delay (default 3 s) |
| Caption | Toggle keeping the original caption |
| FNAC | Toggle using the file name as the caption |
| ✍️ CC | Set (or clear) one custom caption for all files |
| 🔎 View | Show the current configuration |
| 🚦 Clone Messages 🚦 | Index the target, optionally purge duplicates, then clone |
| 🗑 Reset | Clear all settings back to defaults |
| 🔄 Restart | Restart the bot process (owner only) |
| ❌ Close | Close the menu message |

During a run there are also **Stop** (cancel the clone), **Skip** (skip indexing / purging) and **Purge it / Nop** (delete target duplicates or not) buttons.

## How a clone run works

1. You set source and target from the home menu. The bot validates both chats through the user session and stores them in the settings table.
2. Pressing **Clone Messages** first **indexes the target chat**: every file already there is recorded by `file_unique_id` (a per-target CSV in `cfg/<your-id>/<chat-id>.csv` is reused on later runs).
3. If duplicates were found in the target, you are asked whether to **purge** them first.
4. The engine walks the source chat's history inside your chosen range. For each message it checks the file against the index, picks the caption per your caption mode, and copies the message with the user session — preserving the original inline buttons.
5. A status message edits live with the count, percentage bar and elapsed time. **Stop** cancels cleanly.
6. At the end (or on cancel) a report with per-type counts is sent to your Saved Messages and your settings are reset for the next run.

## Tech stack

- **Language:** Python 3.9 (per `runtime.txt`)
- **Telegram framework:** Pyrogram 2.x with TgCrypto — two clients: a bot client for the interface and a user-session client for reading/copying
- **Database:** SQLAlchemy (1.3-era pins) over PostgreSQL (Heroku Postgres add-on in `app.json`)
- **Deploy:** Docker (`Dockerfile`, `docker-compose.yml`), Heroku (`Procfile`, `app.json`), VPS (`start.sh`, `sample-vps-config.py`), Windows (`run.bat`)

## Setup

You need four credentials of your own:

- `APP_ID` and `API_HASH` — from https://my.telegram.org
- `TG_BOT_TOKEN` — from [@BotFather](https://t.me/BotFather)
- `TG_USER_SESSION` — a Pyrogram session string for the user account that will do the cloning (that account must be a member of the source chat, and able to post in the target)

**Option A — config file (VPS / local):** copy `sample_config.py` to `config.py`, fill in your values (including `DATABASE_URL` for a PostgreSQL database), then:

```bash
pip install -r requirements.txt
python3 main.py
```

**Option B — environment variables:** set `ENV` to any value and provide `APP_ID`, `API_HASH`, `TG_BOT_TOKEN`, `TG_USER_SESSION` and `DATABASE_URL` as environment variables; the bot then reads `sample_config.py`, which pulls everything from the environment.

**Option C — Docker:**

```bash
docker build . -t clone-bot
docker run clone-bot
# or: docker-compose up
```

**Option D — Heroku (from your own fork):** fork this repository, change the `repository` URL in `app.json` to your fork, add the Heroku Postgres add-on, set the five variables above as config vars, and deploy from your fork. Deploying straight from this repository was abolished upstream for security reasons.

Then open your bot in Telegram, send `/start`, and configure Source → Target → (optional range, types, captions) → **Clone Messages**.

## Environment variables

| Variable | What it is |
|---|---|
| `APP_ID` | Your Telegram app ID from my.telegram.org |
| `API_HASH` | Your Telegram API hash from my.telegram.org |
| `TG_BOT_TOKEN` | Bot token from BotFather |
| `TG_USER_SESSION` | Pyrogram session string of the cloning user account |
| `DATABASE_URL` | PostgreSQL connection URL for the settings database |
| `ENV` | Set to any value to switch config loading to environment variables |

## Credits

This is a fork of **[m4mallu/clonebot](https://github.com/m4mallu/clonebot)** (GPL-3.0); the original documentation lives at the [Clonebot technical documentation](https://space4renjith.blogspot.com/2022/05/clonebot-technical-documentation.html). This fork is kept by Amartya Kushwaha for study and personal use; the README was rewritten on 7 Dec 2026 with offline verification of the code in this repo.

---

## Author

**Amartya Kushwaha** — B.Tech CSE (AI & ML), R.R. Institute of Modern Technology, Lucknow.
GitHub: [@iamartya15](https://github.com/iamartya15)

## License

[GNU General Public License v3.0](LICENSE)

---

*The screenshots and video in this README are renders of the real terminal output and source code of this repository, captured on 7 December 2026, and are hosted in a [public Google Drive folder](https://drive.google.com/drive/folders/153NRvEm7y_XgRIMK19eQ1FgcoigeedXR) because this repository's upload path does not accept image binaries. No live Telegram account was used: every feature that needs real credentials is marked ⚠️ instead of being claimed as working.*
