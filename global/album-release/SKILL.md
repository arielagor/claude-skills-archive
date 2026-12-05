---
name: album-release
description: Take an AI-generated album from market research and concept through Suno generation, mastering, artwork, metadata, risk audit, Amuse distribution, Spotify Canvas, short-film socials and a 7/28-day money readout. Use when Ariel says "/album-release", "make the next album", "new album soup to nuts", "release an album", "take this album to Spotify", "distribute these songs", or wants any stage after Suno (master, cover, release.json, Amuse, Canvas, socials, measure). Generation itself is delegated to the suno-song skill. Built from the B1TR0T releases (Neon Dystopia, PUSSY.EXE, Bitrot Bestiary, 2026).
---

# /album-release: concept to paid streams

The goal is **profit**: an album people find through short video, stream on Spotify and watch on YouTube. Every stage below produces a file that proves it is done (the **gate**). Do the stages in order. Skip a stage only if its gate artifact already exists, and say so.

Companion files (read the one a stage names):
- `references/market-2026-12.md` holds the market evidence and platform rules (stage 0).
- `references/gotchas.md` lists every lesson from three releases. Read it once per album before stage 2.
- `references/release-json-schema.md`, `references/amuse.md`, `references/s4a-canvas.md`.
- `scripts/bpm.py` (stage 3), `scripts/master.py` (stage 4), `scripts/validate_release.py` (stage 6), `scripts/beatlock.py` (stage 10), and `scripts/templates/canvas-posters.mjs` and `veo-canvas.mjs` (stage 10, copy and edit per album).

