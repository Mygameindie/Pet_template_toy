# Pet sync — one shared engine, edited anywhere

Five repos run the same engine. Pet sync keeps it the same everywhere, in both
directions, using GitHub Actions only:

- **Edit the engine in any connected repo** (a game or a template). The change
  is sent to `Pet_template_toy` as a pull request, merged when its checks
  pass, released as a new engine version, and brought to every connected repo.
- **Each game keeps its own content**: art, audio, `game_config.js` (and its
  pet count), outfits, items, `index.html`. A sync never writes those.

## Connected repos

`pet-sync/registry.json` (in `Pet_template_toy`) is the list. Only these repos
are synced.

| Repo | Group | Master | Pets |
|---|---|---|---|
| Pet_template_toy | single | itself — the canonical engine | 1 |
| Seafairycookiepet | single | Pet_template_toy | 1 |
| Pet_template_toy2 | dual | itself (pins a release of the canonical engine) | 2 |
| Devilangelpet | dual | Pet_template_toy2 | 2 |
| Temu | dual | Pet_template_toy2 | 2 |

`sync_targets.txt` in each template must list exactly the registry repos whose
master is that template; the release fails on a mismatch.

## Layers (`pet-sync/manifest.json`)

| Layer | Paths | Goes to | Hub |
|---|---|---|---|
| L1 universal | `engine/**` (incl. `engine/VERSION`), `sync_engine.sh` | every connected repo | Pet_template_toy |
| L2 group | per group (now empty for both groups) | every repo of the group | the group master |
| downstream only | `README.md` (copied from the template, as before) | the template's games | — |
| L3 protected | `images/**`, audio, `game_config.js`, `outfit_config.js`, `outfit_presets.js`, `feed_items.json`, `garden_items.json`, `toys.json`, `index.html`, `clothing_template/**`, `sprite_template/**`, `engine-source.json`, `CNAME`, `.env*` **and every path not listed above** | never written by a sync | — |

L2 is empty because no non-engine file is byte-identical across every member
of a group except files that are protected (L3) anyway.

## How a change travels

```mermaid
flowchart LR
  E[Engine edit pushed to the default branch of any connected repo] --> U[Pet sync upstream workflow]
  U -->|PR pet-sync/up/...| H[Pet_template_toy]
  H -->|Engine check green| M[Pet sync auto-merge]
  M --> R[Release engine to games in Pet_template_toy: tag engine-vX]
  R -->|push, tested| S[Seafairycookiepet]
  R -->|PR pet-sync/down/engine-vX| T2[Pet_template_toy2]
  T2 -->|Engine check green, auto-merge| R2[Release engine to games in Pet_template_toy2]
  R2 -->|push, tested| D[Devilangelpet]
  R2 -->|push, tested| T[Temu]
```

1. **Upstream** (`.github/workflows/pet_sync_upstream.yml`, the same file in
   all 5 repos; logic in `tools/pet_sync_upstream.sh`). On a push to the
   default branch it compares the shared files with the engine release the
   repo is on (a game: tag `engine-v<engine/VERSION>`; Pet_template_toy2: its
   `engine.lock` pin). If they differ it creates branch
   `pet-sync/up/<repo>-<sha7>` in Pet_template_toy, applies the change with a
   3-way merge onto the newest engine, raises `engine/VERSION` by one patch
   number, re-locks `engine.lock` and opens a PR labelled `pet-sync` that names
   the origin commit. An edit made directly in Pet_template_toy without a
   version bump gets a PR that adds the bump and lock.
2. **Auto-merge** (`pet_sync_automerge.yml` in both templates). When the PR's
   Engine check passes, it is squash-merged if it is labelled `pet-sync`,
   changes only shared files + `engine.lock`, every check is green, sync is not
   paused, and its engine is newer than the default branch. A PR that became
   stale (another change was merged first) is refreshed: the default branch is
   merged in, the version raised again, and the checks re-run.
3. **Release** (`sync_engine.yml`). A push to a template's default branch that
   changes the `engine.lock` version is a release: Pet_template_toy tags
   `engine-v<version>`, opens the pin PR `pet-sync/down/engine-v<version>` in
   Pet_template_toy2, and releases to its own games; Pet_template_toy2 releases
   to its games when that PR is merged. Each game is cloned, gets the engine,
   is **validated** (only shared files change; its `game_config.js` pet count
   equals the registry) and **smoke-tested** in a browser, and only then
   pushed. The origin repo of a change then only gets the version bump.

The manual run ("Release engine to games" → Run workflow, Dry run ticked by
default) works as before and may also be started on a work branch.

## Loops and races

- Every sync commit carries trailers `Pet-Sync-Id: <id>` and
  `Pet-Sync-Origin: <repo>@<sha>`. The upstream workflow skips any push with
  such a commit, and any push by the sync bot (`github-actions[bot]`, or the
  names in the Actions variable `PET_SYNC_BOT`). Even without the trailer, a
  synced repo has no difference from its release, so nothing is sent.
