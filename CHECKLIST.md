# Checklist fs-draw

The program is a description over `fs-module-drawing` (rule 12).

- [x] 2026-12-16 Component `fs-components-canvas` (pan, zoom, shapes at positions): not built yet, no rev; then name its rev in scaffold.toml (owner: c4, WB-3) (done: block `canvas` in the components contract since 0.9.1)
- [x] 2026-12-16 Forms/block catalog: register block `canvas` (draws the shapes of a drawing) and check D1 with `fs-starter --sample-data --picture` (owner: c2, forms) (done: forms 0.11.0 draws it)
- [ ] fs-blueprint catalog knows the module `drawing` and the capability `drawing` in `schema/capabilities.txt` (owner: c1, c3 row for the keys)
- [ ] Sample data: fixed source id `drawing.sample` in fs-module-drawing, then replace the `[sample]` block here by a `[[sample.set]]` pointing to it (22.12.: the module side is done, `drawing.sample` exists; left: a fixed source `drawing.sample` in the registry `standard_fixed()` of fs-kernel-forms (owner: forms), then two sets here: source 1 `rows@^1.0.0`, source 2 `single-record@^1.2.0`, both `type = "Drawing"`, `fixed = "drawing.sample"`)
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
- [ ] 21.12. Add [contract] and [ci] blocks to scaffold.toml once the module contract has an id and the CI pin is chosen
- [ ] 21.12. AI mark missing in the list block, cut off in narrow grid · The AI mark is missing in the list block; the grid draws it but cuts it off in a narrow side pane because there is no minimum width
- [ ] 21.12. Before a tag: show once that dragging or drawing a frame writes through the module · Not tried so far.
- [ ] 21.12. Canvas is blank with --sample-data: the sample records hold no shapes · Show the module's sample drawings once card drawing.sample is done.
- [ ] 21.12. Canvas toolbar shows the same file icon for all six tools · Find which: icon names are not resolved, or missing in the icon set (lookup in components versus the fs-icons set)
- [ ] 21.12. Capability key drawing missing · The interfaces list has no drawing key, so there is no generated windows check job and no release caller yet
- [ ] 21.12. D2 actions need a released starter · the D2 actions commit needs a released starter with forms 0.11 and a rebase; shared shortcut names need a card
- [ ] 21.12. Decimal instead of floating point at the edge · While moving, public signatures use decimal values; floating point stays a private detail of geometry maths
- [ ] 21.12. Decimal values in the moved code · Tests move with the code and are adapted to exact values; tests depending on floating-point rounding are dropped and named
- [ ] 21.12. Draw conversion: blueprint, forms description, zero handcode, release
- [ ] 21.12. Draw description README and checklist texts · README canvas sentence, scaffold description, old checklist line about the legacy binary, old icon card for the icon set
- [ ] 21.12. Draw empty-state branch · branch empty-action e1c58d01 waited for the legacy removal and is to be rebased on the new main (started)
- [ ] 21.12. Draw program ctrl+n and delete card · belongs to the shared command set
- [ ] 21.12. Draw program scope: basic functions only (not a vector editor), for themes and icons first; whiteboard and presentation later for office use; classify after installer, vault and texts; cut on paper first (the module is the SVG standard; check which components exist) · User direction 01.12.
- [ ] 21.12. Draw program served but not tried · the draw program 0.0.4 is served, but opening in the starter, editing and Windows were not tried
- [ ] 21.12. Draw repo branch fs-deps-r2 (tag for steps-graph pins) is still used by the steps-graph pins; mark it outdated only after that switch · Border case under the no-own-fork rule.
- [ ] 21.12. Draw repo leftovers: local clone still named whiteboard (remote draw) to rename; local main 13 commits behind origin (fast-forward, fetch with prune); worktree welle-draw prunable; several outdated local branches; the pin-gates branch needs a decision · Clean-up with nothing deleted yet.
- [ ] 21.12. Draw styles test group runs with max-threads=1 · the draw_styles tests need a single thread
- [ ] 21.12. Drawing editor program as description · The drawing editor is a description over the drawing module, shown with the canvas
- [ ] 21.12. Drawing list is narrow and its headers are raw sample names (Person, columns, state)
- [ ] 21.12. Drawing program holds legacy code · The draw program holds its engine, server and window in its repo, which breaks the no-code rule; the engine moves to a lib or module, and the program becomes a description only
- [ ] 21.12. Drawing sync model · single writer per drawing with a compare-and-set token until a sync model is decided (decision needed)
- [ ] 21.12. Drawing type has no entry in the forms catalog · The drawing source type has no entry in the forms file; probe checkout of draw uses an older description and fails with a host error
- [ ] 21.12. Drop the legacy merge and clocks · The legacy merge and document clocks are not moved; live editing goes through a Loro adapter behind a trait when the live-edit slice comes; until then versioned like every object; kept only as a reference for test cases
- [ ] 21.12. Drop the own JSON format · The drawing program's own JSON format is dropped without an import release; SVG import covers old drawings in stage two (decision needed)
- [ ] 21.12. Meet conditions K1 and K2 of the review · The review of fs-draw gave two conditions; the text of the conditions is not in this bundle, so their status is not known here
- [ ] 21.12. Menu schema extends the menu table · The menu schema under menu/*.toml extends the menu table; queued
- [ ] 21.12. Move commits name the source tag · Each move commit names the released tag as its source and the main commit where the core stays unchanged
- [ ] 21.12. Ordering through the rank library · The legacy order scheme is not moved; the rank library handles hand order of items
- [ ] 21.12. Real run of drawing program and whiteboard with probe starter · Shape drawn, moved, resized and removed in both programs
- [ ] 21.12. Sample data: fixed source id drawing.sample in the module, then replace the sample block by a sample set pointing to it
- [ ] 21.12. Split of the draw core into board and drawing parts · The draw core splits: board, page, connector and anchor move to the board module (stage 1 is a card only); the legacy connector must not become a second connector, anchors become a field of the existing board connector
- [ ] 21.12. SVG import and export in the program description · Waits for the module's SVG import in fs-module-drawing.
- [ ] 21.12. Tag annotation default for the tag cut so the tag contract does not define annotation itself · Works with the annotation module.
- [ ] 21.12. Text messages in the forms file copy the texts; delete them when the host reads the text objects · Owner: forms.
- [ ] 21.12. Undo for editing in the drawing program · Not yet done.
- [ ] 21.12. Whiteboard and presentation are two separate programs next to draw, on the same draw module (ADR amendments 0076 and 0087 follow) · Decided 01.12.; the programs must be created. (decision needed)
- [ ] 21.12. Windows: the release caller builds the x86_64 MSI (data kind), and the smoke test must start it there
- [ ] 21.12. Work on branch p1-description · The fs-draw page names the branch p1-description at commit 2a3ed17; the branch is not landed (started)
- [x] 2026-12-22 The contract range of the forms is `drawing@>=0.1.0, <0.2.0`: the module serves contract 0.1.0, so the earlier `<0.1.0` could never match a real service
- [ ] Sample works: the module ships four drawings as data (`crates/fs-drawing-module/data/samples.toml`, source id `drawing.sample`, CC0, house, traffic light, flowchart, logo); the canvas stays blank here until the host's shelf serves a module's own sample set (C5, host 0.3.0); then drop the `[sample]` seed of the forms file

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Converting every program (blueprint and forms, no own code)
- [ ] Convert the draw program to blueprint plus forms, with no own code, as part of the rule for every program.

### Rules and decisions of 27.11. (8a)
- [ ] Work through draw packages D0–D11 from the draw cut note, once the open design decisions are made.
- [ ] Rename the local clone that still says fs-whiteboard, fast-forward main 13 commits behind origin, and classify the old r4 branches and worktree.

### Scaffold and blueprint (2)
- [ ] Update SCHNITT-namenswelle.md and the fs-release legacy data to the program name fs-writers; publish nothing as fs-document before the naming wave lands.
