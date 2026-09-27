# Publishing Your Mod

How your mod gets into everyone's Gambonanza Mod Manager, and how updates reach
players afterwards with no upload step ever again.

---

## The model, in one paragraph

The registry **never stores your mod's files**. It stores a *pointer*: your
GitHub repository plus the name of a release asset. Players' managers download
that asset straight from *your* releases, verify its checksum, and unpack it
into the game's `Mods/` folder.

Which means:

- **No hosting.** GitHub serves the downloads, free, forever.
- **No upload step for updates.** Publish a new GitHub release and every
  player's manager offers the update within the hour.
- **Auditable by anyone.** The repo *is* the source — a mod without public
  source doesn't get listed.

---

## Step 1 — make the mod

[Your First Mod](Your-First-Mod) → [Your First Gambit](Your-First-Gambit).
Cribbing from a sample or from a published mod ([Example Mods](Example-Mods))
is the fast path and entirely encouraged.

## Step 2 — put it in a public GitHub repo

Source at the top, organised however you like. Add a license (MIT is the house
style). If you started from a sample, you're already done.

## Step 3 — publish a GitHub release

Zip your **built** mod folder so the archive contains one folder with
`mod.json` and the DLL inside:

```
MyCoolMod.zip
└── MyCoolMod/
    ├── mod.json
    └── MyCoolMod.dll
```

A flat zip with `mod.json` at the root works too, as does a bare `.dll` if you
fill in the `manifest` block in your registry entry — but the layout above is
the convention.

On GitHub: **Releases → Draft a new release**, tag it (`v1.0.0`), attach the
zip, publish. That is the entire "upload".

> A GitHub Action in your own repo can build and attach the zip on every tag —
> copy `.github/workflows/release.yml` from any sample mod repo.

## Step 4 — submit to the registry

Two routes, pick either:

