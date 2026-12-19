# Checklist fs-draw

The program is a description over `fs-module-drawing` (rule 12).

- [x] 2026-12-16 Component `fs-components-canvas` (pan, zoom, shapes at positions): not built yet, no rev; then name its rev in scaffold.toml (owner: c4, WB-3) (done: block `canvas` in the components contract since 0.9.1)
- [x] 2026-12-16 Forms/block catalog: register block `canvas` (draws the shapes of a drawing) and check D1 with `fs-starter --sample-data --picture` (owner: c2, forms) (done: forms 0.11.0 draws it)
- [ ] fs-blueprint catalog knows the module `drawing` and the capability `drawing` in `schema/capabilities.txt` (owner: c1, c3 row for the keys)
- [ ] Sample data: fixed source id `drawing.sample` in fs-module-drawing, then replace the `[sample]` block here by a `[[sample.set]]` pointing to it
- [x] 2026-12-16 fs-module-drawing merged to main (now branch `unreviewed/mb6-core-move-b`, head 84bdb536): then pin its tag in scaffold.toml (done: tag v0.0.2, pinned in scaffold.toml)
- [ ] The program opens as the command `fs-draw`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] D2: editing. Done 16.12.2026 in the description: menu entries (new drawing, remove shape, import and export SVG) and the actions `move` and `resize` -> `drawing.shape.place.set`. The action `create` (frame tool: kind, rule, x1, y1, x2, y2) -> `drawing.shape.frame` is in the description (the module reads the two points per kind); OPEN: the host binding (SlotCommands, c2) and the reading side (CanvasFormBinding, c4); undo, selection colours (style names from the style layer), and a check against the real canvas block (c7, branch unreviewed/canvas-block-r5).
- [ ] SVG import and export (`fs-format-svg`, AC-2 in the module)
- [x] 2026-12-16 LAST COMMIT of this work: delete the legacy crates and rewrite README.md (no old version is kept usable)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contract has an id and the CI pin is chosen
- [x] 2026-12-16 The window opens on the real host (starter main 0.7.0, forms 0.9.0) with `navigation = "list-detail"` and the list as `grid`; the main place still names the block `canvas`, which the components contract does not have yet (host-error-block-unknown; C4 builds it, the block description is c7's). Put the shapes view back on it when it exists (16.12.2026) (done: opens and stays with a starter on forms 0.11.0, released fs-starter 0.10.0)
- [ ] The `[[message]]` rows at the end of the forms file copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (CUT-text-objects reader; owner: forms)
- [ ] Blueprint: the capability key `drawing` is missing (fs-kernel-interfaces `data/capabilities.txt`, then the fs-tool-release catalog); until then no generated files (packaging, desktop entry) and no `windows` check job
- [ ] The six tools of the canvas toolbar show the same placeholder file icon (fs-starter with components 0.10.0): the tool icons must come from the icon set, by freedesktop name (fs-icons; a missing icon is a card there)
- [ ] The old program icon (own drawing, MIT, `packaging/net.freesynergy.Draw.png` at tag v0.0.2) goes into the icon set, not back into this repo
- [ ] The drawing list is narrow and its headers are raw sample names (`Person`, `columns`, `state`)
- [ ] ctrl+n and delete belong to the shared command set, not to this program's description
- [ ] The side list is too narrow for a grid (headers cut to `Per...`, `col...`, third column cut off): a minimum width of the side pane, or a `list` block that draws the AI mark (it is locked with `mark-not-drawn` today) (owner: fs-components / forms)
- [ ] The canvas is blank with `--sample-data`: the sample records hold no shapes; show the module's sample drawings (card `drawing.sample`)
- [ ] Before a tag: show once that dragging or drawing a frame writes through the module (not tried so far)

- [ ] 19.12. Released as 0.0.4 and served, working version, NOT tried (`dnf install fs-draw`): opening in the starter, editing and Windows were never run by hand. The tag v0.0.3 stays untouched with a red release run (tool catalog lacked the capability `drawing`); 0.0.4 is the first served version.
