---
name: suno-song
description: Make a Suno song or a whole album end to end through the suno MCP server, using every documented best practice. Use when Ariel says "/suno-song", "make a song about...", "write and generate a track", "make an album / EP / mixtape", "a Suno song in the style of...", "cover/extend/remix my song X", or asks to turn lyrics, a poem, a story or a theme into music. Plans the sound bible, writes lyrics with section tags, builds the style prompt and exclusions, picks model and sliders, generates two takes per call, waits, listens back with Suno's own ear, picks keepers, fixes instead of restarting, and files albums into a workspace plus an ordered playlist. NOT for music videos (use the server's `music-video` guide in server-guides.md) or bulk library exports.
---

# /suno-song: one song or a full album, done properly

Two companion files live next to this one. Read them when a step needs detail:
- `REFERENCE.md`: every suno MCP tool with exact params, limits, costs, and the research behind each rule (official vs community tagged).
- `server-guides.md`: Suno's own `getting-started` and `music-video` prompts, verbatim. A music video request follows `music-video` exactly.

Tools are deferred: load what you need in ONE ToolSearch, e.g.
`select:mcp__suno__account-usage,mcp__suno__audio-create,mcp__suno__audio-wait,mcp__suno__audio-listen,mcp__suno__audio-listen-wait,mcp__suno__audio-analysis,mcp__suno__audio-retrieve,mcp__suno__voices-list,mcp__suno__library-search`
Album runs add `workspaces-create,workspaces-update-clips,playlists-create,playlists-add-clips,playlists-list-clips`. Fixes add `audio-extensions-create,audio-full-song,audio-covers-create,audio-edit`.

## 0. Money rules (never skip)

- `account-usage` first (free). Say the balance and which `model` label you will send. Gate on what it returns: send a `model` only if it is in `allowed_models`; send `controls`, `negative_style` and `vocal_gender` only if `features` has `controls.advanced`; covers/extends/mashups/stems/voices only if their feature (`generate.cover`, `generate.extend`, `generate.mashup`, `generate.stems`, `voices`) is listed. Drop what isn't granted and say so in one line. (The Pro plan seen on 2026-11-28 was set to cancel 2026-11-30, so this can change.) For anything headed to stores, record the plan you saw: commercial rights follow the plan at creation time. Downloads are capped per month (reported 2026-09: Pro 20, Premier 60), so count them into an album budget.
- Every create/cover/extend/mashup call = **2 takes, ~10 credits**. A single song: say "10 credits" and go. An album or more than 3 calls: show the plan with a total credit estimate and get one yes for the batch, then run it without asking per track.
- `max_mode` ONLY when Ariel says "Max Mode" by name, only on the songs he names.
- Downloads spend separate download credits: call `audio-download` without `confirm`, and on `requires_credit` ask Ariel before re-calling with `confirm: true`. Never download unasked; link the `song_url` instead.
- Stems (10 or 50), MIDI (10), Visuals: state the cost before the first call. Free tools (listen, analysis, alignment, full-song join, library) need no ask.
- Never publish (`audio-settings` visibility), like, or edit a song's text unless asked.

## 1. Brief (decide, don't interrogate)

From Ariel's request settle, filling gaps with your own call and stating it in one line:
theme and point of view, genre world, mood arc, vocal (gender, character, or a `voice_id`), tempo feel, length, language, explicitness, instrumental or not.
Ask only when a choice changes the whole result and the request gives no hint (e.g. "an album" with no genre at all). Otherwise make it and say what you chose.

If he names a real artist, translate it into descriptors (era, instruments, vocal texture, production). Never put an artist name in `style`, `lyrics` or `title`.

## 2. Style prompt (`style`, max 1000)

Order matters, earliest words weigh most:
1. Primary genre + subgenre (+ era)
2. Tempo/energy, with BPM and key as text when they matter ("92 BPM, D minor"). Community guides say exact BPM is not reliably obeyed; treat it as a hint and check with `audio-analysis` (house call, not sourced)
3. Two to four signature instruments, named specifically (gear and playing technique beat generic words: "nylon-string rasgueado", "sliding 808", "Rhodes through tape wobble")
4. Vocal: gender, register, texture, delivery ("low raspy male baritone, half-spoken verses, stacked harmonies on the hook")
5. Production and space ("dry up-front vocal, saturated plate reverb on the chorus, tape saturation")
6. Mood/arc in one clause ("tense verses opening into a triumphant major-key chorus")

