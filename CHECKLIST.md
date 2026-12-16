# Checklist fs-draw

The program is a description over `fs-module-drawing` (rule 12).

- [ ] Component `fs-components-canvas` (pan, zoom, shapes at positions): not built yet, no rev; then name its rev in scaffold.toml (owner: c4, WB-3)
- [ ] Forms/block catalog: register block `canvas` (draws the shapes of a drawing) and check D1 with `fs-starter --sample-data --picture` (owner: c2, forms)
- [ ] fs-blueprint catalog knows the module `drawing` and the capability `drawing` in `schema/capabilities.txt` (owner: c1, c3 row for the keys)
- [ ] Sample data: fixed source id `drawing.sample` in fs-module-drawing, then replace the `[sample]` block here by a `[[sample.set]]` pointing to it
- [ ] fs-module-drawing merged to main (now branch `unreviewed/mb6-core-move-b`, head 84bdb536): then pin its tag in scaffold.toml
- [ ] The program opens as the command `fs-draw`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] D2: editing. Done 16.12.2026 in the description: menu entries (new drawing, remove shape, import and export SVG) and the actions `move` and `resize` -> `drawing.shape.place.set`. The action `create` (frame tool: kind, rule, x1, y1, x2, y2) -> `drawing.shape.add` is in the description; OPEN: the module command takes its own argument names, so the mapping of the two points to the shape geometry is a card for the form binding (c4/c7) or a module-side command word; undo, selection colours (style names from the style layer), and a check against the real canvas block (c7, branch unreviewed/canvas-block-r5).
- [ ] SVG import and export (`fs-format-svg`, AC-2 in the module)
- [x] 2026-12-16 LAST COMMIT of this work: delete the legacy crates and rewrite README.md (no old version is kept usable)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] The window opens on the real host (starter main 0.7.0, forms 0.9.0) with `navigation = "list-detail"` and the list as `grid`; the main place still names the block `canvas`, which the components contract does not have yet (host-error-block-unknown; C4 builds it, the block description is c7's). Put the shapes view back on it when it exists (16.12.2026)
- [ ] The `[[message]]` rows at the end of the forms file copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (CUT-text-objects reader; owner: forms)
- [ ] Blueprint: the capability key `drawing` is missing (fs-kernel-interfaces `data/capabilities.txt`, then the fs-tool-release catalog); until then no generated files (packaging, desktop entry) and no `windows` check job
- [ ] The six tools of the canvas toolbar show the same placeholder file icon (fs-starter with components 0.10.0): the tool icons must come from the icon set, by freedesktop name (fs-icons; a missing icon is a card there)
- [ ] The old program icon (own drawing, MIT, `packaging/net.freesynergy.Draw.png` at tag v0.0.2) goes into the icon set, not back into this repo
- [ ] The drawing list is narrow and its headers are raw sample names (`Person`, `columns`, `state`)
