# Changelog

## Prompt update — 2026-12-04 (relay unchanged, still 1.16.1)

- Scheduled task prompt: no more "research incomplete" runs. From 24 Nov the task ended every run
  without staging anything because some outlets (Spiegel, Falter) were blocked; the checkpoint stayed
  put, the window grew to 7 days and the next run gave up again. The prompt now says partial
  coverage is normal (skip outlets you cannot open), the relay does the duplicate check, and every
  run ends with a stage or no-op call. It no longer says that stopping loses nothing.

## 1.16.1 — 2026-11-04

- Reader: the voice keeps up with the words up to 2000 per minute. Its speed was capped at 4x
  (about 650 words per minute), so faster settings slowed the words down to the voice; the cap is
  now the fastest rate the browser plays (16x in Chrome and Firefox). The smoothed audio clock
  scales with the speed, so the words do not stall between position updates at high rates.

## 1.16.0 — 2026-10-22

- Website: only **English and German**. The Google Website Translator is gone (and with it every
  Google host from the CSP); the EN/DE switch now also changes the page's labels, status line and
  notes. Browsers are asked not to offer their own translation.
- Audio in both languages: index and day page show **MP3 EN** and **MP3 DE**; older days get
  their German edition, one day per audio run (`tts_german_backfill_days`, default 90).
- `newsrelay audio --lang de` renders only one edition.
- Discord archive: `discord_daily_keep` now counts calendar days, as documented. It counted
  channels, so days without a post kept old day channels (11 and 13 Oct) out of the archive.

## 1.15.1 — 2026-10-20

- Daily runs that stopped early: since 8 Oct ChatGPT never sent the final publish call, and on
  some days it stopped before staging anything. Staged runs are now auto-published after **10**
  minutes instead of 20 (`stage_autopublish_minutes`).
- `newsrelay_match_candidates` no longer rejects the whole call over one unusable source URL
  (on 19 Oct that was the last thing ChatGPT did). Unusable URLs are ignored and returned as
  `ignored_source_urls`; a candidate without any usable URL gets `SOURCE_NOT_ALLOWED`. Published
  stories stay strict.
- Task prompt: stage the most important story first and each story right after writing it, stay
  under 10 minutes between stage calls, retry a rejected call with only the bad value fixed, and
  at most 25 candidates.

## 1.15.0 — 2026-10-18

- **German edition on the website**: an **EN/DE** switch (key L) next to the voice button. German
  text, speed reading, voice and MP3 ("MP3 DE"), all made on the Pi without any external service:
  each English sentence is translated offline with the Argos Translate en->de model (run directly
  with CTranslate2 + SentencePiece, no torch), the voice is Piper `de_DE-thorsten-medium`, patched
  so it reports phoneme durations: German words are synced to the voice word by word, too.
  Discord and the PDF stay English.
- `setup-tts.sh` installs the models (SHA-256 pinned); new config `tts_german` (default true) and
  `tts_german_voice`. The audio job renders English first, then German (`audio-de/`).
  `newsrelay-audio.service` may use 2 GB.

## 1.14.2 — 2026-10-18

- Reader: the smoothed audio clock no longer steps back when the browser's real position arrives
  slightly behind the estimate (a word flickered back several times per 15 s); it waits for the
  audio to catch up instead, and only real seeks move it backwards.

## 1.14.1 — 2026-10-18

- **Voice and words in sync**: every word now gets its real start time from the voice (Kokoro's
  phoneme durations, grouped into words; timing.json version 2). Before, a word's time was guessed
  from its position in the sentence, which drifted on numbers ("€4.2", "1,600") and long words.
  Days rendered before keep the old estimate; the last days are rendered again automatically.
- Reader: the audio clock runs on smoothly between the browser's coarse `currentTime` updates
  (words jumped and lagged at 2–4x speed); the reading position is saved on pause instead of on
  every word.

## 1.14.0 — 2026-10-18

- **Index in the first Discord message**: the message with the PDF now lists the day's stories
  (most important first) with importance and one line each — the new optional `teaser` field, else
  the first sentence of the impact on the reader. It always fits one message (teasers shortened,
  then dropped, then the list cut with "…and N more below").