Target 40-200 characters for most songs, up to ~600 for detailed section-by-section direction. In Ariel's own library, 40-200 character styles averaged 2.3x the plays of short tag lists (under 40 chars). Dense comma-separated phrases, no full sentences of prose, no negations ("no X" belongs in exclusions), no slider text ("weirdness 20%" does nothing).

`negative_style` (exclusions): 2-5 items that the genre tends to drag in and you do not want ("auto-tune, EDM drop, trap hi-hats"). Instrumental: add "vocals, singing". Only valid in custom mode (with `style`).

## 3. Lyrics (`lyrics`, max 5000)

Structure with bracket tags, one per line, exactly spelled (a typo gets sung):
`[Intro]` `[Verse 1]` `[Pre-Chorus]` `[Chorus]` `[Verse 2]` `[Bridge]` `[Breakdown]` `[Instrumental]` `[Final Chorus]` `[Outro]` and `[End]` on the very last line.
- Directed tags work: `[Verse 2: whispered, piano only]`, `[Chorus | anthemic | gang vocals]`. Keep each to a few cues, most important first.
- Number verses; give each new words. Repeat the chorus text word for word so the melody repeats.
- 4 lines per section (8 for long verses or rap), ~6-10 syllables per sung line, matching lines within 1-2 syllables. Rap can run denser.
- `(parentheses)` = backing vocals/ad-libs, CAPS = intensity, hyphen-stretching = held notes ("a-wa-a-ay"). Fix a mispronunciation by respelling phonetically.
- One central image or metaphor per song, carried through. Concrete nouns and verbs; a specific place, object or moment per verse.
- (House rule, not from Suno docs) Ban the AI-lyric clichés unless Ariel asks for them: neon, echoes, shadows dance, tapestry, symphony, whispers in the night, fire in my soul, rise above, broken chains, "we are the ones", heart of gold, journey, destiny, ethereal anything. Read the draft aloud in your head; cut any line that could sit in any other song.
- Use hyphens, not em dashes.
- Song length follows lyric length. ~3 min ≈ 2 verses + 3 choruses + bridge. For a hard length, set `duration` (15-360 s); leave `duration_strict` false unless a hard cap matters, because strict truncates with no outro.