**From a browser (fastest).** Publish tab → *Open submission on GitHub*, or the
[issue form](https://github.com/bentrd/GambonanzaMods/issues/new?template=mod-submission.yml)
directly. A valid submission is listed in everyone's manager **within the
hour**, marked **unreviewed** — players are told nobody has read the code yet
and are pointed at your source.

**From the mod manager.** Publish tab → Sign in with GitHub → pick your repo
and release asset → Submit. The manager forks, commits and opens a registry
pull request for you. Listed once merged.

Either way a maintainer then reviews the source — mostly a sanity read plus a
check that the release asset matches it. A passing review adds the entry to
`registry/mods/`, closes the issue, and swaps the badge to **reviewed**; the
next index refresh records your asset's SHA-256, which players' installs are
verified against from then on.

## Step 5 — updates

Publish a new GitHub release with the same asset name (or matching your glob,
e.g. `MyCoolMod-*.zip`). Nothing else. The refresh picks it up and players get
an Update button.

**Keep real release notes.** The manager shows your release body as the
changelog. "fixed stuff" helps nobody.

---

## The registry entry

Full field list: [`registry/schema.json`](https://github.com/bentrd/GambonanzaMods/blob/main/registry/schema.json).
The minimum:

```json
{
  "id": "my-cool-mod",
  "name": "My Cool Mod",
  "author": "you",
  "summary": "Makes the queen breathe fire on Tuesdays.",
  "repo": "you/my-cool-mod",
  "asset": "MyCoolMod.zip",
  "folder": "MyCoolMod",
  "tags": ["gameplay"]
}
```

Worth filling in beyond the minimum:

| Field | Why |
| ----- | --- |
| `description` | The detail panel. A few sentences on what it actually does and any surprising interaction. |
| `dependencies` | Registry ids of mods yours needs (`gambit-api`, `point-a-mngr`). The manager installs them first, automatically. |
| `tags` | Up to 5 of: `gameplay`, `gambits`, `strains`, `quality-of-life`, `ui`, `visual`, `audio`, `cheats`, `library`, `tools`. |
| `gambits` | **If your mod adds gambits, fill this in.** See below. |
| `strains` | **If your mod adds strains, fill this in.** See below. |
| `frameworkVersion` | e.g. `>=1.2.0`, if you use something recent. |
| `icon` | Square PNG on GitHub, ≤ 256×256. |

Validate locally before submitting:

```bash
node tools/registry/validate.mjs
```

### Gambit cards

If your mod adds gambits, the `gambits` array makes the manager render them as
real in-game-style cards on your mod's page — name, description with its markup
intact, rarity colour, price, sprite. It is the single highest-leverage thing
you can do for your listing.

```json
"gambits": [
  {
    "id": "en-passant",
    "name": "En Passant's Gambit",
    "rarity": "epic",
    "price": 8,
    "description": "You can capture the last enemy piece to move by moving a piece over its original tile.",
    "sprite": "https://raw.githubusercontent.com/Agent15/Gambit_PWR_PACK/main/sample_mods/EnPassantsGambit/EnPassant.png"
  }
]
```

Mirror exactly what you passed to `GambitBuilder`. Two constraints:

- `rarity` is lowercased: `common`, `rare`, `epic`, `legendary`.
- `sprite` **must** be a `raw.githubusercontent.com` URL — the only image host
  the manager's content policy allows. Point it at the same PNG your mod ships.

### Strain lists

If your mod adds strains through [StrainApi](Your-First-Strain), the `strains`
array makes the manager list them on your mod's page - and on the page of any
modpack that includes it - the way the game shows its own: a name and its rule,
in the strain purple. Tag the entry `strains` too, so players browsing for
strains find it.

```json
"strains": [
  {
    "id": "taxman",
    "name": "Taxman",
    "description": "Every game costs <color=*>$1</color> to start."
  }
]
```

Mirror what you passed to `StrainBuilder`: `name` is required, `id` (what
`strain on <id>` takes) and `description` (markup and all) are optional. No
sprite - strains have no art.

---

## The rules

- Public source in the linked repo, always.
- No network calls, no telemetry, no file access outside the game folder.
- The release asset must be built from the repo's source.
- `id` and `folder` are **permanent** once merged — players' installs key off
  them.

Entries that stop meeting these get removed. A removed entry stops installing;
nothing already on players' disks is touched.

---

## Reviewed vs unreviewed

Both are listed. The difference is what the badge tells players:

- **Unreviewed** — listed automatically within the hour of a valid submission,
  so you never wait on a queue. The manager says nobody has read the code and
  links your source.
- **Reviewed** — a maintainer read it. The registry records the asset's
  SHA-256, and managers refuse a download whose hash doesn't match.

Ship first, get reviewed after. That's the intent.

---

## Download counts

Every listing shows a lifetime download count and a popularity badge (hot /
popular / growing, relative to the rest of the registry). The numbers come
straight from GitHub's per-asset counters, recorded into the index each
refresh. **There is no analytics service and no tracking anywhere** — the
number the manager shows is the one on your own Releases page.

---

## Publishing a modpack

A modpack is somebody's whole setup: a name, a blurb, the ids of up to 24 mods
and up to 8 texture packs in precedence order. It contains **no code** —
installing one installs each member through the same checksum-verified path as
installing it alone, dependencies included.

One click from **My modpacks → Share**. The form ships what you actually have
installed, in the versions you have, plus the packs you're wearing. Signed in,
it opens a pull request; signed out, it pre-fills an issue. Either way it is
listed on the next index refresh with no wait for review — safe precisely
because a pack is metadata that can only point at things already in the
registry.

Two things get left out, with a note saying so: mods you installed by hand
rather than from the registry, and texture packs that only exist on your disk.
Publish those first and they come along next time.

A pack **may** contain unreviewed mods — people share what they really play.
It gets a warning triangle everywhere it appears, and the manager names those
mods before installing anything.

## Publishing a texture pack

Same model, from the **Texture packs** tab → *Share a pack*. See
[Your First Texture Pack](Your-First-Texture-Pack).

---

## Reference

- [`docs/MOD_PUBLISHING.md`](https://github.com/bentrd/GambonanzaMods/blob/main/docs/MOD_PUBLISHING.md) — the canonical version of this page.
- [`registry/schema.json`](https://github.com/bentrd/GambonanzaMods/blob/main/registry/schema.json) — every mod field.
- [`registry/modpack-schema.json`](https://github.com/bentrd/GambonanzaMods/blob/main/registry/modpack-schema.json) — modpack format.