- Reader: the voice is a **Voice on/off** button next to Back/Play/Next (key V) instead of a
  checkbox, and works while playing. Sound now starts inside the tap (phones block sound that starts
  later); if the browser still refuses it, the words keep running silently with a note.

## 1.13.1 — 2026-10-10

- Quiet logs: fontTools (PDF font subsetting, ~135 lines per PDF), fpdf and phonemizer only log warnings.

## 1.13.0 — 2026-10-10

- **Publishing in small steps**: since 2026-10-08 ChatGPT's safety layer blocked the single large
  `newsrelay_publish_digest` call (whole day lost; a known, intermittent OpenAI-side issue with MCP
  write calls). New tool `newsrelay_stage_stories` takes 1–5 validated stories; the final
  `newsrelay_publish_digest` needs no stories and publishes everything staged. The prompt hands
  stories over in batches of 1–3 and splits a failing batch, so one blocked story no longer stops
  the others.
- If the final call never arrives, the worker publishes the staged run itself after
  `stage_autopublish_minutes` (20), PDF first, into the day channels.
- Schema 4: table `staged_stories`.

## 1.12.0 — 2026-10-09

- Replaces the 1.11.0 audio, which synthesised on request inside the reader (over an hour of CPU per day with the int8 model, so requests timed out and anyone could load the Pi) and had no word timings.
- **Spoken briefings** with Kokoro (82M, Apache-2.0) on the Pi: `newsrelay audio` /
  `newsrelay-audio.timer` render one MP3 per story and per day plus word timings, in the background
  after each run (re-rendered only when the content changes). `scripts/setup-tts.sh` builds a
  separate venv from the hash-pinned `requirements-tts.lock` and downloads the model (SHA-256
  checked). Settings `tts_voice` (default `af_heart`), `tts_lang`, `tts_speed`, `tts_threads`.
- Reader: **Read / PDF / MP3** per day; **Read aloud** in the speed reader — the voice drives the
  words, at the chosen words-per-minute (voice speed capped at 4×); MP3s support seeking.
- Reader: the day's **PDF is shown below** the controls (pdf.js from cdnjs, SRI-pinned), so it
  works on phones too.
- Reader: **Google Website Translator** for every language; the flashing word stays untranslated.

## 1.11.0 — 2026-10-07

- Reader index: Read, Read PDF, and full-day MP3 actions for each briefing day.
- Reader: embeds the day's PDF below the speed-reading controls; article checkbox speaks the selected
  story with Kokoro at the current reading speed.
- Daily MP3s are generated and cached locally on the Raspberry Pi with the CPU-only Kokoro-82M
  int8 model and the warm `af_heart` English voice; no story text is sent to a TTS provider.
- Reader pages offer Google Translate language selection. This opens the public page in Google
  Translate; the old embedded Website Translator widget was retired by Google.
- Kokoro model files are installed on 64-bit Raspberry Pi OS; reader memory limit raised for inference.

## 1.10.1 — 2026-10-07

- Speed reader: smaller main word (max 2.4rem instead of 3.6rem); neighbouring words relatively larger.

## 1.10.0 — 2026-10-07

- Reader index as a folder tree: year > month > ISO week > day, collapsible, newest branch open.
- Speed reader: neighbouring words fade in on the same line, left and right of the pivot-aligned word
  (smaller, muted, fading towards the edges) instead of a separate line below.

## 1.9.1 — 2026-10-07

- `newsrelay-tunnel.service` resolves through public DNS (1.1.1.1, 9.9.9.9) from a bind-mounted
  resolv.conf: on a Tailscale host cloudflared's own resolver could not look up the Cloudflare edge
  via MagicDNS and the quick tunnel restarted in a loop. The rest of the system keeps MagicDNS.

## 1.9.0 — 2026-10-07

