# Reflection Cookbook

The framework deliberately ships no Harmony or MonoMod. When you need to
read or alter vanilla state, the toolbox is plain `System.Reflection`.

This page collects the patterns the sample mods use, distilled to copy /
paste recipes.

**Before reaching for reflection, check there isn't a public event already.**
The game exposes a lot through its managers — `SelectionManager.OnMove`,
`EnemyManager.OnMove`, `PieceManager.OnTrap`, `GameManager.onStateChanged` and
more. [Example Mods](Example-Mods#game-events-worth-knowing) has the table of
the ones published mods actually use. Reflection is for what's left.

---

## 1. Read a private `[SerializeField]`

The vast majority of game state is inside private fields decorated with
Unity's `[SerializeField]`. Reflection reads them just fine.

```csharp
using System.Reflection;
using Blukulele.CHE;

private static FieldInfo s_pieceField;

private static T GetPrivateField<T>(object obj, string name)
{
    s_pieceField ??= obj.GetType().GetField(
        name, BindingFlags.NonPublic | BindingFlags.Instance);
    return (T)s_pieceField.GetValue(obj);
}

// Usage:
var tile  = ...;  // some TileBehaviour
var piece = GetPrivateField<BasePieceBehaviour>(tile, "m_Piece");
```

Tip: cache the `FieldInfo` per type. Reflection lookups are not free, and
gameplay loops pay the cost otherwise.

---

## 2. Write a private field

Same pattern, with `SetValue`. Useful for "patching" behaviour by changing
the input rather than the function.

```csharp
var f = typeof(TileBehaviour).GetField(
    "m_CanBeLandedOn", BindingFlags.NonPublic | BindingFlags.Instance);
f.SetValue(tile, true);
```

If the field is auto-implemented (`{ get; set; }` shorthand without an
explicit backing field), the actual field is named `<FieldName>k__BackingField`.
Try both names if the obvious one returns null.

---

## 3. Call a private method

```csharp
var m = typeof(GambitCollectionSlide).GetMethod(
    "UpdateUI", BindingFlags.NonPublic | BindingFlags.Instance);
m?.Invoke(slideInstance, null);
```

---

## 4. Subscribe to an event you don't have a public API for

Some events are public; some are not. If the event field is private but
exists, you can `GetField`, fetch the current `Delegate`, combine in your
own handler, and `SetField` it back:

```csharp
var f = typeof(SomeManager).GetField(
    "OnSomethingHappened", BindingFlags.NonPublic | BindingFlags.Instance);
var current = (Action<Foo>)f.GetValue(manager);
Action<Foo> mine = foo => Debug.Log($"{foo}");
f.SetValue(manager, (Action<Foo>)Delegate.Combine(current, mine));
```

Symmetrical `Delegate.Remove` for unsubscription. Always undo what you
hooked in `OnDisable` so toggling your mod off does not leave dangling
listeners.

---

## 5. The MonoBehaviour-as-patch pattern

When you need to react to changes in a private field every frame, attach a
fresh `MonoBehaviour` to the live target and watch the field in
`LateUpdate` / `Update`.

```csharp
using System.Reflection;
using Blukulele.CHE;
using UnityEngine;

public class CollectionPaginationPatch : MonoBehaviour
{
    private GambitCollectionSlide _slide;
    private FieldInfo _indexField;
    private int _lastIndex;

    private void Awake()
    {
        _slide       = GetComponent<GambitCollectionSlide>();
        _indexField  = typeof(GambitCollectionSlide).GetField(
            "m_Index", BindingFlags.NonPublic | BindingFlags.Instance);
    }

    // LateUpdate runs after Unity UI events, so vanilla button-click handlers
    // (which mutate m_Index) have already finished by the time we read it.
    private void LateUpdate()
    {
        var current = (int)_indexField.GetValue(_slide);
        if (current != _lastIndex)
        {
            // Vanilla just changed pages — react however you want.
            // For example: detect a wrap and route it elsewhere.
            _lastIndex = current;
        }
    }
}
```

Attach it from your `OnLoad` after the singleton is up:

```csharp
StartCoroutine(WaitForSlideAndAttach());

private IEnumerator WaitForSlideAndAttach()
{
    while (true)
    {
        var slide = UnityEngine.Object.FindFirstObjectByType<GambitCollectionSlide>();
        if (slide != null && slide.gameObject.GetComponent<CollectionPaginationPatch>() == null)
        {
            slide.gameObject.AddComponent<CollectionPaginationPatch>();
            break;
        }
        yield return null;
    }
}
```

This is the canonical way to "patch" UI behaviour without rewriting the
vanilla method.

The full version of this pattern is in
`sample_mods/GambitApi/src/CollectionPaginationPatch.cs` — including how to
remove cloned children safely in `OnDisable` so the vanilla scene is left
clean.

---

## 6. Wait for a singleton

`OnLoad` runs before most singletons exist. Either guard with
`IsCreated()` everywhere, or wait for them once and cache:

```csharp
private IEnumerator WaitForSingletons()
{
    while (!SingletonMonoBehaviour<GambitLibrary>.IsCreated()
           || !SingletonMonoBehaviour<BoardManager>.IsCreated())
    {
        yield return null;
    }

    // Both ready. Carry on.
}
```

For singletons that initialize themselves with private state, you may also
need to wait for an internal field to populate, not just
`SingletonMonoBehaviour::IsCreated`. `GambitApi/src/GambitApiMod.cs` shows
this — it polls `m_FocusMap` on `GambitLibrary` because `IsCreated` returns
true before `Initialize()` has actually run.

---

## 7. Find a child Transform by name

Useful when the vanilla scene wires UI children together by name rather
than via a public field.

```csharp
var hostTransform = parent.Find("HostName");           // direct child
var deepChild     = parent.transform.Find("A/B/C");    // path
```

`Find` only descends if you give it a path. To do a full recursive search:

```csharp
private static Transform FindRecursive(Transform root, string name)
{
    foreach (Transform child in root)
    {
        if (child.name == name) return child;
        var hit = FindRecursive(child, name);
        if (hit != null) return hit;
    }
    return null;
}
```

---

## 8. Disable visual feedback without removing the component

A surprising number of game visuals are driven by `SpriteRenderer.enabled`
toggling. Find the renderer, flip the flag, restore it later.

```csharp
var sr = (SpriteRenderer)spriteField.GetValue(tile);
if (sr != null) sr.enabled = false;
// later, restore:
if (sr != null) sr.enabled = true;
```

`KamikazeGambit/src/GambitKamikaze.cs` uses this to suppress the "blocked
landing" overlay while the kamikaze gambit is active.

---

## 9. Diagnosing what's actually there

When the obvious approach fails, dump the type at runtime to see what
fields and methods exist:

```csharp
foreach (var f in typeof(SomeType).GetFields(
    BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance))
{
    Debug.Log($"  field {f.FieldType.Name} {f.Name}");
}
foreach (var m in typeof(SomeType).GetMethods(
    BindingFlags.Public | BindingFlags.NonPublic | BindingFlags.Instance))
{
    Debug.Log($"  method {m.ReturnType.Name} {m.Name}({string.Join(",", m.GetParameters().Select(p => p.ParameterType.Name))})");
}
```

Throw this in a temporary `Update` and watch the Player log. Usually beats
guessing field names.

---

## 10. Invoke a vanilla event so your effect composes

If your mod does something the game would normally do — capturing a piece, say
— firing the vanilla event afterwards is what makes other gambits and systems
notice:

```csharp
SelectionManager.Instance.OnCapture.Invoke(attacker, victim, tile);
```

Without it your effect works but silently bypasses everything keyed off
captures. En Passant's Gambit does exactly this; see the case study on
[Example Mods](Example-Mods#3-removing-a-piece-cleanly), which also has the
full recipe for unregistering a destroyed piece from every manager that tracks
it.

---

## 11. Copy a private method you can't call

Sometimes the behaviour you want lives in a private method on a class you have
no handle to. Reflection can call it, but if it's short, the pragmatic move is
to reimplement it in your own class — En Passant's Gambit copies
`PhantomPieceManager`'s disappear routine for exactly this reason, with a
comment saying so.

Reflection is more faithful across game updates; a copy is more readable and
fails loudly instead of silently. Pick per case, and leave a comment either
way.

---

## Performance notes

Reflection is slow per call. Three concrete numbers to keep in mind:

- A cached `FieldInfo.GetValue` is ~30× slower than a direct field read.
  Fine for once-per-event, fine for a few hundred per frame, painful for
  thousands per frame.
- `GetField`/`GetMethod` lookups themselves are *much* slower again.
  Always cache them in a static.
- `Activator.CreateInstance` is fine for one-off setup, awful in tight
  loops.

If a hot path actually needs reflection at scale, use `Delegate.CreateDelegate`
to bake the access into a typed delegate once and call that — about the
same speed as a direct call after the first invocation. Almost no mod
needs this; it's listed for completeness.
