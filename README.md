# Soyl

All-in-one Discord bot (`soyyl.py`, about 18,900 lines, one file). Written with discord.py 2.6+ and Components V2 (`LayoutView`). This README describes the bot as of the version analysed on 2026-11-23, so it can be used instead of re-uploading the source.

Website (GitHub Pages): `bishal4518.github.io/soyl.xyz` (files: `index.html`, `features.html`, `commands.html`, `privacy.html`, `Soyl_ToS.html`, `style.css`).
Hosting: NyctoHost (Pterodactyl panel).

---

## 1. Run it

**Python packages**

```
discord.py>=2.6
aiohttp
yt-dlp
PyNaCl
feedparser
Pillow
```

`feedparser` (news) and `Pillow` (profile card, quote image, branding) are required for those modules. The system also needs the `ffmpeg` binary for music.

**Environment variables (all optional)**

| Variable | Purpose |
|---|---|
| `DATABASE_PATH` | Main SQLite file. Default `./data/bot.sqlite3` |
| `NEWS_DATABASE_PATH` | News SQLite file. Default `./data/news.sqlite3` |
| `FFMPEG_PATH` | Full path to ffmpeg if it is not on PATH |
| `YTDL_COOKIES` | Path to a `cookies.txt`, fixes YouTube "confirm you're not a bot" |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | Enables Spotify album and playlist links (single tracks work without them) |

The bot token is currently a hard-coded `TOKEN` constant near the top of the file (see Known issues, item 1).

**Start:** `python soyyl.py`. On start the bot syncs the slash command tree (`setup_commands`).

**Intents:** Guilds, Members, Messages, Message Content, Reactions. Enable the Server Members and Message Content privileged intents in the Developer Portal.

**Invite link** requests `permissions=8` (Administrator) with scopes `bot applications.commands`.

---

## 2. Basics

- **Default prefix:** `?` (`DEFAULT_PREFIX`). Each server can change it with `?prefix <new>` (1 to 5 characters, Manage Server). Mentioning the bot always works as a prefix.
- **Hybrid commands:** moderation and music commands work as both slash and prefix commands.
- **Default embed color:** `0x26B073`.
- **Per-server config** lives in `guild_configs` as one JSON blob per server, read through `cfg(guild_id)`. Writes to it are persisted automatically (`PersistentDict` / `PersistentList`).
- **Bot owner:** whoever Discord reports as the application owner (`bot.is_owner`). A separate `ME` list of user IDs exists and is only used to let those users bypass the Administrator check in `reactevery`.
- **Help menu:** `/help` and `?help` show a Components V2 menu built from `HELP_CATEGORIES` (line ~920). That list is currently out of date (see Known issues, item 3).

---

## 3. Modules and where they are in the file

Line numbers are approximate.

| Module | Lines | Notes |
|---|---|---|
| Database, `cfg()`, default config | 55 to 470 | `Database` class, levels table, persistent wrappers |
| Helpers, intro/partnership views | 515 to 900 | `admin_only`, `expand_vars`, modals |
| Help menu | 920 to 1330 | `HELP_CATEGORIES`, `HelpLayoutView` |
| Channel rules | 1330 to 1435 | image, text, video, audio only channels |
| Counting game | 1438 to 1530 | classic and flow modes |
| PFP event | 1536 to 1710 | submissions, voting, top voters |
| Nickname channel | 1721 to 1770 | |
| Introductions | 1777 to 1985 | up to 8 questions |
| Autoresponders | 1991 to 2050 | |
| Partnership | 2054 to 2110 | |
| Welcome | 2146 to 2910 | one `/welcome config` panel |
| Feature flags (free or premium) | 2957 to 3085 | currently only `ticket` |
| Tickets | 3090 to 4950 | DB table `tickets`, setup panel, transcripts |
| Moderation | 4956 to 5575 | kick, ban, mute, purge, lock, hide, role, strip |
| Global error handler | 5578 | `on_command_error` |
| Create VC | 5700 to 6930 | temp rooms and control panel |
| Leveling | 6947 to 7930 | rank, leaderboard, level-up design |
| News (RSS) | 7803 to 9300 | own DB `news.sqlite3`, 30-minute poll loop |
| Quote image | 9300 to 9530 | `?quote` |
| Profile card | 9530 to 9910 | `/profile`, `?profile` |
| Custom branding (premium) | 9920 to 10700 | `/custom ...`, per-server bot avatar, banner, nick, bio |
| React Every (premium) | 10722 to 11120 | `@Soyl reactevery` |
| Utilities | 11127 to 11800 | invite, say, avatar, banners, info, react, ping |
| Permissions and premium | 11830 to 12460 | `?permission ...`, `ensure_premium`, `/premium` |
| Music v2 | 12470 to 15400 | yt-dlp player, playlists, DJ role |
| AFK | 15416 to 16000 | notes and reminders |
| Logging | 16215 to 17400 | 10 log channels, many `on_*` events |
| `on_message` | 17397 | counting, autoresponders, XP, restrictions, AFK, react every |
| Giveaways | 17800 to 18570 | DB tables `giveaways`, `giveaway_entries` |
| Prefix, `?afk`, `?help`, `on_ready`, `on_guild_join` | 18576 to 18800 | |
| `setup_commands()`, `main()` | 18815 to end | registers groups and syncs |