Simple mode (`description` only, max 3000) when Ariel just gives an idea and wants Suno to write: describe genre, mood, vocal, subject and structure in plain language. It takes no `style`, `lyrics` or `negative_style`. Prefer custom mode whenever you wrote the words or need control (Ariel's library is almost entirely custom-mode songs with his own style text).

## 4. Model and sliders

| Goal | `model` | `controls` |
|---|---|---|
| Final render, faithful to prompt | `v6` | `style_influence` 0.70-0.80, `weirdness` 0.35-0.55, `variety` 0 |
| Explore / genre-blend / surprise | `v6-wild` | `weirdness` 0.65-0.85, `style_influence` 0.55-0.65, `variety` 1-2 |
| Cheap fast prototype (lyrics, structure check) | `v6-mini` | as for v6 |
| Album consistency | same model on every track | identical `controls` on every track, `variety` 0 |

- `variety` 0 keeps the style tags as written (official): use it whenever the wording matters or across an album.
- `audio_influence` is only valid with a `voice_id` on audio-create (400 otherwise); with a voice start ~0.6-0.7 (house guess; no documented range).
- `vocal_gender` (`male`|`female`) when no voice is set and gender matters.
- Ariel's own settings cluster at weirdness 0.4-0.7 and style influence 0.6-0.75: a good default starting point.
- Change one slider at a time between retries, and note what changed.

## 5. Generate, wait, listen, pick

1. `audio-create` (custom mode: `lyrics`, `style`, `title`, `negative_style`, `model`, `controls`; add `workspace_id` for albums, `voice_id` if any). Give each call an `idempotency_key` (e.g. `album-slug-t03-r1`) so a retry never double-charges.
2. `audio-wait` with BOTH `clip_ids` in `ids` in one call (`until: complete` when you need the finished file; re-call while pending). Never poll audio-retrieve in a loop.
3. Judge each take for free:
   - `audio-listen` with a pointed question, e.g. "Compare to this brief: <style>. Are the lyrics intelligible, does the chorus land, is the vocal the requested character, any artifacts, abrupt ending or run-on? End with JSON {match_score_1_10, bpm, key, vocal_notes, issues[]}". Up to 5 open at once; collect with `audio-listen-wait`.
   - `audio-analysis` for BPM/key/sections when tempo or key consistency matters (albums).
4. Present both takes to Ariel with `song_url`, a one-line verdict each, and your pick. A take is a keeper when it scores 8+, has no issue that a fix can't solve, and its ending resolves.
5. If neither take is a keeper, revise once with a specific change (one slider or one style clause or a lyric fix), not a full rewrite. After 3 failed revisions, simplify the idea and say so.

## 6. Fix, don't restart

- Too short / needs another section: `audio-extensions-create` from the last stable moment (`continue_at` in seconds, from the analysis section map), with `lyrics` for the new part ending in `[Outro]`/`[End]`. The result is only the continuation: join with `audio-full-song` on the LAST extension (free). Extend one chain end, never both takes.
- A line or section wrong in an otherwise good take: `audio-create` with `reference_audio_ids: [that one id]` and a `description` naming the song by title, e.g. "In <Title>, change the second chorus line to '...'" (no `duration`, `instrumental` or `vocal_gender`; more than 5 changed places re-sings it as a cover). Unverified via MCP: check the result with audio-listen.
- Wrong arrangement or vocal but good song: `audio-covers-create` with the new `style`, and pass the original `lyrics` (they are NOT carried over), low weirdness, high `audio_influence` to stay close.
- Typo in displayed lyrics or title only: `audio-edit` (text only, no re-sing).
- Keep the original take; every audio fix is generative.

## 7. Album mode

1. **Album promise**, one sentence: "<genre world> record about <theme>, moving the listener from <state> to <state>." Plus a line on what does not belong.
2. **Sound bible** (write it into the run log, step 8): genre family, tempo range, 3-5 anchor instruments, vocal character (one `voice_id` if Ariel has one: `voices-list` `own` then `loved`; to make one, `voices-start` and give him the link), production words, ONE shared `negative_style`, ONE model, ONE `controls` set with `variety` 0.
3. **Track list with roles**: opener, lead single, depth, energy lift, interlude, centerpiece, cool-down, closer (8-12 tracks; 4-5 for an EP). Vary tempo, key and density between neighbours; never three similar tempos in a row. Each track: title, role, BPM + key, a style DELTA appended to the shared core, lyrics, length.
4. **Proof track first**: generate the lead single, listen, lock the bible (adjust it if the take shows the core is off). Only then batch the rest.
5. **Cost line before the batch**: tracks × expected calls (budget 2 per track, ~20 credits) + a 20% fix reserve. One yes, then run.
6. **Organize**: `workspaces-create` (album name) and pass `workspace_id` on every create; `playlists-create` (album name, private) and `playlists-add-clips` with the keepers IN TRACK ORDER (adds append, so add in order, one call). Verify with `playlists-list-clips`.
7. **Sequence check**: from `audio-analysis`, confirm key/tempo flow and that each track's first and last 15 s hand off cleanly; the closer must end on `[End]`, not fade mid-line. Refit any track that breaks the arc.
8. **Deliver**: playlist + workspace names, one line per track (title, role, BPM/key, keeper url, credits spent), total credits used vs balance left. Offer (don't run) WAV downloads and stems with their costs.
9. **Releasing it?** Everything after generation (lyrics alignment for metadata, mastering, cover art, release.json, risk audit, Amuse, Spotify Canvas, socials, revenue readouts) is the `album-release` skill. When the album is meant for stores, it called this skill for stage 2 and takes back over here.

## 8. Run log (always)

Write `C:\Users\ariel\Music\suno\<YYYY-MM-DD>-<slug>\run.md` (create the folder): the brief, sound bible, every call's full params (style, negative_style, model, controls, lyrics), clip ids, listen verdicts, keepers and credits. This is the reproducible recipe: a later "make another like track 3" starts here, and old songs can be found with `library-search`.

## 9. Content limits

No real person's voice cloned without consent, no artist names in prompts, no lyrics copied from existing songs (paraphrase the idea, write original words). Suno refusals: revise once only for a named artist/character; never reword to slip past moderation. Explicit language is fine when Ariel asks for it.

## 10. Done means

Every song requested exists as a finished take that Ariel has a `song_url` for, each verified by `audio-wait` status `complete` and an `audio-listen` verdict; albums are in their playlist in order (checked with `playlists-list-clips`); the run log is written; credits spent are reported from a fresh `account-usage`, not estimated.
