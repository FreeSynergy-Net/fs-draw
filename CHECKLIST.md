# Checklist: fs-draw

Idea: the drawing editor as a pure description over the module `drawing` (zero code: Forms + manifest + menu + texts + packaging).

These are the open items for this repo (CLAUDE.md section 6). Tick the existing line in the commit that does the work.

- [ ] 14.12. review and land: program as a description over the module `drawing`: manifest, list form (`rows@1.0.0`), document form (`single-record@1.2.0`), menu description, texts de + en, packaging, no code, no sample data of its own
- [ ] 14.12. check the forms against the real block catalog (`grid`, `board-detail`, `single-record@1.2.0`, `rows@1.0.0`) and run `fs-starter --sample-data --picture` on both; names and the `{selected-list}` scope are unverified
- [ ] 14.12. the module `drawing` has no tag yet (branch `unreviewed/d1-drawing-kind`): raise the floor `0.0.1` in scaffold.toml and the contract ranges in forms/ to its first tag
- [ ] 14.12. the blueprint catalog (`fs-tool-release/crates/fs-blueprint/catalog/fs.toml`) lacks the capability `drawing` and the module `drawing`: `fs-blueprint check` is red (`capability-unknown`, `module-unknown`) until both are added
- [ ] 14.12. `[contract] id` in scaffold.toml is a name-derived placeholder (no schema file by design); drop it when the blueprint allows a program without a contract (fs-tool-release card)
- [ ] 14.12. regenerate the generated files with `fs-blueprint` at the pinned release: `.github/workflows/check.yml`, `windows.yml`, `.gitattributes`, `packaging/` (written by hand after fs-recipes; the header hashes are not computed); the local fs-blueprint binary is older than its catalog and could not run `new`
- [ ] 14.12. launcher: confirm the released RPM carries `/usr/bin/fs-draw` as a link to `fs-starter` (generic mechanism of the package builder, see the launcher playbook); legacy `fs-draw` packages carried a real binary
- [ ] 14.12. the fixed sample source `drawing.sample` is assumed: add it to fs-module-drawing (the source id for its `data/samples.toml`), then check that the host accepts `fixed =` for the type `Drawing`; this program keeps no sample copy
- [ ] 14.12. menu: only `drawing.get` and `drawing.list` are served; every other item is `planned` with the proposed key of the command mapping; enable an item when its module command exists (file.*, history.*, edit.*, view.*, element.*, window.new, print.run, app.exit, share.open, store.check-updates, help.*)
- [ ] 14.12. menu: no host reads `menu/draw-menu.toml` yet; agree the menu data schema with fs-kernel-forms (groups, items, variant, state) and add the file to the package layout (role)
- [ ] 14.12. menu: shortcut spelling is lower case `ctrl+n` as in fs-writers; confirm which key is the primary key per platform (ctrl or cmd) with the host
- [ ] 14.12. menu: guide items (`view.guides`), rulers and grid, snap, artboards, isolation mode, effects and colour items of the reference menus are not listed; decide per item whether it is a variant of a command key or a card
- [ ] 14.12. menu: the one fixed shared item (group `shared`, `share.open`) comes from Scaffold and Forms; drop it from this file when the host places it itself
- [ ] 14.12. words: `common.new` is used by name; no shared set exists yet, so the other standard words (Open, Save, Undo, Cut, Copy, Paste, Help ...) are `draw.menu.*` here; move them to `common.*` when the shared set exists
- [ ] 14.12. texts: confirm that the host resolves the form `title`, `text` names from `texts/*.mf2` (the sibling forms carry `[[message]]` entries instead)
- [ ] 14.12. icon cards: the names `view-guides`, `object-group`, `object-ungroup`, `go-top`, `go-bottom`, `window-new`, `zoom-fit-best`, `zoom-original`, `changes-prevent`, `emblem-shared` are freedesktop names; check each exists in our curated sets of fs-icons, a missing one is a card for the icon set
- [ ] 14.12. the program icon `net.freesynergy.Draw`: the legacy PNG was removed from the tree; name it in the manifest and get the picture from fs-icons when the blueprint takes an icon key
- [ ] 14.12. canvas component (`fs-components-canvas`, components repo): the drawing is shown as its fields until the canvas draws shapes (pan, zoom); then place it in forms/draw-document.toml
- [ ] 14.12. editing forms: create, change and delete shapes need write commands of the module `drawing` and the canvas component; later
- [ ] 14.12. the whiteboard (free placement of drawings, notes and cards) is a separate program `fs-whiteboard` over fs-module-board and fs-module-drawing, not a part of this repo
- [ ] 14.12. MB-6 engine move: model, merge, geometry, spatial index, validation and tests of the legacy `fs-draw-core` move to fs-module-drawing (history named in the commit); the legacy code stays on `main` until the new package replaces it, then this branch is merged
- [ ] 14.12. Windows: release caller keeps `windows-targets: "x86_64"` as the sibling data packages; confirm the smoke test starts `fs-draw` there once a package exists
- [ ] 14.12. NOT verified: the window in a real session with the installed package; only the TOML syntax of every file

- [ ] K1 (MB-6): the engine move copies `fs-draw-core` from commit fe521c79 (tag v0.0.2) of the legacy code and names that commit in the commit message; the legacy code stays on history/`v0.0.2` until then (the branch removes 138 `.rs` files of the old engine from `main`; history keeps them)
- [ ] K2 (the old program stays usable until the new one replaces it): NO tag and NO release of fs-draw before fs-module-drawing can edit (slice D2); a release now would replace the v0.0.2 editor by a read-only viewer

Prepared with the help of an AI assistant (Claude).