---

## 4. Commands (140 slash commands)

Permission is what the code checks. "Everyone" means no check.

| Group | Commands | Who |
|---|---|---|
| General | `/help`, `/ping`, `/afk [reason]`, `/prefix` (shows it), `/profile [member]`, `/premium` | Everyone |
| Leveling | `/rank`, `/leaderboard` | Everyone |
| | `/level toggle`, `config`, `role_add`, `role_remove`, `ignore_channel`, `unignore_channel`, `set`, `addxp`, `reset`, `resetall`, `customize`, `preview` | Manage Server |
| | `/level role_list` | Everyone |
| Moderation (hybrid) | `kick`, `ban`, `unban`, `mute`/`timeout`, `unmute`, `purge`/`clear`, `lock`, `unlock`, `hide`, `unhide`, `role add`, `role remove`, `strip` (as `/strip all`), `strip staff`, `unstrip` | Matching Discord permission |
| Tickets | `/ticket setup` | Administrator or server owner |
| | `/ticket close` (also `?close`) | Ticket owner or staff |
| | `/ticket close_request` (also `?closerequest`, `?cr`), `add`, `remove`, `claim` | Ticket staff |
| Welcome | `/welcome enable`, `disable`, `config` | Administrator |
| Introductions | `/introduction setup`, `question_add`, `question_remove`, `question_list`, `panel`, `answer`, `image`, `footer`, `disable`, `status` | Administrator |
| Autoresponders | `/autoresponder add`, `remove`, `list`, `clear` | Administrator |
| Giveaways | `/giveaway start`, `end`, `reroll`, `cancel`, `list`, `preview`, `customize` | Manage Server |
| News | `/news setup`, `/news config` | Administrator |
| | `/headlines [source]` (30 s cooldown) | Everyone |
| Create VC | `/create vc setup`, `add`, `control_panel` | Administrator |
| Logging | `/log setup`, `/log disable` | Manage Server |
| Channel rules | `/channel image`, `text`, `video`, `audio`, `remove`, `list` | Administrator |
| Counting | `/misc counting setup`, `reset`, `disable`, `status` | Administrator |
| PFP event | `/pfp setup`, `reset`, `participant`, `remove_react`, `vote_start`, `vote_stop`, `stat`, `win`, `status` | Administrator |
| Nickname channel | `/nickname setup`, `emojis`, `disable`, `status` | Administrator |
| Partnership | `/partnership setup`, `panel`, `disable`, `status` | Administrator |
| Custom branding (premium) | `/custom branding`, `avatar`, `banner` | Administrator + premium |
| Music (hybrid) | `play`/`p`, `playnext`/`pn`, `search`, `join`/`summon`, `queue`/`q`, `nowplaying`/`np` | Everyone in voice |
| | `skip`, `previous`, `pause`, `resume`, `stop`, `seek`, `forward`, `rewind`, `volume`, `loop`, `shuffle`, `skipto`, `remove`, `move`, `clearqueue`, `leave` | Same voice channel, plus DJ role if one is set |
| Playlists | `/playlist create`, `delete`, `rename`, `list`, `view`, `add`, `remove`, `play`, `save` | Everyone (personal) |
| Music settings | `/music dj_role`, `default_volume`, `max_queue`, `stay` | Manage Server |
| | `/music settings` | Everyone |

**Prefix-only commands:** `help` (`h`, `commands`), `afk` (`away`), `prefix [new]`, `profile` (`pf`, `pcard`), `quote` (reply), `react <emojis>` (reply, max 5), `avatar`, `userbanner`, `servericon`, `serverbanner`, `serverinfo`, `userinfo`, `membercount` (`mc`), `invite`, `ping`, `close`, `closerequest`.
**Premium prefix commands:** `say <text>`, and `@Soyl reactevery` (must mention the bot, needs Administrator too).

---

## 5. Premium and owner commands

Three separate things control access:

1. **Permission system** (`global_permissions`, `guild_permissions`, `guild_premium`). Categories: `AUTHORIZED`, `PREMIUM`, `MANAGEMENT`. `ensure_premium()` passes when the person has premium (global or in this server), the server has server premium, or the person is the bot owner. Used by `/custom ...`, `say`, `reactevery`, `/premium`.
2. **Feature flags** (`feature_flags` table, `FEATURES` dict). Currently only `ticket`, default `free`. In `premium` mode, ticket setup and new tickets need server premium or the server owner's premium. Open tickets keep working.
3. **News premium** (own `premium` table in `news.sqlite3`). Only controls news auto-posting. It is separate from the permission system.

Premium durations accept `30d`, `2w`, `3mo`, `1y`, `1y6mo`, `2 weeks 3 days`, or `permanent`.

**Owner-only prefix commands** (silent for everyone else):

