# Checklist fs-draw

The program is a description over `fs-module-drawing` (rule 12). The legacy crates in `crates/` stay usable until the new package replaces them.

- [ ] Component `fs-components-canvas` (pan, zoom, shapes at positions): not built yet, no rev; then name its rev in scaffold.toml (owner: c4, WB-3)
- [ ] Forms/block catalog: register block `canvas` (draws the shapes of a drawing) and check D1 with `fs-starter --sample-data --picture` (owner: c2, forms)
- [ ] fs-blueprint catalog knows the module `drawing` and the capability `drawing` in `schema/capabilities.txt` (owner: c1, c3 row for the keys)
- [ ] Sample data: fixed source id `drawing.sample` in fs-module-drawing, then replace the `[sample]` block here by a `[[sample.set]]` pointing to it
- [ ] fs-module-drawing merged to main (now branch `unreviewed/mb6-core-move-b`, head 84bdb536): then pin its tag in scaffold.toml
- [ ] The program opens as the command `fs-draw`: the starter must start `fs-forms-run` with this blueprint (owner: forms); until then the legacy binary of this name is the window
- [ ] D2: editing. Done 16.12.2026 in the description: menu entries (new drawing, remove shape, import and export SVG) and the actions `move` and `resize` -> `drawing.shape.place.set`. The action `create` (frame tool: kind, rule, x1, y1, x2, y2) -> `drawing.shape.add` is in the description; OPEN: the module command takes its own argument names, so the mapping of the two points to the shape geometry is a card for the form binding (c4/c7) or a module-side command word; undo, selection colours (style names from the style layer), and a check against the real canvas block (c7, branch unreviewed/canvas-block-r5).
- [ ] SVG import and export (`fs-format-svg`, AC-2 in the module)
- [ ] LAST COMMIT of this work: delete the legacy crates (`crates/`, `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `scripts/`), only after fs-module-drawing holds the moved engine (MB-6 stage 2), the canvas component exists (WB-3) and c6's drop list (`c6/mb6/DROPPED.md`) is accepted; then rewrite README.md (it still describes the legacy window)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] The window opens on the real host (starter main 0.7.0, forms 0.9.0) with `navigation = "list-detail"` and the list as `grid`; the main place still names the block `canvas`, which the components contract does not have yet (host-error-block-unknown; C4 builds it, the block description is c7's). Put the shapes view back on it when it exists (16.12.2026)
- [ ] The `[[message]]` rows at the end of the forms file copy texts/*.mf2 so the window shows words, not keys (16.12.2026); delete them when the host reads the text objects of `texts/` (CUT-text-objects reader; owner: forms)
