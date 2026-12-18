# AGENTS.md — CloudDog-Muse-Storage-Disc-Assistant

# ANTI-CLOBBER LAWS (owner 2026-10-17 — the DXMMII 54k-file wipe)

On 2026-10-17, commit cd3bf38 ("DXMMII limb system", PR mhvnsnt/western-heart#221) deleted 54,456 files against 105 additions. The commit message said nothing about deletions. Nobody read the deletion list before merging. The repo was 99.996% gone. These laws exist so that never happens again. Every agent, every repo, every commit, every merge.

1. DELETION CHECK — before every commit, read `git status` and the diff stat. Every deleted file in the diff must be something your task intended to delete. A deleted file your task did not delete on purpose means STOP: do not commit, do not push, report what you found. The working tree is wrong, not the task.

2. OWN THE TREE — never `git add -A` or `git commit -a` in a working tree you did not fully populate yourself. Before committing, verify the tree is complete: file counts match the remote branch you branched from (your task's own additions and changes aside). A tree missing files you didn't delete is damaged — don't sweep it into history.

3. CIRCUIT BREAKER — if a commit would delete more than a handful of files outside your task's scope, STOP and report instead of committing. A big deletion count is a hard stop, not a warning to scroll past. Committing unexplained deletions "and letting someone else figure it out" is the failure.

4. SAY THE DELETIONS — the commit message names every deletion. One deleted file gets one line; many deleted files get a count plus what category went. A commit whose message and diff disagree is a hard failure — don't push it.

5. MERGE GATE — the merger reads the PR's deletion list against the task description before merging. Unexplained deletions block the merge. "CI is green" does not excuse a deletion list the task never asked for. A red, conflicting, or lossy PR stays open with a comment naming the blocker.

(Co-authored with Aider and Copilot per the ALL-AGENTS-WORKFLOW LAW. Cline's seat stays open — its free-tier API was down during drafting.)


Operating manual for this repo. The main workspace AGENTS.md holds the full
law library; this file holds what is specific to Cloud Dog.

## PRE-MADE PARTS FIRST

PRE-MADE PARTS FIRST (Mars, 2026-11-20): Don't hand-build what already exists and works well. Before decoding, decrypting, reverse-engineering, or building anything from scratch, go get the pre-made part from wherever it already exists and work FROM it. Sources: commercial games, open source, closed-source teardowns (study from public sources, rebuild equivalents), the fan translation / ROM hacking scene, the modding community, fan-made tools and docs, decompilations (decomps) and recompilations (recomps), community knowledge (Xentax/ZenHAX, TCRF, wikis, FAQs, archive.org). Like building a machine: you don't build a battery or a cog from scratch, you order the pre-made part and keep building. Spend the work on the innovative parts, not on re-doing what's already well-built. Only build from scratch what nobody has already built.

## NO-LOCAL-CLUTTER LAW (owner 2026-10-17)
Disk is a cache, not storage. Everything goes to TeraBox, Drive, Kaggle, or
GitHub — then clears local. All agents, all chats, every lane. Disk stays
under 75%.

## What this repo is
`cloud_dog.py` — the real disk-hygiene engine. Stdlib-only Python CLI.
Default dry-run. Verify-then-delete only. Wired into the disk-space-guardian
cron (every 10 min).

## Hard rules for any agent working here
1. NEVER delete anything unverified. A registry entry is a claim; the
   `verify` step against the live store is the proof.
2. NEVER kill in-progress downloads/uploads. In-flight work is sacred.
3. Never touch `/tmp/cj-canon` (aider lane's files).
4. Never delete inside `agent-ops/checkpoints/` — lane manifests are sacred.
5. Respect `.DO_NOT_DELETE*` markers — they veto deletion for the whole tree.
6. TeraBox entries auto-verify ONLY when `.creds.json` exists AND the live
   `tbupload.py ls` succeeds. Otherwise they need a manual live check
   before any delete. (v2; v1 never auto-verified TeraBox at all.)
7. Every deletion logs to `~/workspace/agent-ops/disk-cleanup-log.md` with
   the backup location, plus a structured event in
   `~/workspace/agent-ops/cloud-dog-audit.jsonl`.
8. Branch → PR → merge (merge commit, never squash). CI must be green.
9. Test before commit: `python3 -m pytest test_cloud_dog.py` must be green,
   and a live `python3 cloud_dog.py scan` + dry-run `reap` must run clean.
10. Mirror mode (`mirror` cmd) never holds more than one part locally
    (default 100MB); each part is uploaded, verified, and deleted before
    the next streams. The manifest (`agent-ops/mirror-manifest-*.json`)
    is the reassembly record — never delete it.
11. Daemon mode (`daemon` cmd) is the standalone alternative to the
    guardian cron. One instance only (pidfile); SIGTERM/SIGINT stops it
    cleanly. Default is dry-run; `--apply` enables real deletes.

## v2 commands (2026-10-17)
- `mirror --magnet URI|--torrent-id ID --store github|terabox|kaggle ...`
  TorBox cloud torrent -> CDN link -> Range-stream into rolling part files
  -> per-part upload + verify + immediate local delete. Needs the
  `custom.torbox` Secure Vault credential. Store dest flags: github needs
  `--repo` + `--release`; terabox needs `--remote-dir`; kaggle needs
  `--dataset owner/slug`.
- `mirror --direct --magnet URI|--torrent PATH|--url URL --store ...`
  Same upload/verify/delete pipeline, but the download happens on this
  machine with aria2c (no TorBox credential needed). Trade-off: disk holds
  the FULL download while aria2c works (free-space guard fails closed);
  the source file is deleted as soon as its parts verify.
- `daemon [--interval 600] [--apply] [--pidfile PATH]`
  Continuous enforce loop with pidfile, signal handling, per-cycle audit
  events. Refuses a second instance.
- `register --store` now accepts `github | terabox | kaggle`, with
  `--remote-dir` (terabox) and `--dataset` (kaggle) flags.
- `verify` / `reap` dispatch on the entry's store: github (release asset
  API), terabox (`tbupload.py ls` + size), kaggle (`/datasets/view` + size).

## New commands (2026-10-17, this lane)
- `stream --watch-dir DIR [--tier github|drive] [--repo o/r] [--tag T] [--chunk-bytes 100M] [--settle-secs 300] [--loop] [--retrievability-proven] [--owner-surfaced]`
  Watch-dir streaming (2026-10-20, docs/STREAM-MODE.md): settled files in
  the watch dir are uploaded in ~100MB chunks, each chunk byte-verified
  against the LIVE store, then the local copy clears (DELETE-AS-YOU-GO —
  disk falls while a download lane is still working). Checkpoint
  manifest `.clouddog-stream-manifest.json` in the watch dir is SACRED
  and is the sole source for the published final manifest (Scooby
  lesson). Game files clear only at the strict bar (verified +
  pull-back proven + owner surfaced). TeraBox refused for live streams
  (no remote checksum, H2). The daemon runs the same passes from
  `~/.clouddog/stream-dirs.json` (re-read every tick, no restart).
- `hash --file PATH [--json]`
  Hash one file with the fast-hash engine (`fast_hash_file`: blake3 pip
  module -> bundled b3sum -> stdlib sha256); prints which backend ran, the
  digest, and the MB/s rate. Local comparisons only — registry/GitHub
  digests stay sha256.
- `agent-audit [--quota 20G] [--top N] [--json] [--root DIR]`
  Per-agent workdir report for the AGENT DISK PUSH LAW: per top-level dir
  under ~/workspace shows bytes (dust fast path, walk fallback), file
  count, registry coverage % (bytes with a live store entry), cleared
  bytes, and flags (`over_quota`, `uncovered_big`,
  `mostly_unregistered`). Read-only — never deletes; shows which lanes
  still need their work pushed to a store before any reap.
- dust `1.0Mi`-style sizes now parse (bundled dust 1.2.6 emits IEC
  suffixes; previously every dust size parsed to 0).

## New commands (2026-10-21, CloudDog Fetch lane)
- `fetch --magnet URI|--torrent PATH --zip --want-manifest TSV --store github --repo O/R --release TAG [--dry-run] [--limit N] [--tracker URL]... [--add-peer HOST:PORT]...`
  Self-hosted TorBox replacement (owner directive 2026-10-20). libtorrent
  piece-selective download: only the pieces covering the zip tail/central
  directory and the wanted entries are fetched — NEVER the whole archive.
  Entries verified (size + CRC32 vs CD, SHA256 on land), uploaded,
  registered with mirror records, local copies deleted as they verify.
  Design + measured network constraints (UDP blocked; tracker announces
  via the egress proxy; peer TCP blocked inside the agent sandbox):
  `docs/FETCH.md`. Research: `docs/RESEARCH-FETCH-2026-10-21.md`.
  Engine is a managed dependency (`pip install libtorrent`), imported
  lazily by `clouddog_fetch.py` so the rest of the CLI stays stdlib.
- `register-mirror --file KEY --store ... [--verified]`
  Records an additional mirror location on a registry entry. A file's
  record = hashes + size + every mirror (locator + URL + pull-back
  command). `--verified` only when the mirror was actually checked.
- `pull-back --file KEY [--mirror-index N]`
  Downloads a registered file back from a mirror and verifies SHA256 +
  size against the registry. The retrievability proof for mirrors.

## Registry contract
`~/workspace/agent-ops/cloud-dog-registry.json`:
```json
{
  "version": 1,
  "entries": {
    "/abs/local/path": {
      "store": "github|terabox|kaggle",
      "repo": "mhvnsnt/some-repo",
      "release": "some-tag",
      "asset": "part-aa",
      "remote_dir": "/CN-Gigaleak/show",
      "dataset": "marsfmmg/my-dataset",
      "sha256": "<hex>",
      "size": 104857600,
      "status": "registered|reaped",
      "registered_at": "...",
      "note": ""
    }
  }
}
```
Lanes register with `cloud_dog.py register ...` after THEY verify the upload.
Cloud Dog re-verifies independently before deleting.

---

## Spark-app lane registry snapshot (2026-10-17)

Verbatim from the spark/Gemini build's export bundle. Historical snapshot
of the lanes as that app saw them; the live state lives in the registry
and `~/workspace/agent-ops/disk-cleanup-log.md`.

# Multi-Agent Protocol & Broadcast Registry (AGENTS.md)

> **MANDATE: THE NO-LOCAL-CLUTTER LAW & STREAM REAPER RULE**
> *Disk is a cache, not storage. Everything on disk gets mirrored to GitHub/TeraBox continuously — mid-download, mid-upload, active work, all of it — instead of waiting for 100%. As each file or blob hash verifies, the local copy is deleted on the spot.*

---

## 1. Active Operational Lanes

| Lane | Agent Name | Current Work & Target | In-Flight Status | Verification & Eviction Policy |
| :--- | :--- | :--- | :--- | :--- |
| **Lane 1** | `Scooby Stream Reaper` | 717 total blobs -> GitHub repo | **DONE: 717/717 verified** | All 717 verified; local chunks cleared on the spot (+2.5 GB freed) |
| **Lane 2** | `Priority 8 Files Team` | DOA4 tars, DXMMII parts, MP4s (3.7 GB) | **Clearing as verified** | Extracted parts clearing as each hash verifies on GitHub |
| **Lane 3** | `Small Files Team` | 55 files (Zui, proof logs, EP02 media) | **DONE: 55/55 verified** | All 55 cleared (+762 MB freed) across western-heart, cape-jones, TRIPPEDD |
| **Lane 4** | `Western-Heart #231` | 54k-file restore PR | **GREEN & mergeable** | Ready to merge; passed all CI checks |
| **Lane 0** | `10-Minute Loop Watchdog` | CloudDog v2 Guardian | **Active loop (v2)** | Sweeps every 10 min; verify-then-delete across GitHub/TeraBox/Kaggle |

---

## 2. In-Flight Stream Reaper Protocol

```python
# Stream Reaper Invariant:
for blob in lane.pending_blobs:
    upload_hash = github_uploader.push_blob(blob)
    if verify_hash(upload_hash, blob.sha256):
        os.unlink(blob.local_path)          # DELETED ON THE SPOT
        manifest.record(blob.id, upload_hash) # Manifest retains reference
        report_freed_space(blob.size)       # Disk drops while upload runs
```

---

## 3. 10-Minute Watchdog Log Proof
- `07:24`: Cleared 11G dead download dir and stale staging containers.
- `07:54`: Cleared 445 Space Ghost files plus their associated zip archives.
- `08:04`: Purged Gumball failed partial chunks and buffer underrun scratch.
- `08:34`: Patched around GitHub file-size blocker and pruned failed chunk retries.
- `09:04`: Restarted stalled upload lanes after proxy flake; nursed Scooby lane.
- `09:24`: Flight-assist pass finished: 8.4 GB cleared. Every upload lane alive.
- `09:34`: Next sweep queued now.

*Permanently ratified across all chats and sub-agents.*

## PULL-IN-FIRST LAW (owner order, Nov 27 2026)
Never hand-tool or build from scratch anything that already exists. Before writing new code, assets, rigs, animations, tools or pipelines, search for and pull in complete existing work in full: commercial/industry-standard tools the owner owns (e.g. Toon Boom Harmony), open-source engines, templates, kits and add-ons, mocap/animation libraries, and already decoded or deciphered formats and data (the owner's reverse-engineering and teardown repos, Tekken 7 Steam files, community modding tools). Wire them in instead of rebuilding. Hand-building is allowed only for the parts nothing existing covers, and the PR must say what was searched. Licensing: decoded commercial game data stays in private repos for reference; anything shipped or sold must use owned, licensed or open-licensed pieces.

<!-- STANDING-RULES-2026-12-16 -->
## Standing rules (owner, 2026-12-16 — correct by default, never make him repeat these)

- 2D IS 2D, 3D IS 3D LAW (user, 2026-12-16): across all show/cartoon/anime repos, 2D and 3D versions stay separate unless he merges them. Some shows are 2D-only, some 3D-only, some (e.g. Cape Jones) have both. 2D means real 2D animation: drawings, Grease Pencil rigs, generated images/frames and video made the 2D way. 3D means real 3D models/rigs animated the 3D way. Never present 3D from a flat angle or 2.5D as the 2D version, and never present 2D/2.5D as the 3D version. Higgsfield/Kling 4.5/Wan/GPT-6.3 Astra (reel 2026-12-16) get researched, pulled in and wired into all show/cartoon/anime repos under this law: generated video is a 2D-route tool (panels/frames to shots, Grease Pencil cleanup/rigs) and, for 3D shows, previz/reference/inserts only; final 3D stays real 3D rigs in Godot/Blender.

- FINISH FIRST LAW (user, 2026-12-16, all games/shows/everything): agents keep building pipelines, tests, inventories and fixes around the work instead of finishing anything; an animator/studio would have finished Episode 1 by now, AI is supposed to help not hinder, and he has nothing finished to show. From now on every project drives ONE locked-scope finished thing first (rough cut episode, playable match/build) with draft-first proof he can watch/play, polish after. No new pipeline/inventory/perfection lane may jump ahead of the finishable deliverable; reports lead with the finished/watchable/playable thing or exactly what blocks it.

- READY BEFORE CREDITS (user, 2026-12-16): never spend generation credits/money until everything is ready first (script locked, model sheets, start/end frames, prompts, voice, edit timeline) and shown to him; jumping the gun and spending to do it wrong is the failure he keeps catching. Prefer free top-level routes that do as good or better (open weights, daily free tiers) before paid credits.

- ACCOUNTS/TOOLS WIRED INTO REPOS (user, 2026-12-16): everything that can go into show/game work (tools, accounts he authorises, credit routes, top industry-standard method) gets wired directly inside the repos as a non-secret registry/pipeline pack, so he never has to repeat "go get this, go use this, find the best way" to agents again. He has Google AI Pro Flow credits, including a second Google account Marquise Whitaker Gmail account with way more Flow/Veo credits; Higgsfield free account holds 10 welcome credits untouched. No passwords/credential values in repos, ever; saved logins stay in Secure Vault, agent clicks Google/account/Continue.

- CORRECT BY DEFAULT (user, 2026-12-16): work should be done so correct that all he has to do is come in with new ideas. He should not still be repeating something said three months ago a hundred times a day. Every standing rule is applied without being re-asked, checked against the repos/memory/registry before acting and before reporting; if he has to repeat a rule, that is an agent failure to record and fix permanently, not a new instruction.

Tools/accounts registry: docs/higgsfield-anime-pipeline/TOOLS_AND_ACCOUNTS.md in show repos (Flow Pro primary incl. Marquise Whitaker Gmail Pro pool, Higgsfield free 10cr held). Anti-slop: locked model sheets, storyboard start/end frames, Frames-to-Video + Ingredients, one action per short shot, draft-select-retake, Grease Pencil cleanup, edit/sound/captions; never one-prompt text-to-video as finished shot.
<!-- /STANDING-RULES-2026-12-16 -->