Working folders: the release root is `C:\Users\ariel\iCloudDrive\<ARTIST>\<Album>_release\` with `artwork/ audio_wav/ audio_mp3/ metadata/ spotify_canvas/`. The run log goes in `C:\Users\ariel\Music\suno\<date>-<slug>\run.md`. The socials repo is `C:\Users\ariel\.claude\projects\b1tr0t-social`.

**Run it start to finish in one go (Ariel, 2026-12-03).** A run of this skill ends with the album submitted for release **"as soon as possible"** (never a future date unless Ariel names one), and every stage that waits on nothing done in the same session: build the single and the album together, start the Canvas loops, the Duet film handoff (stage 11) and the YouTube long-form video while Amuse reviews, and arm the live-check commitments. Do not park stages behind a "single first" plan or ask again for a yes Ariel already gave. Ariel lets Claude click Delete on Amuse releases when a release must be rebuilt (2026-12-03). Be fast and token-efficient: parallel subagents for independent builds, reuse earlier scripts, no repeated screenshots.

Standing rules:
- No em dashes in anything public.
- Never print keys.
- Unreleased audio stays private.
- Files go to Ariel via SendUserFile.
- Confirm purchases (item plus total) before paying.
- Never reword a prompt to slip past a content filter. Tone it down once, or ship the fallback.

## 0. Market check and concept pick
- If `market-2026-12.md` is more than ~60 days old, refresh it with a Sonnet research agent: which AI music lanes earn now, and what changed at Spotify, YouTube, Amuse and Suno.
- Pick the lane by evidence of **durable earnings**, not spikes. As of 2026-12 the best lane is retro soul/blues originals. Others: house singles, YouTube long-form or functional music, and character songs (trendy, young audience).
- Decide the identity:
  - Use an existing artist if the lane fits its brand.
  - Otherwise use a new alias with an **illustrated or stylised look, never a photoreal fake human** (Spotify's AI Persona badge removes such profiles from recommendations).
  - Check that the Amuse plan allows another artist.
  - Decide whose social accounts will post. The b1tr0t-social Buffer channels are B1TR0T's.
- Run `account-usage` on Suno: the plan must be active (commercial rights) and `allowed_models` must be listed. Also check the download allowance.
- **Gate:** `<release>/CONCEPT.md` records the lane plus its evidence, the identity, the revenue path (which platform pays and why), the budget (Suno credits and downloads, image and Veo spend), and the risks. Ariel says yes.

## 1. Album plan (clip-first)
- Album promise, sound bible and track roles follow suno-song section 7.
- **Plus the clip-first rule:** every track has a hook of 15-60 s that works alone as a vertical clip (a joke, a line people repeat, a dance beat, or a feeling in one image). Write the hook and its clip idea before the lyrics.
- Aim for 8-12 tracks of 2:30-3:30, with an original concept, real-feeling specifics and no AI-lyric clichés.
- **Gate:** `metadata/album_plan.md` lists each track's title, role, BPM and key, hook line and clip concept. Ariel approves the plan once.

## 2. Generate (delegate to suno-song)
- Invoke the `suno-song` skill in album mode: proof track first, one model, one set of controls, a workspace plus a playlist, and the run log.
- Budget about 20 credits per track plus a 20% reserve. Ask once for the whole batch.
- WAV downloads use the download allowance. Download only the keepers.
- **Gate:** the run.md lists the keeper `clip_id` for each track, and the playlist is verified in order.

## 3. Listen, measure, align
For each keeper:
- Run `audio-analysis` and save the dump. Then get BPM with `python scripts/bpm.py <run_dir>/bpm.json <wav>=<id> ... [--suno <id>=<dump.json>]`, a consensus of comb filter, long-lag autocorrelation and beat-line fit. Where it lists `alternatives` (2x, 3:2), listen and choose. Example: Bestiary 04 was read as 87 or 174, and 116 was chosen.
- Run `audio-lyrics-alignment`, then build the lyrics file **from what was sung**.
- Diff it against the written lyrics and fix any mismatch.
- Check the duration matches the keeper.
- Cache the analysis JSON next to the run log.
- **Gate:** `metadata/lyrics/track_NN.txt` for every track, plus a BPM and key table in run.md.

## 4. Master
- Run `python scripts/master.py <release_dir> <src...> --slugs ...`. It applies two-pass loudnorm to -14 LUFS / -1 dBTP, writes WAV 44.1/16 and MP3 320, and verifies the output loudness.
- **Gate:** `metadata/master_qc.json` with every row `ok: true` (the script exits 1 otherwise).

## 5. Artwork
- Album cover: 3000x3000 JPG plus one square cover per track, in one visual identity.
- **Cover text: artist name and album title only, or none.** No seals, taglines, URLs or real brand marks. Amuse rejected Bestiary for exactly this.
- **No paid options unless Ariel asks for them (2026-12-03).** Make one image per cover with a carefully crafted prompt and show it. He asks for changes himself. Regenerate only unusable output, such as stray text or broken figures. The same rule covers Veo, Suno takes and agent runs.
- **Track covers are fresh generations, one idea per song.** Each starts from the lyric's most specific image and has its own composition, palette and style reference. The set is unified by the medium (for example, a hand-made 1960s sleeve look) and one recurring motif, never by repeating the album cover's scene. Moth Torch v1 edited the album cover for every track, and all 10 came out the same room ("very boring and all basically the same").
- Check the result against `~/.claude/DESIGN-TELLS.md`.
- Tools: the registry role `image.default` for new images and `image.edit` for edits (`node ~/.claude/registry/cli.mjs get image.edit`; see registry, never type the id; about 4x cheaper per image than the model it replaced, see gotchas) or Gemini image on Vertex (mvat-focus-prod). The adult-content rule is in gotchas.
- **Gate:** `artwork/00_Album_Cover_3000x3000.jpg` and `NN_<slug>_3000x3000.jpg`. Verify with ffprobe that each is 3000x3000.

## 6. Metadata
- Fill `metadata/release.json` per `references/release-json-schema.md`. Durations are measured, not typed. `ai_disclosure` states the verified Suno plan.
- Run `python scripts/validate_release.py <release_dir>`. It checks paths, measured durations, lyrics opening lines, track count and brand marks. Missing `hook_clip`, `social_ok` and `bpm` are warnings only (older albums lack them), but a new album fills them.
- **Gate:** the validator exits 0.

## 7. Risk audit (Ariel gate)
- Write `RISK_REPORT.md` covering:
  - real brands or people
  - violence, religion or tragedy references
  - impersonation (no artist names in prompts)
  - minors
  - explicit flags
  - Suno rights
  - which tracks are `social_ok`
- **Gate:** Ariel writes "approved" (or `APPROVED_TO_PROCEED.md`). Nothing goes to a store before this.

## 8. Distribute (Amuse)
- Follow `references/amuse.md`.
- Expect the automatic AI flag. It means no Content ID and no Meta apps, so the revenue plan must not depend on them.
- **Gate:** the Amuse release id is in release.json and the status reads In Review. Then watch Gmail. On rejection, read Fix Now, fix it and resubmit. On approval, go to stage 9.

## 9. Live check and links
- Search Spotify (Spotify MCP `search`) until the album appears. Record the album and track URIs in release.json and in `_social/stock/LINKS.json`, including YouTube Music once it shows.
- Claim or verify the Spotify for Artists access for that artist.
- **Gate:** Spotify album URI recorded and every track playable.

## 10. Spotify Canvas
- Follow `references/s4a-canvas.md`: posters, Veo, beatlock, S4A post, read-back.
- The posters and Veo clips can be made during stage 8 while review runs. Posting waits for live.
- **Gate:** `out/report.json`, plus an S4A read-back where every tile plays at its `loop_s`.

## 11. Films and socials (clip-first launch)
- Build one 60 s vertical film per `social_ok` track around its hook, using the b1tr0t-social film stages (`README.md`: select > analyze > concept > scaffold > render > verify > caption > package). Stock goes to `_social/stock/<album>/<NN-slug>/film.mp4` plus `meta.json`.
- Mark the album live in `config/tracks.json`. `\B1TR0T\DailyFilm` then schedules one film a day 3-5 days ahead: Buffer for TikTok, IG Reels and FB Reels (isAiGenerated true), Postiz for YouTube Shorts.
- Add a **YouTube full-album long-form video** with a still or slow visual and chapters per track. YouTube is where AI music earns most. Set the synthetic-content disclosure.
- For a new alias with its own accounts: DailyFilm cannot post for it yet. The Buffer channels are hardcoded in `stages/lib/buffer.mjs` (`CHANNELS`, used at `stages/daily.mjs:102`), and live albums come from `config/tracks.json` with no artist field. First add a per-artist channel map (artist field in tracks.json, `CHANNELS` keyed by artist), connect the alias's accounts in Buffer and Postiz, and land that as a PR. Never use shareNow or addToQueue on live channels.
- **Gate:** Buffer read-back shows the first week scheduled with assets ready, and the long-form video is uploaded (private until Ariel sets it public, if the classifier blocks public).

## 12. Measure and double down
- **Day 7 and day 28 after live**, record in `metadata/metrics.md`:
  - views and saves per clip on TikTok, IG, FB and Shorts
  - Spotify for Artists streams, listeners and saves per track
  - YouTube views and watch time
  - Amuse earnings, once reported
- Name the top track and top clip. Recommend the next move: more clips of the winner, a follow-up single or EP in that style, or dropping the lane.
- Arm a commitment for each readout: `node ~/.claude/scripts/commitments.mjs add "<Album> day-7 readout: ..." --waiting "<what it waits on>" --due YYYY-MM-DD --project <release or repo dir>`.
- **Gate:** the day-28 readout, plus a recommendation to Ariel.

## 13. Close out
- Commit the repo changes (ledgers and docs) and update `HANDOFF.md`.
- File or refresh the GBrain `projects/` page for the album with `~/.gbrain/file-page.mjs`.
- Add any new lesson to `references/gotchas.md` in this skill.
- **Gate:** the handoff names the release state per platform and the next dated check.

## Done means
The album is live on Spotify with every Canvas playing. Films are scheduled. The long-form video is up. The release.json, risk report, master QC and Canvas report exist. Day-7 and day-28 readouts are armed. Every claim was checked against the platform itself, not against a tool's exit code.