- One release at a time per template (`concurrency: sync-engine`), one
  upstream run at a time per repo, one merge at a time per hub.
- No force-push anywhere. A game is never moved to an older engine; a template
  is never pinned to an older release.

## Pause

| Scope | How |
|---|---|
| one repo, fast | Actions variable `PET_SYNC_PAUSED` = `true` in that repo (Settings → Secrets and variables → Actions → Variables). In Pet_template_toy / Pet_template_toy2 this stops releases and auto-merges; in any repo it stops upstream PRs. |
| everything | `"paused": true` at the top of `pet-sync/registry.json` |
| one group | `groups.<group>.paused: true` |
| one repo | `paused: true` on its entry (it is left out of releases and sends nothing upstream) |

Registry flags take effect when the change is on Pet_template_toy's default
branch. Paused games are also left out of manual release runs.

## Conflicts

If an edit does not merge cleanly with a newer engine, the upstream PR is
labelled `pet-sync-conflict` and **contains the conflict markers**, so its
checks fail and it is never merged automatically. Resolve on that branch:
edit the files, keep the raised `engine/VERSION`, run `npm run engine:lock`,
commit, then merge by hand. The health issue lists open conflict PRs.

## Health (daily)

`pet_sync_health.yml` (06:17 UTC, or Run workflow) keeps one open issue
**Pet sync health** in Pet_template_toy up to date: per repo engine version and
whether it equals its release and the newest release, pet count, the upstream
workflow file, failed workflow runs, open/stale/conflict pet-sync PRs, pause
flags, the `ENGINE_SYNC_TOKEN` expiry (`token.expires` in the registry; a
warning 14 days before), and **candidates**: unregistered repos with `engine/`
and `game_config.js` (never connected automatically). It also writes
`status.json` and `history.jsonl` to the branch `pet-sync-status` (never
merged; its writes start no workflow).

## Register a new repo

Actions → **Register pet repo** → Run workflow (repo `owner/name`, group). It
checks the layout (`engine/`, a released `engine/VERSION`, `game_config.js`,
`index.html`) and the pet count, then (Dry run unticked) opens PRs labelled
`pet-sync-review`: the registry (+ `sync_targets.txt`) in Pet_template_toy, the
master's `sync_targets.txt` (dual), and the upstream workflow in the new repo.
Before that, give `ENGINE_SYNC_TOKEN` access to the new repo and add the
secret there. Merge the PRs together.

## Token

Secret `ENGINE_SYNC_TOKEN` in all 5 repos: a fine-grained token on these repos
with Contents, Pull requests and Workflows: Read and write. It is passed to
single git commands as a header and to `gh` as `GH_TOKEN`; never in a URL, git
config, a tested folder or a log. Without it every flow is a dry run. When you
renew it, update the secret in all 5 repos and `token.expires` in the registry.

## Known limitations: index.html is never synced

`index.html` is per-game (protected), so a sync never edits it:

- **A new engine file is not loaded by the games on its own.** If an engine
  release ADDS a file that pages must load with a `<script>` / `<link>` tag,
  add that tag by hand to `index.html` in every connected repo (templates and
  games). Files that the engine loads itself need nothing. The health check
  warns when a group master's `index.html` loads an engine file that a member
  repo's `index.html` does not, and when an `index.html` loads an engine file
  that does not exist.
- **The `?v=` cache-bust tokens do not change.** The tokens on the engine
  tags in `index.html` (e.g. `?v=20261104b`) stay the same after a release,
  so a browser may keep an older cached engine file until its cache expires.
  To force a refresh, change the token by hand in that game's `index.html`.
  The health issue lists each repo's current tokens under Notes.

## Troubleshooting

| Symptom | Look at |
|---|---|
| An engine edit did not arrive | the repo's **Pet sync upstream** run (skipped? paused? trailer?), then the PR in Pet_template_toy and its Engine check |
| PR not merged | **Pet sync auto-merge** run summary: it says why (label, checks, protected files, stale, paused) |
| A game not updated | **Release engine to games** run: one row per game with the phase that failed (prepare / validation / smoke tests / publish) |
| `sync_targets.txt does not match` | add/remove the line in the template's `sync_targets.txt` or the registry entry |
| `pet count ... registry says` | the game's `game_config.js` changed its pet count; fix the game or the registry |
| `refusing to downgrade` | the game has a newer engine than the release; find where it came from |
| health: `differs from its release` | an engine edit in that repo was not sent upstream; re-run its upstream workflow (Run workflow, Dry run unticked) |

Tools and tests (from a template folder): `npm run test:petsync` (rules),
`npm run test:tools` (release + sync scripts on throw-away local repos),
`node tools/petsync.mjs validate`, `node tools/pet_sync_health.mjs`.
