Here is small summary on how `*Flexible`, `*Dynamic`, `*Adaptive`, and `precalculate*` flags are used to build tracks(rows & columns) for a CSS Grid Layout
:
- if track contains gutter, it will always be fixed - that may affect proportions on resize, lock flexibility in border cases, etc. To avoid that, simply create nice layout ;) apply Gestalt principles, common patterns, tight groups, and you will not even notice the problem.
- `*Flexible` ~ means that item, **and containing track** size will adapt to the grid/container re-size (unless track contains gutter)
- `*Dynamic` ~ means that item may re-size in run-time, size given is used only for packing, after that tile, and track size are ruled by `min-content, max-content`, **unless track contains gutter, or flex item** (see above)
- `*Adaptive` ~ means that items size will be used for packing, and after that it will follow track resizes (due to flexible or dynamic sibling)
- tile does not have any of above, means that it will keep its size no matter what.

- `precalculate*` (former `*Auto`) ~ means, that we will try to pre-calculate tile's packing size automatically, so it does not affect run-time behavior, once we pre-calculate it, it's beeing used as any other numeric size.
> By "run-time" we mean here time between one pack to another, you can naturally re-pack in generally speaking run-time, either by calling `.refresh()` or by setting one of `refreshOnMutation`, `refreshOnResize`, `refreshOnAttached` attributes


---

Technically speaking:

- track ∋ gutter ⇒ track size = `packingsize px`
- tile is flex ⇒ tile size = `100%`
- track ∋ flex tile & track ∌ gutter ⇒ track size = `minmax(packingsize px, packingsize fr)`
- tile is fixed (neither flex, dynamic, nor adaptive) ⇒ tile size = `packingsize px`
- ∀ tiles ∈ track, tile is fixed  ⇒ track size = `packingsize px`
- tile is dynamic ⇒ tile size = `min-content`, [still in doubt about: tile min-size = `packingsize px`, as we will get at least min-content from track size]
- track ∋ dynamic tile & track ∌ gutter ⇒ track size = `auto = minmax(min-content, max content)`
- tile is adaptive ⇒ tile size = `100%`, [still in doubt about: tile min-size = `packingsize px`, as we will get at least min-content from track size]

---
### Related issues:
- [#10](https://github.com/Juicy/juicy-tile-grid/issues/10)
- [Juicy/juicy-tile-list#30](https://github.com/Juicy/juicy-tile-list/issues/30)
- [#8](https://github.com/Juicy/juicy-tile-grid/issues/8)
- [#11](https://github.com/Juicy/juicy-tile-grid/issues/11)