# Using the Mod Manager

The **Gambonanza Mod Manager** is a desktop app for macOS, Windows and Linux
that does everything the old `./build.sh` path did, with buttons — plus a lot
the script never did.

**[Download it here.](https://bentrd.github.io/GambonanzaMods/)**

You do not need it to write mods (see [Setting Up](Setting-Up)), but almost
everyone playing with mods uses it, and mod authors should keep it around: it
is how your players will experience your mod.

---

## First run

1. Open the app. It looks for your Gambonanza install; if auto-detection
   fails, point it at the folder yourself.
2. Press **Patch my game**. The manager takes a byte-exact backup of
   `Assembly-CSharp.dll`, runs the patcher, installs the framework DLLs, and
   verifies the result.
3. Press **Play**.

That is the whole setup. Nothing else on your machine is touched — no .NET
SDK, no git, no terminal.

> **Getting back to vanilla:** Settings → **Restore original game files** puts
> the backup back, byte for byte. There is no uninstall ritual beyond that.
> A Steam "verify integrity" also reverts the patch (and the manager notices
> and offers to re-patch).

---

## The tabs

| Tab | What it is for |
| --- | --- |
| **Set up** | Patch state, the **Play** button, backups, and the activity log. |
| **Browse mods** | The community registry. Every mod, its download count, its source repo, and an Install button. |
| **My modpacks** | Named setups you switch between. See below. |
| **Texture packs** | Make and wear re-skins. See [Your First Texture Pack](Your-First-Texture-Pack). |
| **Updates** | Everything out of date — the game, the framework, your mods, the app itself — in one list. |
| **Publish** | Sign in with GitHub and submit your own mod to the registry. See [Publishing Your Mod](Publishing-Your-Mod). |
| **Settings** | Install path, update cadence, restore, log file. |

---

## Reviewed vs unreviewed

Every listing carries one of two badges, and the difference matters:

- **Reviewed** — a maintainer has read the source and checked that the release
  asset matches it. The registry records the asset's SHA-256, and your manager
  refuses to unpack a download whose hash doesn't match.
- **Unreviewed** — the mod was submitted through the issue form and is listed
  automatically, within the hour, so authors don't wait on a queue. Nobody has
  read the code yet. The manager says so, and links you at the source.

Unreviewed is not "bad" — it is "new". But the source link is right there, and
mods are plain .NET DLLs running with the game's full permissions, so if you
don't recognise the author, skim the repo first.

---

## Modpacks

A **modpack is your whole setup**: the mods it loads, in the versions you have,
plus the texture packs it wears. Exactly one is active at a time.

The trick that makes it dependable: the active modpack's mods simply **are**
the game's `Mods/` folder. Inactive ones park theirs in the manager's own data
directory. There is no sync step and therefore no "the launcher forgot to sync"
failure mode — launching straight from Steam loads whatever is active.

Useful things this buys you:

- **Keep a clean setup and a chaotic one.** Switch between them in a click.
- **Try a stranger's loadout without disturbing yours.** Installing someone's
  published modpack builds it as its own new modpack and switches to it.
- **Share your setup in one click.** The **Share** button on a modpack
  publishes what you actually have. It is metadata only — the registry stores
  the ids of the mods and packs, never a binary, and each part comes down from
  its own author's release.
- **A modpack containing unreviewed mods says so**, with a warning triangle
  everywhere it appears, and names them before installing.

> **Mod authors:** make yourself a **Dev** modpack. Your test builds then live
> in an isolated setup, and your normal play setup stays clean. See
> [Setting Up](Setting-Up).

---

## Texture packs, briefly

Several can be worn at once, in an order you control, and where two of them
change the same sprite or the same line, the higher one wins. Nothing in your
install is rewritten — the framework applies the pack while the game runs — so
a Steam update can't wipe it and turning it off is instant.

Full walkthrough: [Your First Texture Pack](Your-First-Texture-Pack).

---

## Updates

The manager checks periodically and collects everything into the **Updates**
tab: a new game build, a new framework release, new versions of your installed
mods, and new versions of the app. Each has a button, and the framework and
manager entries show the relevant changelog section so you know what changed
before you click.

Mod updates appear because the author published a new GitHub release — there is
no upload step anywhere in the chain.

---

## Things worth knowing

- **Achievements pause while any mod is enabled.** Some mods make rare
  achievements trivial, so the framework stops unlocking them (and stops stat
  progress toward them) whenever at least one mod is on. Disable everything and
  it behaves exactly as vanilla. `achievements on` in the console lifts the
  pause for the current session — see [Console Commands](Console-Commands).
- **Mods you dropped in by hand still show up**, listed as installed by hand
  rather than from the registry. That's the escape hatch for local builds and
  for a friend's zip.
- **Every download is checksum-verified and pinned** to the repo named in the
  mod's registry entry, over HTTPS to GitHub only. Archives that try to write
  outside their folder are refused.
- **No analytics anywhere.** The download counts you see on listings come from
  GitHub's own release API.

---

Next: [Console Commands](Console-Commands), or start building with
[Setting Up](Setting-Up).