- **Public reader via Cloudflare Tunnel** (frontend only; the MCP backend stays on Tailscale Funnel):
  `newsrelay-tunnel.service` + `scripts/expose-reader-public.sh` (installs cloudflared from
  Cloudflare's apt repository). Quick tunnel without an account, or a named tunnel with a fixed
  hostname via `/etc/newsrelay/tunnel.env`.
- The link under the PDF uses `reader_url`, else the current quick-tunnel address from cloudflared's
  loopback metrics port (`reader_tunnel_metrics`); only `*.trycloudflare.com` answers are accepted.

## 1.8.1 — 2026-10-06

- Briefing PDF: smaller type (body 8.8 pt, headlines 12.5 pt) — more text per phone screen.
- Speed reader: stories published before 1.8.0 (no stored JSON) are listed and readable again, from
  headline, body and sources; the day list was empty for them.

## 1.8.0 — 2026-10-06

- **Briefing PDF** before each run's stories: phone-sized pages (108 x 192 mm), IBM Plex Serif, no
  emoji, linked contents, importance scale, Impact/Outlook sections, clickable sources and **Bionic
  Reading** body text. Uploaded as an attachment (bot and webhook); a failed render never blocks the
  stories. Settings `briefing_pdf`, `briefing_dir`.
- **RSVP speed reader** (`newsrelay reader`, `newsrelay-reader.service`): one page per day,
  100–2000 words per minute, pivot-letter alignment, punctuation pauses, context line, keyboard and
  touch controls, remembers speed and position, links the day's PDFs. Read-only, localhost only;
  `scripts/expose-reader.sh` publishes it inside the tailnet (`tailscale serve`, not Funnel).
- Long stories are split without the `(2/2) continued` line; `max_message_chars` default 1990.
- Schema 3: `stories.story_json` keeps the full validated story for PDF and reader.
- New dependency: fpdf2 2.8.9 (with Pillow, fonttools, defusedxml).

## 1.7.0 — 2026-10-06

- Story footer, in order: **⭐ Importance X/10** with a one-sentence reason (`importance` is now
  1–10, `importance_reason` required), **Impact <country>** (`impact`) and **🌍 Impact global**
  (`impact_global`, required), then Outlook and sources.
- `reader_country` (config, default `Austria`) labels the country impact line; keep it equal to
  `build_prompt.py --country`.
- Prompt: "What happened" is 3–6 sentences with the needed background, strictly informative — no
  clickbait, teasers, rhetorical questions or dramatising wording; body guideline ~2,000 characters.

## 1.6.0 — 2026-10-05

- **Daily channels** (bot mode, `discord_daily_channels = true`): every day's briefing gets its own
  text channel `📅-mo-05-10` in a category the server owner creates (`discord_daily_category_id`;
  the bot never creates or moves categories), newest on top. Days older than
  `discord_daily_keep` (7) are copied chronologically into `🗄-archiv` (day header + the exact posted
  messages from the outbox), and only then is their channel deleted; the copy is resumable.
  Without the "Manage Channels" permission or a valid category id posts fall back to
  `discord_channel_id`.
- **Country filter:** `build_prompt.py --country` (default `Austria`; `--region` still works) is the
  country the readers live in: only global developments, events abroad with real consequences there,
  and its own consequential decisions qualify.
- `impact_region` is required and shown as its own line, `🌍 Region: Global` / `📍 Region: USA`.
- Schema 2: table `discord_day_channels`, column `outbox.channel_id`.

## 1.5.0 — 2026-10-04

- **Reader-impact test** in the task prompt: only stories that can change something for the reader
  (money, laws, safety, health, services, security, spillover from wars …); local tragedies without
  wider consequences are dropped.
- Stories carry a required `impact` (+ optional `impact_region`), rendered as "🎯 Impact" — replaces
  "Why it matters" in the body.
- Optional `outlook` (1–3 items) for forecasts/estimates: event, likelihood
  (very_likely … very_unlikely), optional percentage (must fit the level) and basis; rendered as
  "🔮 Outlook".
- **Several sources:** when several allowed outlets cover an event, the story cites each of them
  (one real article per outlet, up to 6) — never an outlet that was not read. The relay rejects
  duplicate source URLs and homepage links.
- Prompt rule 9: the task must never pause or edit itself after relay errors (it used to pause
  itself when the relay was unreachable); it reports `relay error: …` and the next run catches up.
  Re-paste the regenerated prompt into the Scheduled Task.

## 1.4.1 — 2026-10-04

- First run: 24 h window, `begin_run` explains that memory is empty, and at most `first_run_max_stories` (8) stories are accepted, most important first. Later runs post only the delta.

## 1.4.0 — 2026-10-04

- `newsrelay-presence.service`: keeps the bot **online** in Discord (Gateway session, intents 0,
  configurable status/activity), self-healing, no DB access. New dependency `websockets` 17.1.
- `status` shows the presence state.

## 1.3.0 — 2026-10-04

- **Source allowlist** in `src/newsrelay/sources.toml` (30 outlets), enforced by the relay: candidates
  citing other sites are flagged `SOURCE_NOT_ALLOWED`, stories citing them are rejected. Optional
  per-installation override `/etc/newsrelay/sources.toml`.
- `scripts/build_prompt.py` reads the same file; the separate example lists were removed.

## 1.2.2 — 2026-10-04

- Prompt template + `scripts/build_prompt.py` (sources, language, region, topics, time).
- New README, CUSTOMIZING guide, CONTRIBUTING, security policy, CI workflow.

## 1.2.1 — 2026-10-04

- Discord layout: `##` heading, category emoji line, structured body, "📰 Sources" with named links.
- Task prompt: daily 18:00, every listed source checked, fixed markdown body layout.

## 1.2.0 — 2026-10-04

- Discord **bot** transport (default): posts to a fixed channel id with a token from a systemd
  credential; uses `nonce` + `enforce_nonce` so ambiguous sends are retried safely (max. 4× within
  the de-duplication window) instead of being parked as uncertain. Webhook remains as fallback.
- `set-bot-token`, `test-discord`; status shows `discord_mode`.
- Log redaction covers Discord bot tokens.

## 1.1.0 — 2026-10-04

Production audit release.

- Lock regenerated with pip-tools: hashes for every distribution (was: only the Pi's wheels, so
  installs failed elsewhere); installs from PyPI only (Raspberry Pi OS piwheels extra index ignored);
  the app is no longer built at install time (that fetched an unpinned setuptools).
- Worker: READY only after lock, DB, webhook parsing and crash recovery; watchdog pinged by the loop
  itself (the old helper thread treated a missing heartbeat as fresh); clean resource shutdown.
- API: READY after `/readyz` through the real listener; `/livez` drives the watchdog; healthcheck
  restarts the unit that actually failed.
- Research windows: bounded 7-day catch-up, checkpoint clamped to the window — long outages are no
  longer silently skipped (the old 14-day cap could jump over unresearched time).
- Outbox: no age-based expiry; failed items recoverable (`outbox requeue`, `requeue-failed`);
  retention never prunes payloads/bodies of unresolved items.
- Dedup: different numbers/years and opposite negations are never the same fact (fixed false
  duplicates like "Prize 2025" vs "2026" and "not confirmed" vs "confirmed"); subset facts; topic
  vocabulary signal; topics older than 30 days are never auto-duplicates without URL/fingerprint.
- HTTP: chunked oversized bodies return 413 (returned 500 on `/register`); unknown top-level tool
  arguments rejected (were silently ignored).
- OAuth: parsed redirect URI validation; RFC 9207 `iss`; metadata advertises public clients.
- Discord webhook URL validation is structural (token length is not documented as fixed).
- Installer: migration rehearsal on a copy, maintenance window, pre-upgrade snapshot, DB + code
  rollback; `upgrade-check` command; richer `status`.
- `begin_run` no longer returns recent headlines (tokens); returns `research_until`/`catch_up` and a
  delivery warning only when degraded.

## 1.0.0 — 2026-10-03

Initial release.

- MCP server (official `mcp` 2.3 SDK, Streamable HTTP, stateless JSON) with six tools; four are
  genuinely read-only, so each run needs exactly one write call.
- Built-in OAuth 2.1 authorization server: DCR restricted to ChatGPT callbacks, PKCE S256, owner
  passphrase consent with lockout, hashed rotating tokens, 180-day refresh.
- Layered local dedup (canonical URL, fact-set/title fingerprints, aliases, FTS5, RapidFuzz).
- Checkpoint with 6 h overlap, catch-up after outages, idempotent run keys.
- Durable SQLite outbox, single worker, Discord `wait=true`, 429/5xx/unsent/uncertain handling.
- Semantic, grapheme-safe message splitting; mention-proof output.
- Verified backups with rotation, integrity checks, retention/aging, restore test.
- Hardened systemd units with watchdog; health timer; idempotent installer with release rollback.
