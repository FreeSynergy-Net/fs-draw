# FreeSynergy Draw

A drawing program, **description only**: it lists drawings and shows one drawing with its shapes, read only for now. This branch replaces the legacy program (engine and own window, still on `main`) when the package is ready; until then the legacy program stays usable.

This repository is a data package (a program that is only a description, CLAUDE.md section 12 of the project): a manifest, forms descriptions, a menu description, texts and packaging. It holds no code and no sample data of its own. The drawings are owned by the module `drawing` ([fs-module-drawing](https://github.com/FreeSynergy-Net/fs-module-drawing)); this description is written against what that module serves on its branch `unreviewed/d1-drawing-kind` (not tagged yet).

- Needs: the module `drawing` 0.0.1 or newer (provider and socket `drawing`; commands `drawing.list`, `drawing.get`; forms `rows@1.0.0`, `single-record@1.2.0`).
- Forms: [forms/draw-list.toml](forms/draw-list.toml) (name, shapes) and [forms/draw-document.toml](forms/draw-document.toml) (name, size, shapes, shape).
- Menu: [menu/draw-menu.toml](menu/draw-menu.toml), the groups File, Edit, View, Object, Shared, Help in the order of the reference menus (information only); an item whose command does not exist yet is listed as `planned` with its proposed command key and stays locked.
- Words: [texts/en.mf2](texts/en.mf2), [texts/de.mf2](texts/de.mf2). Icons: freedesktop names only.
- Opens as `fs-draw` (the generic launcher link to the starter, added by the package builder).
- Sample data: the module's samples (fixed source `drawing.sample`, assumed).
- Open work: [CHECKLIST.md](CHECKLIST.md).

## State

Not run against the host yet, not released (no tag). Nothing can be drawn yet: showing shapes on a canvas needs the canvas component, and editing needs write commands of the module.

Part of [FreeSynergy](https://github.com/FreeSynergy-Net). Written with the help of an AI assistant (Claude).

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option.
