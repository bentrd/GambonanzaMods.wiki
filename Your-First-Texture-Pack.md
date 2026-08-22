# Your First Texture Pack

A **texture pack** is art and wording layered over Gambonanza: replacement
images for any sprite the game ships, and replacement text for any of its 1229
strings, in any of its 11 languages.

It contains **no code**. You need no compiler, no .NET, no terminal — just the
[mod manager](Using-the-Mod-Manager) and something to draw with.

Nothing in your game install is rewritten. The framework applies the pack while
the game runs, which means a Steam update can't wipe it, turning it off is
instant, and there is no backup to restore.

---

## 1. Make a pack

Manager → **Texture packs** → new pack. Give it a name.

The catalogue inside is everything the game ships: all ~200 gambit icons, both
piece sets, every boss, the tiles, the title art — searchable and categorised,
each with its original PNG one click away.

> Want to browse the art before installing anything? The same catalogue is
> online at [bentrd.github.io/GambonanzaAssets](https://bentrd.github.io/GambonanzaAssets/).

## 2. Replace a sprite

1. Find a sprite. Search by name, or scroll its category.
2. **Download the original PNG.** Always start from it — it is exactly the
   size the game expects.
3. Paint over it in anything (Aseprite, Piskel, GIMP, Photoshop). Keep the
   canvas size identical and keep the transparency.
4. Drop the edited PNG back onto that sprite in the manager.

Size rules, in order of how often they bite:

- **Same pixel dimensions as the original.** The sprite is a fixed rectangle
  carved out of a shared sheet; a differently-sized image cannot land in it.
- **Keep the alpha channel.** Flattening transparency onto white gives you a
  white box on the board.
- **8-bit RGBA PNG, not interlaced.** What every editor exports by default.

## 3. Reword something

Same tab, the strings side. All 1229 lines, in all 11 languages the game
ships. Search for the text you want to change, type the replacement.

You are overriding one language at a time, so a pack that only edits English
leaves the other ten alone — which is usually what you want.

## 4. Wear it

Press **Wear**. Launch the game. That's the whole install.

To check what actually landed, open the console (<kbd>`</kbd> or
<kbd>F10</kbd>):

```
texturepack          the active pack and what it replaced
texturepack list     every override in it
texturepack reapply  re-apply right now, no restart
```

`reapply` is the dev loop: edit in the manager, `reapply`, look, repeat.

## 5. Wear several at once

You can wear more than one pack, in an order you control. Worn packs move to
the front of the shelf with a "worn 1st / 2nd" badge and a pair of ▲▼ arrows.
**Where two packs change the same sprite or the same line, the higher one
wins** — everything else from both still applies.

This is a real merge, not a stack of sheets: the manager resolves one winner
per sprite and per string across your whole stack, then composites those onto
the pristine sheet once. Two packs that each change one icon on the same
512×512 sheet both survive.

---

## How it works, in one paragraph

The game doesn't draw sprites from files — it draws them from **sheets**. One
512×512 texture holds all 210 gambit icons. So "replace the Warlock icon" is
really "rewrite a 512×512 texture, changing 21×27 pixels and leaving the other
261,577 exactly as they were." The manager does that compositing, from the
pristine original plus every override that lands on that sheet, every time you
edit. The game only ever loads a whole finished sheet. That is why removing an
override actually removes it, and why nothing accumulates.

Full technical write-up:
[`docs/TEXTURE_PACKS.md`](https://github.com/bentrd/GambonanzaMods/blob/main/docs/TEXTURE_PACKS.md).

---

## Packs and mods together

- **Mods always win.** A mod that ships its own art loads before texture packs
  are applied, so a re-skin can never break a mod's UI.
- **A modpack remembers the packs it wears**, and their order. Switching
  modpacks switches the whole look along with the mods.

---

## Sharing and publishing

A pack is a **zip you can hand to anyone** — Export in the manager, and they
Import it. Your source art stays human-readable inside it (`images/`), so
whoever opens it finds your PNGs rather than a wall of atlases.

To publish it to the registry so it appears in everyone's manager, use the
**Share a pack** button. Same model as mods: the registry stores a pointer,
GitHub stores the file, and updates ship when you publish a new release.

Details: [Publishing Your Mod](Publishing-Your-Mod).

---

## Common problems

| Symptom | Cause |
| ------- | ----- |
| Sprite unchanged in game | The pack isn't worn, or another worn pack sits higher and overrides the same sprite. Check `texturepack list`. |
| White or black box where art should be | Alpha channel was flattened on export. |
| Art in the wrong place / clipped | The replacement PNG isn't the original's exact pixel size. |
| Colours slightly off | Exported as 16-bit or with a colour profile. Export plain 8-bit RGBA. |
| Text change didn't appear | You edited a different language than the one the game is running in. |
