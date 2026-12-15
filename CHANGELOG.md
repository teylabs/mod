# Changelog

All notable changes to `mod` will be documented in this file.

## Unreleased

### Fixed
- The automatic discovery cache's tests no longer fail when they run within a second or two of `composer install`. Apps are unaffected: a scan in the same second as a Composer write still isn't cached, and the next request writes it (#258).

## [0.14.0] - 2026-11-15

### Upgrading
- **Outside production, discovery now writes `bootstrap/cache/mod-discovery.auto.php`.** It is on by default wherever the app environment isn't `production`, including `testing`. Laravel's default `bootstrap/cache/.gitignore` already ignores it. To keep scanning on every request, set `'discovery.auto_cache' => false` in `config/mod.php` or `MOD_DISCOVERY_AUTO_CACHE=false`. Production and any app with a `mod:cache` file behave as before (#243).

### Added
- **Development requests no longer scan for discovery on every boot.** Without a cache file, the first scan is written to `bootstrap/cache/mod-discovery.auto.php`, and later requests reuse it while a fingerprint checked with `stat()` calls alone still matches: the folders below each discovered root, every class discovery loaded with the files of its parents, interfaces and traits, `composer.lock` and Composer's autoload files, and the layout and discovery settings. Adding, removing or editing a provider, command, listener, subscriber, model or module, or running `composer install` or `dump-autoload`, rescans on the next request. A scan that saw a change in the same second, or that couldn't load a class it needed, isn't written. Writes are atomic; a cache that can't be written falls back to scanning and logs one warning. `mod:clear` removes it. On the benchmark tree (200 classes), a warm request's discovery takes about 5 ms instead of about 70 ms. `mod:list` reports `Discovery (automatic cache)` (#243).

## [0.13.0] - 2026-11-13

### Upgrading
- **The experimental maintenance API is removed.** Nothing uses it since tey/kit 0.18 dropped its install lifecycle. Scaffolds, generators, templates, layouts and discovery are unchanged (#241). These public classes are gone:
  - `Tey\Mod\Maintenance\Maintenance`: if you call `Maintenance::apply()`, `resume()` or `diagnose()`, copy generated files yourself or regenerate them with the scaffold or recipe that made them.
  - `Tey\Mod\Maintenance\Checkout`: if you call `Checkout::inspect()`, `installed()`, `artifact()` or `pending()`, there is no replacement. Mod no longer records what a recipe installed.
  - `Tey\Mod\Maintenance\FilePlan`: if you call `FilePlan::between()` or read a plan's entries, there is no replacement.
  - `Tey\Mod\Maintenance\Artifact`: if you build an `Artifact`, keep the paths and bytes in your own code; nothing in Mod accepts them any more.
- The `maintenance` key in `config/mod.php` (`maintenance.completed`) is no longer read. If you published the config, delete the key.
- Mod no longer reads or writes `.mod-maintenance/`. If your app has one, including committed `.mod-maintenance/installed/` records, you can delete it.

## [0.12.6] - 2026-11-03

### Fixed
- **Applying a maintenance plan is about 2–5× faster again, most on large lineages.** Two costs grew with the size of the plan:
  - Every per-file check re-hashed the whole prepared journal, which holds every original and target file. So an apply hashed the journal once per file, and time grew with the square of the file count. The hash is now reused while the journal's stat signature (device, inode, size, mtime, ctime) is unchanged and both its times are before the second the hash was taken, git's racy-clean rule. So an edit in the same second as the hash, one that keeps the size, one that puts the old mtime back, or a file swapped in by rename is hashed again and refused, as before.
  - Inspecting a checkout listed a file's parent directory once per file for the case-alias check. Each inspection now lists each directory once, through its own `DirectoryListings` that ends with it. Every write path, and the freshness check before applying (a new inspection), lists afresh, so an alias that appears after inspection is still refused before anything is written.
  - Measured on a synthetic lineage (400-byte files, 50 per directory): 200 files, install apply 2.9s → 1.2s and upgrade 4.4s → 2.0s; 1,000 files, install 39s → 11s and upgrade 66s → 13s.

## [0.12.5] - 2026-10-29

### Fixed
- **A rolled-back apply leaves no maintenance file behind** (a regression in 0.12.4). The append-only progress log (`journal-<hash>.progress`) outlived a failed or interrupted apply, so a caller that rolls back by restoring the files and removing the journal, as tey/kit does, left the log behind and the checkout differed from before.
  - Closing the claim now removes the log, so it survives only a real process death, the crash it exists for. A resume is still exact without it: files already at their target bytes reconcile.
  - A log whose journal is gone is stale. It's swept on the next prepare and never resumed from.

## [0.12.4] - 2026-10-29

### Fixed
- **Applying a maintenance plan is about 5× faster.** Each file used to run the full checkout inspection twice: the claim check, then again when its completion was recorded. So an apply re-read every declared file about twice per file, and rewrote the whole journal, with fsync, once per file. A 154-file lineage spent about 1–3 minutes in that loop.
  - The full freshness check now runs once before the file loop and again before finalization.
  - Per file, only cheap checks run: the exclusive claim is held, the owner and the journal are unchanged, and the file still matches its planned bytes right before it's written. A drifted file aborts with the journal resumable.
  - Completed files go to an append-only progress log beside the journal (`journal-<hash>.progress`). Each line is fsynced before the next file is written, so a crash resumes exactly, and a torn last line is ignored. The log is removed once the lineage is recorded.
  - Files already at the target bytes are reconciled without being recorded.
  - Measured on two real apps' core lineage (154 files): about 56–99s down to 12–16s wall-clock, and about 37s down to 8s user CPU.

## [0.12.3] - 2026-10-29

### Fixed
- The case-collision refusal names both paths: `Case alias or collision at declared path resources/js/pages/Auth: the checkout already has resources/js/pages/auth.`, so the app knows what to rename (#225).

## [0.12.2] - 2026-10-28

### Fixed
- Committed installed records work in any checkout of the app. A record stores its root as `.` instead of the absolute path of the checkout that wrote it, so a clone, CI or another worktree no longer fails with `Unknown, foreign or mismatched installed artifact.`, and no local path is committed. A record written before 0.12.2 is read anywhere and rewritten on the next update. The app id, lineage and artifact fingerprint still refuse a foreign record (#207).
- The first update in a fresh clone no longer fails with `Maintenance data requires an unlinked regular file.` When `.mod-maintenance/` holds only committed installed records, Mod creates the git-ignored `owner.json` and `lock` itself. A linked `owner.json` is still refused, and unknown content is still reported (#207).

## [0.12.1] - 2026-10-27

### Fixed
- An owned file whose bytes already equal the new target is `unchanged`, not a `conflict`, even when it differs from its recorded original (the host applied the change itself, or took the release's bytes after claiming the file). Nothing is written, the update isn't blocked, and the installed record takes the target, so the original advances. A file that differs from both the original and the target is still a conflict (#216).

## [0.12.0] - 2026-10-26

### Added
- Switch a module off without deleting it: list it in the new `disabled` key of `config/mod.php`. A disabled module's providers, commands, listeners, subscribers, policies, routes (with its scheduled tasks), views, components, page namespace, translations and scaffolds don't load; its migrations still run. `mod:list` marks it `(disabled)`, and `mod:list --json` adds `disabled` and `unknown_disabled`. Changing the list needs no `mod:cache` (#64).
- Retrying a finished update after a newer update of the same lineage is a no-op. The installed record remembers its finished updates, and the result's new `superseded_by` field names the newer update's intent and plan identity (`null` for the latest). The `mod.maintenance.completed` config key caps the history (default 50); a record from before 0.12 starts it on its next update (#213).

## [0.11.1] - 2026-10-26

### Fixed
- Retrying a finished release no longer fails with `Third file value blocks maintenance recovery.` after the new owner rewrites the released file. Recovery skips the bytes of a path the giver has released, and still checks them while the release is unfinished (#211).

## [0.11.0] - 2026-10-25

### Added
- An update can remove or release generated files its target drops. `FilePlan::between()`, `Checkout::inspect()` and `Maintenance::resume()` take `removals`, mapping every dropped path to `delete` or `release`; an edited file is never deleted. Releasing then claiming moves a file between lineages (#201).
- The maintenance guide shows how to move a file when the giver requires the receiver or the moved bytes change, in four ordinary updates (#209).

### Fixed
- Discovery skips classes whose parent, interface or trait is unavailable, reporting the load error instead of stopping production boots without dev dependencies (#202).
- Reusing an intent for a different plan now fails before touching files with `Intent [x] already has a journal for a different plan. Finish or resume it, or use a new intent.`, instead of `Missing prepared file identity.` (#206).

## [0.10.0] - 2026-10-19

### Added
- `Checkout::artifact()` reads back one installed lineage as the verified `Artifact` Mod recorded, to pass as the original when planning an upgrade (#195).
- `Checkout::pending()` lists every unfinished update with its lineage name, saved intent and target artifact identity, so a host can resume it (#198).

## [0.9.1] - 2026-10-19

### Fixed
- Maintenance paths can start with a dot, so lineages can own, claim or reserve as host-owned files like `.env.example` and `.github/workflows/…`. Git metadata (`.git`) and Mod's own `.mod-maintenance` names are still refused (#194).

## [0.9.0] - 2026-10-19

### Added
- Maintenance holds many installed lineages per checkout, one record each under `.mod-maintenance/installed/`. A 0.8 `installed.json` keeps working and migrates on that lineage's next write. `Checkout::installed()` lists every installed lineage (#183).
- A path another installed lineage owns is a conflict (`owned_by:<name>`). While one lineage has an unfinished update, other lineages are refused (`pending:<name>`). Artifacts can declare `requires` (lineage names, at an exact version or `*`; an exact requirement blocks updating that lineage to another version, `required_by:<name>`) and `hostOwned` path prefixes that no other lineage may own, write or claim (`host_owned:<name>`) (#183).
- `Checkout::inspect()` and `Maintenance::resume()` take a reviewed `claim` list: existing files with identical bytes become owned without a write, and differing bytes are a conflict. `Maintenance::diagnose()` reports `claimable` paths (#183).

## [0.8.0] - 2026-10-19

### Added
- Experimental `Tey\Mod\Maintenance` API for keeping generated files up to date: `Artifact`, `Checkout::inspect()` and `Maintenance::diagnose()`, `apply()` and `resume()`. Mod compares each file's original, current and target bytes, replaces only untouched files, runs the host's checks and records the installed version last. Edited files and host-file collisions stop the update before any write. Interrupted updates can be resumed. POSIX checkouts only (#91).

## [0.7.2] - 2026-10-13

### Added
- Scaffold dry runs report existing whole-file members as `unchanged` or `edited` by comparing their bytes with what the current recipe would write; JSON adds optional `state`, and human labels include the state for kept members too (#162).

### Changed
- Scaffold dry runs no longer repeat placeholder warnings for class members, because each member is now rendered by its own generator (#162).

### Fixed
- Parts and insert placeholders reuse a root migration's resolved identity, including its written timestamp, in flat and tree scaffolds and later part runs (#165).
- Scaffold tree roots and parts honour `--force` and `--skip-existing`, preserve kept members and timestamped migration paths, and predict the same existing-file outcomes in human and JSON dry runs (#164).

## [0.7.1] - 2026-10-12

### Added
- Route files and registrars can choose an API prefix at registration or loading time with `apiPrefix:`, preserving `/api` by default; `mod:list` reports the effective prefix per API entry (#159).

## [0.7.0] - 2026-10-12

### Added
- Inline template blocks take a separator, `{{ #sorts sep=", " }}{{ value }}{{ /sorts }}`, which goes between items and never after the last. Line blocks keep their behaviour, and a separator on a line block, an unclosed quote or an unknown option refuses before anything is written (#145).
- A scaffold can own a frontend subtree with `folder('pages', '{name}', as: 'pageFolder')`. Generation lists it without writing a directory; rename moves declared and undeclared contents once, preserves supported imports, maps render literals only for page entries and recovers interrupted subtree moves (#138).
- `mod-survey` reports page-folder patterns and declared or inferred entry stems; `mod-fit` checks proposed entry stems and data-only frontend folder members, including render literals that target non-entries (#139).
- Scaffold member and insert stubs expose the placed group as `{{ group }}` and the layout token's alias (`{{ module }}`, `{{ domain }}` or a custom token), with name transforms and access inside template blocks (#142).
- Layouts, mounted roots and packages can declare Inertia page-entry stems; installation emits literal include globs, helpers keep component identities without render names, and `Mod::pageEntry()` refuses non-entries (#136).
- A scaffold can ask for a list of records with `asks('columns', type: 'records', shape: [...])`: interactive runs prompt per record, non-interactive runs take JSON or the recipe default, and answers are validated against the shape before anything is planned (#132).
- Scaffold stubs support template blocks: `{{ #columns }}…{{ /columns }}` repeats lines for each record, or renders when a boolean is true, and `{{ ^name }}…{{ /name }}` renders when it is false or empty. Tag lines leave nothing behind, block lines take the opening tag's indentation, blocks nest, and regenerating is byte-identical, so output stays Pint- and Prettier-clean (#132).
- `{{ cols.php }}` and `{{ cols.ts }}` or `{{ cols.js }}` print a scaffold list or records answer as a one-line PHP or script literal. The script forms use the app's Prettier `singleQuote` (#132).
- A scaffold member can be optional: `makes('page', when: 'modal')` takes a confirm question, or a closure over the answers. Skipped members are listed under `skipped` with a reason in `--dry-run --json`, inserts and placeholders that name them are skipped, and `mod:rename --scaffold=` treats them as absent. Optional sections inside a file use the same `{{ #name }}…{{ /name }}` blocks over a boolean (#133).
- `nearestPageFile()` finds an app-defined file in a page's own folder or closest ancestor, stopping at its owner's pages root; manual Inertia instructions print each owner's literal glob without changing layout callbacks (#137).
- A `mod-learning-patterns` Boost skill guides agents from an app survey to reviewable layouts and scaffold recipes, with source and history checks, fit-tool guidance and a generator-verified worked example (#61).
- A scaffold recipe can declare a default name with `$scaffold->named('Acme')`. Its command then runs without a name, shows the default in `--help`, and an explicit name still wins (#119).
- The read-only `mod-survey` Boost tool reports app structure, references, recurring file sets, vendor ownership and Git identity within an enforced app-only privacy boundary (#62).
- The read-only `mod-fit` Boost tool checks uninstalled layouts and recipe manifests for ownership, conflicts, path and mechanism variances, outside references and unowned code configuration within the survey's app-only privacy boundary (#63).

### Changed
- Calling `named()` on a scaffold part is refused with guidance to declare the default name on the root scaffold (#126).
- Discovery reuses unchanged inventories across application boots in one PHP process without a cache file, with directory-mtime invalidation, `Mod::flushDiscovery()` and a `discovery.reuse_in_process` opt-out (#148).

### Fixed
- Generating a non-entry page directly or in a scaffold succeeds without a render-name crash or rollback. Its notice says to import it from a page; entry pages keep their render hint (#156).
- Rendering scaffolds into a root other than the running application's ignores classes declared outside the destination. In-app class-collision protection, test path-only checks and `--force` behaviour are unchanged (#149).
- Rerunning a scaffold with Pest or PHPUnit test members checks existing paths without loading test files, preserving collision refusal, `--skip-existing`, `--force` and interactive choices. Non-test artifacts still autoload class identities to detect classes declared elsewhere (#141).
- `mod-survey` and `mod-fit` classify classes from symlinked Composer path-repository packages as vendor-owned by their lexical `vendor/` path, without following the link or reading the file, and report unusable vendor paths as skipped instead of failing (#131).

### Docs
- A Vue-first walkthrough defines an app's page shape using public page entries, folder ownership, optional modal members, tab parts and nearest-folder layouts, with a React variant and a rename including hand-written partials (#140).

## [0.6.1] - 2026-10-11

### Fixed
- Package pages and frontend wiring support symlinked Composer path repositories, preserve installed vendor paths, and report unusable declarations without interrupting boot (#116).
- TypeScript wiring maps both bare aliases and their subpaths, recognizes both on subsequent installs, and includes both in manual instructions (#117).
- Manual Vite and TypeScript instructions print scoped aliases with unescaped slashes (#118).

## [0.6.0] - 2026-10-11

### Upgrading
- **Package scaffolds must declare a vendor.** A package that registers scaffolds with `Mod::scaffold()` or `Mod::scaffolds()` is refused with `vendor_required`. Register them through `Mod::vendor('acme')->scaffold(...)` instead; the command becomes `mod:acme/pages`, and `include()`, layout overrides and `mod:rename --scaffold=` take the full id. Add `command: 'acme:pages'` to keep a package-owned command name. An app's own scaffolds are unchanged.

### Added
- Layouts and mounted roots can declare static asset globs and optional executable entries separately. `mod:install assets` synchronizes Laravel Vite plugin 3 wiring without Inertia; imports, `Vite::asset()` and `@vite` retain Laravel ownership of references and loading (#59).
- Mounted roots can declare root-relative frontend paths, explicit page names, view namespaces and aliases. Pages, views, Vite, TypeScript, Tailwind and the inventory share the compiled ownership record (#57).
- Packages can declare Inertia page namespaces with `Mod::pages()` and preview or apply explicit aliases, TypeScript paths and Tailwind sources with `Mod::wiring()`. Installation includes canonical package globs and preserves custom bootstraps (#93).
- `Mod::stack()` exposes the declared Inertia adapter, TypeScript, page path and Livewire status, matching the JSON inventory. Svelte apps can generate `.svelte` pages (#94).
- Package scaffolds use required vendor ids, reconcile overrides and conflicts, expose provider pins and inventory notices, and may opt into their own command name (#100, #95).
- Plan warnings include stable codes and structured data, including missing placement options and choices (#99).
- Declare module database connections with `Mod::connection()`, select migrations per connection, generate connection-aware migrations, and opt models/factories and seeders into shared connection defaults (#96).
- Register package route directories and `RegistersRoutes` classes with `Mod::routeFiles()` and `Mod::routeRegistrar()`; select and order them through `Mod::routes()` and inspect them in `mod:list` (#92).

### Fixed
- Scaffold member stubs prefer a registered extension-specific key, then a stack-agnostic key; the app’s stub wins in flat recipes and parts (#90).
- Missing placement messages name the running command’s option and the group/name short form (#99).

## [0.5.1] - 2026-10-11

### Fixed
- `mod:install inertia` recognizes wiring an app already has (a custom `resolve` that calls mod's resolver, a `path.resolve(...)` or `fileURLToPath(...)` `@modules` alias, and the Tailwind `@source` line before or after the import) and says "Already wired.". A check it can't confirm says so and shows what to look for, instead of asking for the line again (#97).

## [0.5.0] - 2026-10-11

### Added
- Module `lang/` folders load automatically under the module's namespace, as views do: `__('inventory::messages.saved')`. JSON files work too, apps can override keys in `lang/vendor/{module}`, and `frontend(lang:)` sets a custom path. `mod:list` and the discovery cache include them (#58).
- Module pages work with Inertia's page-existence check (`ensure_pages_exist`) and `assertInertia()`: mod registers each module's page folder with Inertia's page finders. A missing module page still fails (#72).
- `Mod::pageEntry()` gives the root Blade view the real Vite entry for any page, so direct (full-page) loads of module pages work (#73).
- With laravel/mcp installed, `mod:mcp-tool`, `mod:mcp-server`, `mod:mcp-resource` and `mod:mcp-prompt` write laravel/mcp's own output into a module (`modules`) or a domain's application layer (`ddd`), and app-declared file types with those ids use the same generators (#77).
- A guide to persisted class names when moving models: polymorphic `*_type` columns and queued jobs, reviewed before deployment (#75).

### Changed
- The Boost core guideline is one short paragraph; the generator, frontend, rename and host API reference moved into the on-demand `mod-development` skill (#76).
- On an app with a customized Inertia bootstrap, `mod:install inertia` prints the exact resolver and Tailwind lines to add, with the file and where, instead of only asking for manual wiring. It still writes nothing (#74).

### Fixed
- Giving a module to a file type declared without a module token now names the fix (`in: '@module/...'`), and the layouts guide documents the form (#78).

## [0.4.1] - 2026-10-10

### Fixed
- Explicit `mounts()` after `extends()` takes ownership back from inherited exclusions: an equal exclusion is removed, while a broader exclusion keeps every sibling outside the mounted subtree excluded. Child-declared exclusions still apply. Generation, reverse mapping, discovery and `mod:list` agree on the mounted root.
- Absolute Windows drive and UNC paths passed to `excludes()` are recognized as filesystem paths; they were mistaken for namespaces and rejected, including paths with mixed separators.

## [0.4.0] - 2026-10-10

### Added
- `mod:rename` renames or moves a cluster generated by one of your scaffold recipes: `mod:rename Inventory:Widget Inventory:Gadget --scaffold=crud`. It plans every member's new path from the recipe and the layout; parts you grew later are included when you list them (`--part=tab:Stock`).
- PHP references are updated across the app with PHP's own tokenizer: namespaces, class names, imports, `::class`, types, attributes and static calls, plus literal page and view names in `Inertia::render()` and `view()`.
- Frontend references are updated with the app's own installed parsers (Babel for JS/TS, Vue's compiler): page names, `@modules` and `@/` imports, relative imports and Blade view names and component tags. Anything computed, or any file it can't parse, goes on a review checklist with file and line; nothing is installed.
- Route names, URIs, translation and config keys and other strings that mention the old name are listed for review, never changed.
- When a rename changes a model's default table, `--table-migration` (or a prompt) adds a reversible migration that renames the table. Existing migrations and the database are never touched.
- A rename shows its plan and asks before writing (default No; `--yes --no-interaction` skips). The result is staged in git, never committed. It refuses on a dirty tree, an existing destination or a likely member it can't account for.
- A journal restores everything if a rename fails. After an interrupted run, `mod:rename --recover` finishes or rolls back (inspect with `--recover --dry-run --json`) without losing edits made meanwhile.
- `--dry-run --json` shows the full rename plan, and Laravel Boost's `mod-plan` tool can preview it.
- A supported API for packages built on mod: an independent copy of a built-in layout, `place()` and `locate()` on a compiled layout, host-owned discovery, a migration command that accepts Laravel's own migration creator, and a small set of documented generator hooks. A published-API snapshot keeps it stable.

### Fixed
- Generators that use Laravel's native collision handling now create repeated migrations with the next timestamp, as `make:migration` does, instead of overwriting the first.

## [0.3.1] - 2026-10-09

### Fixed
- The `ddd` layout matches laravel-ddd again: controllers, requests and middleware live in `app/Modules/<Domain>/Controllers`, `Requests` and `Middleware`.
- The `ddd` layout declares no frontend folders. `mod:page`, frontend templates and Blade components explain how to opt in with `->frontend()`.
- The `ddd` layout registers no view namespaces: markdown mail and notification views go to the app's `resources/views`, as `make:mail --markdown` does.
- The `ddd` layout has no routes folder; an extended layout can add one.

## [0.3.0] - 2026-10-09

### Added
- Frontend files from templates: a `.stub` whose name ends in another extension becomes a generator (`card.blade.php.stub` → `mod:card`, `filter.vue.stub` → `mod:filter`). File names follow the stack's casing.
- `mod:page` writes a minimal Inertia page for the app's stack (Vue or React, TypeScript when `tsconfig.json` exists) into the module, following the app's `pages/` or `Pages/` casing.
- `mod:install inertia` previews and wires Vue and React apps for module pages: the page resolver shipped in `vendor/`, the `@modules` Vite and TypeScript aliases, and Tailwind sources. Rerunning reports "Already wired."; custom setups get manual instructions.
- Placeholders that link PHP and frontend files: `{{ page }}` (`Inventory::Widget/Index`), `{{ view }}`, `{{ import }}` and `{{ tag }}`. Only known names are replaced, `@{{ }}` escapes, and an ambiguous bare name in Vue or Blade warns with its file and line.
- Frontend files as scaffold members, with stack-specific variants, file questions and anchored inserts.
- `mod:template --from` copies a Vue or Blade file byte for byte and reports which names to turn into placeholders.
- `->frontend(pages:, components:, css:, views:)` relocates a layout's frontend folders. Folders that differ only by case are refused.
- Module view namespaces (`view('inventory::widgets.show')`) and anonymous components (`<x-inventory::widget-card />`), with `mod:view` and `mod:component`. `mod:mail --markdown` and `mod:notification --markdown` write their views in the module.
- `Mod::routes()` loads each module's `routes/web.php`, `api.php` and `console.php` with Laravel's groups, from `bootstrap/app.php` or inside your own route group. `only:`, `except:` and `config('mod.routes.order')` control which modules load and when. Works with `route:cache`.
- Optional `RegistersRoutes` classes for routes in PHP, and `mod:routes` and `mod:route-registrar` to start either. Scaffolds can insert routes with `into: 'routes'`.
- Scaffold members can be `ungrouped: true`, ask their own `group:`, or use `existing: 'keep'` to write a shared file once.
- Modules can carry their own templates (`<module>/stubs/mod/`) and scaffolds (`<module>/Scaffolds/` or `Mod::scaffolds()`). The module wins over the app, and the app over packages.
- `--dry-run --json` on every command that writes files prints a plan of what it would write, without writing or prompting.
- `mod:list --json` adds stack, frontend, views, routes and wiring sections, and where each template and scaffold comes from.
- With Laravel Boost installed, read-only `mod-inventory` and `mod-plan` MCP tools let agents read the inventory and preview generators.

### Changed
- HTTP classes (controllers, requests, middleware, resources) now live under Http/
- Class discovery skips a module's `resources/` and `routes/` folders.

## [0.2.0] - 2026-10-09

### Added
- Generator templates in `stubs/mod/`: anchors, value slots, name and sibling placeholders, package template folders and PHP refinements. App templates take precedence over package templates.
- `mod:template` creates a template from a class, interface, trait, enum, starter or usable file type, or extracts an existing PHP class with `--from` and `--into` without loading it.
- `mod:list` shows the active layout, groups, file types, templates, scaffolds and discovery. `-v` lists discovered classes, `--type` filters a file type and `--json` supplies a machine-readable inventory.
- `mod:autoload` registers missing Composer PSR-4 mappings for layout roots and moved group folders, with `--dry-run`, `--no-dump` and `--namespace`.
- `->path()`, `->extends()` and `->allowsNesting()` for group folders, layout inheritance and nesting.
- Scaffolds generate several file types together: sibling aliases, named stub variants, `include()`, invokable recipe classes, packages, layout overrides and collision choices.
- Scaffold trees with `asks()`, `each()`, `part()`, `inserts()` and `mod:<root>.<part>` commands to grow a cluster. Anchored inserts can register routes; recursive trees remain finite in the registry and cache.
- Laravel Prompts for outcomes that one answer resolves, with actionable options for non-interactive runs.

### Changed
- Layout API names are renamed outright: `root()` → `mounts()`, `kind()` → `generates()`, `relation()` → `relates()`, `exclude()` → `excludes()`, and `typeFolders()` → `path()`.
- `placementOption()` is removed. The token in `path()` names the placement option, anchor and placeholder.
- Public `Kind` → `FileType`, `UnknownKind` → `UnknownFileType`, `inKindRoot()` → `inFileTypeRoot()`, and `discovery.kinds` → `discovery.file_types`. Existing layout customizations must update these names.
- The discovery cache stores template inventory and finite scaffold tree metadata, and checks template fingerprints for stale caches.

### Fixed
- Template body group tokens and name forms follow renamed layout tokens. Explicit `path()` tokens take precedence over names derived from inherited layouts.
- `mod:list` includes factory and policy counts and targets, and identifies package templates overridden by the application.
- Package template folders accept relative paths containing `..`. Conflicting template commands explain how to override or rename the templates.
- `mod:autoload` distinguishes configured mappings from loaded classes and reports Composer failures while retaining the written entries.
- Scaffold replays recognize existing migrations by name across timestamps, so refusal, `--skip-existing` and `--force` use the original migration file.
- Generation avoids false autoload warnings for Composer-covered folders and repeated new-group notices for companion files.
- House factory stubs retain their `$model` value. Migrations can be scaffold members.

## [0.1.1] - 2026-10-08

### Fixed
- Subclasses of the `mod:*` commands can override their methods with Laravel's signatures again. 0.1.0 declared `getStub(): string`, and `configure(): void` where Symfony Console 7 leaves `configure()` untyped, so an override without the return type was a fatal error.
- "Created new <group>" is printed only when the file is written, not when the command then refuses (an unknown policy guard, an invalid observer model, an unknown controller type).
- A nested group's own folders (`Billing/Controllers`) are no longer listed as existing groups when the root also places classes right in the group.

## [0.1.0] - 2026-10-08

The first release.

### Added
- Six built-in layouts, chosen in `config/mod.php`: `laravel` (the default, placing files like `make:*`), `modules`, `features`, `slices`, `type-first` and `ddd`.
- A `mod:<file type>` command for each file type in the layout, built on Laravel's own `make:*` command with the same arguments and options, for every native class generator including tests. Every hyphenated command also works without the dash (`mod:viewmodel`, `mod:valueobject`).
- Placement by option (`--module=Knowledge`), by `--in=Knowledge`, or by the short form `Knowledge:Document`. Optional (`{feature?}`) and nested (`{domain+}`, `Knowledge.Search`) placeholders, and an `ungrouped:` folder for when the group is left out.
- A group value that differs from an existing folder only by case (`knowledge:Note` when `Knowledge` exists) uses that folder and says so. A near miss (`Knowledg`) asks whether you meant an existing group; without interaction it starts the new group. Every new group folder is announced with the existing ones ("Created new module Knowledg (existing: Agents, Knowledge).").
- File types with a fixed name, such as a slice's `Handler`, need no name argument.
- Running a `mod:*` command the layout doesn't have names the built-in layouts that have it and the `->kind()` call that adds it.
- Related files follow the layout: a model's factory, migration, seeder, policy, controller and form requests, and a listener's event. Every file is checked before any is written.
- The `ddd` layout, with laravel-ddd's folders and `mod:dto`, `mod:value-object`, `mod:view-model` and `mod:action`, plus laravel-ddd's command names as aliases (`mod:data`, `mod:data-transfer-object`, `mod:value`).
- Starter stubs for DTOs (`mod:dto`), view models (`mod:view-model`), value objects (`mod:value-object`) and actions (`mod:action`) in any layout with those file types; `modules` and `ddd` have all four, with `mod:data` and `mod:value` as aliases. spatie/laravel-data, spatie/laravel-view-models and lorisleiva/laravel-actions are used when installed. Otherwise DTOs and view models extend a `DataTransferObject` or `ViewModel` base written into the app once, in `bases_path` (default `app/Support`; `src/Domain/Shared` in `ddd`), and never overwritten. Configure a base of your own per file type with `bases`.
- `mod:bases` writes any missing base classes, for example after copying a module into another app.
- Defining a layout, or extending a built-in one, as one chain: `Mod::layout('name')->root(...)->kind(...)->relation(...)`, with suffixes, fixed names, aliases, output labels and renamed placement options. Relations have `<from>-<to>` ids (`model-factory`, `controller-store-request`) and a `mode:` of `generate`, `reference` or `none`.
- `Mod::hasLayout()`, `Mod::layouts()` and `Mod::current()`, which returns the active layout compiled.
- Published stubs (`stubs/mod.<type>.stub`) and configured base classes for any file type.
- Auto-discovery of the providers, Artisan commands, event listeners and event subscribers a layout places, in each file type's folder or, with `kind(discover: 'anywhere', discoverExcept: [...])`, anywhere below the group. A listener Laravel already registers is never registered twice.
- Migration folders a layout places are added to the migrator, so `php artisan migrate` runs them.
- Factories and policies of models the layout places are found without `newFactory()` or `Gate::policy()`. `mod:model -f` still writes `newFactory()`, so a model works without mod.
- A discovery cache, written by `php artisan optimize` (`mod:cache`) and cleared by `optimize:clear` (`mod:clear`). `mod:cache` explains the files it didn't register, and `-v` lists them.
- APIs for packages built on mod: registering stubs and stub variants (`Mod::stubs()`), starters for any file type (`Tey\Mod\Generation\Starters`), swapping a file type's command (`Mod::generators()`), documented hooks for extending the generator commands, supplying discovery candidates (`Mod::discoverUsing()`), and turning the `mod:*` commands off. Classes outside the documented API are marked `@internal`.
- Exceptions that extend `ModException`, including `UnknownKind`, `InvalidName` and `InvalidLayout`.
- A Laravel Boost guideline and `mod-development` skill, so AI agents follow your layout and use the `mod:*` generators.
- Support for PHP 8.3+ and Laravel 12 and 13.