```
?permission global|guild add <user> <category> [duration]
?permission global|guild remove <user> <category>
?permission global|guild list [category]
?permission server add [server_id] [duration]     no id = this server
?permission server remove [server_id]
?permission server list
?permission check <user>

?feature list
?feature <name> free|premium

?news stats | refresh | force <guild_id> | disable <guild_id> | purge <guild_id> [confirm]
?news premium grant <guild_id> [days] | revoke <guild_id> | list
?news source list | add <key> <url> <name> | edit <key> <url> [name] | remove <key> | test <key or url>

?brandingservers          list servers using custom branding
?brandingreset <server_id>
```

---

## 6. Data stored

Main DB (`bot.sqlite3`)

| Table | Holds |
|---|---|
| `guild_configs` | One JSON config per server: prefix, welcome, intro, autoresponders, ticket config, leveling settings and level roles, music settings, channel rules, counting, PFP event, nickname, partnership, Create VC rooms, giveaway and level-up design |
| `user_levels` | guild, user, xp, messages, voice_seconds, last_message_at |
| `tickets` | number, channel, owner, purpose, status, claimed_by, closed_by, close_reason, timestamps |
| `stripped_roles` | guild, user, removed role IDs |
| `afk_users`, `afk_notes`, `afk_reminders` | AFK status, notes and reminders |
| `music_playlists`, `music_playlist_tracks` | Per-user playlists (max 10 per user, 100 songs each) |
| `giveaways`, `giveaway_entries` | Giveaways and entrants |
| `react_every` | React Every rules |
| `branding_state`, `branding_log` | Custom branding (deleted when the bot leaves the server) |
| `global_permissions`, `guild_permissions`, `guild_premium`, `permission_logs`, `feature_flags` | Premium and permissions |

News DB (`news.sqlite3`): `guild_settings`, `presets` (seeded with BBC and CNN), `guild_sources`, `feed_cache`, `articles`, `posted`, `premium`, `meta`.

Kept in memory only (lost on restart): music queues and player state, Create VC cooldowns, and **the logging channel map (`LOG_CONFIG`)**.

---

## 7. Defaults and limits worth knowing

| Area | Value |
|---|---|
| Leveling | Off by default. 15 to 25 XP per message, 60 s cooldown, 10 XP per voice minute (needs other people in the channel). Formula: XP to next level = 5·L² + 50·L + 100 |
| Music | Queue default 200 (5 to 500 via `/music max_queue`), volume 0 to 150, idle leave after 180 s, alone-in-channel leave after 60 s, up to 100 tracks imported from a playlist link, tracks over 4 hours refused |
| Music sources | YouTube, SoundCloud, Bandcamp (allow-list), Spotify (matched to YouTube), lyrics from LRCLIB |
| News | 2 sources per server, polls every 30 minutes, max 3 auto-posts per feed per cycle, feed paused after 10 failures, 2 MB feed limit |
| Giveaways | 1 to 20 winners, duration like `30m`, `2h`, `1d12h` |
| Introductions | Up to 8 questions |
| Logging | Creates category `SERVER LOGS` with `mod-logs`, `member-logs`, `message-logs`, `server-logs`, `channel-logs`, `role-logs`, `voice-logs`, `media-logs`, `webhook-logs`, `bot-logs` |
| Quote | 400 characters, 5 s cooldown. React: 5 emojis, 3 s cooldown. Profile: 15 s cooldown |
| Branding | 30 s cooldown per server, images up to 6 MB |

---

## 8. Known issues and to-do

1. **Secrets in the source.** The file contains live-looking bot tokens (the active `TOKEN` and two commented-out ones). Reset them in the Developer Portal, read the token from an environment variable, and keep the file out of public repos.
2. **Logging is not persisted.** `LOG_CONFIG` is a plain dict, so logging silently stops after every restart until someone runs `/log setup` again (it reuses the existing channels). Save it in `guild_configs` or a table.
3. **`HELP_CATEGORIES` is stale.** It still lists old commands (`/welcome setup`, `/welcome text`, `/introduction question_add` is missing, `/invite` as a slash command, `/counting ...` instead of `/misc counting ...`, no entries for News, Custom branding, Profile, Premium, or most prefix utilities).
4. **Different Discord invites in the code:** `SUPPORT_SERVER_URL` and the help menu use one code, the "Get Premium" button another, the "Support Server" button in the premium message a third, and the website uses a fourth. Pick one per purpose.
5. **`on_guild_join` shows `len(bot.guilds) + 150`** as "Servers served", which overstates the real count.
6. **AFK ignores `DATABASE_PATH`.** It opens a hard-coded `./data/bot.sqlite3`.
7. **Two premium systems for news and the rest** (see section 5). Granting server premium does not unlock news auto-post.
8. **Invite asks for Administrator.** Many server owners hesitate at that. A smaller permission set would work for most features.
9. Several feature setup commands only accept Administrator even though other modules use Manage Server. Worth making consistent.

---

## 9. Updating the website after a change

The command list on the website comes straight from the decorators in `soyyl.py` (names, descriptions, options, permissions). When commands change, regenerate `commands.html`, update the counts on `index.html` and `features.html`, and revisit `privacy.html` if you added a new table or a new third-party service.
