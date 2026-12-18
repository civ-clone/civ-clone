# Where the project is, and what is next

Day-to-day work is tracked as issues on
[`web-renderer`](https://github.com/civ-clone/web-renderer/issues), whichever
package a change ends up in, and every push to its `main` deploys to
[civ.one](https://civ.one) with release notes the game shows. This file is the
long view: what the project set out to do and has done, and the larger pieces
still ahead. It replaces the checklist that lived here since the project's
first years; that list is in the git history.

## Done

The architecture the first checklist was working towards is in place:

- **Packages, not a monolith.** The engine is ~600 TypeScript packages, each its
  own repository: `core-*` abstractions and registries, `base-*` concrete
  things and shared mechanisms, `library-*` helpers, `civ1-*` for
  Civilization's own content and rules, `civ2-*` for Civilization II's,
  `simple-*` default implementations. They are published to npm, and the
  renderer takes most of the `civ1-*`, `civ2-*` and `simple-*` ones from GitHub.
  The renderer names sets of them (Civilization and Civilization II, each with
  and without its Enhanced rules), loads a set's packages and the add-ons
  ticked for the game when it starts or loads, and records them in each save.
- **Add-ons.** Plugins a new game can tick under any rules, each a repository
  of several packages that brings its own rules, interface, art and
  Civilopedia entries without the renderer knowing its rules: Religion,
  Culture, Natural Wonders, Promotions, Upgrades and Strategic resources.
- **Civilization II's rules**, offered as a game of their own on any map, with
  the mechanisms it shares with Civilization lifted into `base-*` packages.
- **Rules for everything.** Yields and their modifiers, costs, availability,
  combat, obsolescence, happiness, what happens on every event: all `Rule`s with
  criteria and effects, registered into a game, so any package can change
  another's behaviour. Requirements (what an advance, improvement, unit or
  government needs) are declared data the rules and the Civilopedia both read.
- **Engine apart from renderer.** The engine runs headless (the test suites and
  the AI arena play whole games without a page) and in the browser's Web Worker.
  Clients are of one kind whether a person or a program plays; the page gets
  what its player may see and sends actions back.
- **Saving and loading.** Every entity serialises by declared state; saves
  record the plugins they need, the seats, the id counters and the pending
  effects, and older files keep loading as formats move.
- **Civilization's rules**, with v474.05 of the original as the reference:
  terrain, movement and roads and railroads, cities, worked tiles and
  specialists, happiness, disorder and celebrations, improvements and selling
  them, wonders and their effects, science with the original's costs and
  starting advances, governments with anarchy and their yields, trade rates,
  caravans and trade routes, diplomats, diplomacy with meetings and treaties,
  war and invasions, barbarians and respawning civilizations, goody huts,
  pollution and global warming, fortresses, civil war, the space race, conquest,
  Future Technology, scoring and the Hall of Fame, difficulty levels, all of the
  original's civilizations and leaders plus the world's, each with its colours
  and city names, and Earth at three sizes. Where this game can play differently
  from the original, each difference is an Enhanced rule a new game can tick or
  leave as the original had it.
- **The renderer**: a map drawn from the engine's data with incremental
  patches, on square, isometric and hex grids, with civ.one's own pixel art or
  the originals' when imported, and a 3D map with relief, moving seas,
  sprawling cities and animated units,
  two interfaces (Modern and Classic) described by manifests, each bringing its
  own theme, a city screen, sortable reports, notifications and notices, a
  Civilopedia, Civilization's music and battle sounds, automation for settlers
  and exploration, GoTo, cheats, a game setup with seats and rules, an observer
  mode for watching games, saves kept in the browser, release notes in the
  game, and British English alongside the US base.
- **Verification**: a conformance suite that plays a seeded game and checks the
  state checksums; an AI arena that pits a candidate AI against the baseline
  across many seeds; memory and performance testbeds; and the `civ` tool that
  syncs, typechecks, compiles and publishes engine packages in dependency order.

## Next

The larger pieces, roughly in the order they are likely to come. Each links to
the issue that holds the design and the state.

- **Civilization II, finished, and choosing any plugins.** Its rules play; still
  to come are the rest of its loose ends, and choosing a game's packages one by
  one with their dependencies, so that Civ2 units can play on a Civ1 map
  ([#1007](https://github.com/civ-clone/web-renderer/issues/1007),
  [#1008](https://github.com/civ-clone/web-renderer/issues/1008),
  [#668](https://github.com/civ-clone/web-renderer/issues/668)).
- **Several humans.** Hot-seat in one browser, then network play: a player's
  browser hosting with peers over WebRTC, a lobby with rejoin and saves,
  diplomacy between human players, and a dedicated host
  ([#161](https://github.com/civ-clone/web-renderer/issues/161)–[#165](https://github.com/civ-clone/web-renderer/issues/165)).
  The game setup, the observer and the seat-aware saves were built as the
  ground for this, and play between two browsers is being built, not offered
  yet.
- **Other maps and looks.** Square, isometric and hex maps, royalty-free pixel
  art for each, a hex Earth and the 3D map are in; still to come are themes a
  third party can ship, more tilesets, and the rest of hex Earth
  ([#86](https://github.com/civ-clone/web-renderer/issues/86),
  [#56](https://github.com/civ-clone/web-renderer/issues/56),
  [#167](https://github.com/civ-clone/web-renderer/issues/167),
  [#1555](https://github.com/civ-clone/web-renderer/issues/1555)), and fog of
  war that remembers what each player last saw
  ([#2037](https://github.com/civ-clone/web-renderer/issues/2037)).
- **Better computer players.** The AI is a set of strategies that the arena
  measures; the open work is improvement priorities
  ([#425](https://github.com/civ-clone/web-renderer/issues/425)), nuclear
  weapons ([#399](https://github.com/civ-clone/web-renderer/issues/399)), and
  whatever the arena says next.
- **Engine hygiene.** A turn loop driven by an explicit sequencer rather than a
  chain of events ([#119](https://github.com/civ-clone/web-renderer/issues/119)),
  and CI across
  every package ([#66](https://github.com/civ-clone/web-renderer/issues/66)).
- **Accessibility** across the interface
  ([#364](https://github.com/civ-clone/web-renderer/issues/364)).
