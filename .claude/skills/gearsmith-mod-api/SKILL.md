---
name: gearsmith-mod-api
description: The GEARSMITH mod API, the manifest (gearsmith_mod.json, api_version 3) and the sandboxed script language (.sgd, Mod API 4). It covers what a mod can add (weapon lines with their moves and move upgrades, gear, runes, characters and skins, monsters, rune schools, rooms, challenge maps, strings in eleven languages), which hook each script part must have, the limits the game enforces, and how to load, test and debug a mod in the shipped game. Read it before writing or changing any manifest entry or .sgd script, and whenever a mod shows "unavailable" or an orange problem line on the game's Mods page.
---

# GEARSMITH mod API

Everything here is checked against the shipped game. When this file and the
game disagree, the game wins: the Mods page lists every problem it finds in
orange under the mod's description. Fix those lines first.

Reference files in this repo:

- `docs/api-reference.en.md` (and `.zh.md`): every function the sandbox
  gives a script, and every hook each script part can have. Generated from
  the game; do not edit by hand.
- `docs/api-changelog.en.md` (and `.zh.md`): which game version first had
  each function. Players on an older build cannot call newer ones.
- `sdk/*.sgd`: the same hooks as stubs (`gearsmith_move.sgd`,
  `gearsmith_monster.sgd`, `gearsmith_character.sgd`, `gearsmith_school.sgd`,
  `gearsmith_upgrade.sgd`) and the API object (`gearsmith_api.sgd`).
  `sdk/gearsmith_api.json` is the machine-readable form.
- `schemas/gearsmith_mod.schema.json`: editor completion for the API 1/2
  parts of the manifest (items, runes, rooms, challenges). The API 3
  sections below are not in the schema yet; copy them from the examples.
- `mods/monkey-king/`: the full official example (weapon line, three move
  upgrade lines, hero skin, monster, school, rooms, challenge, 11 languages).
- `mods/sandbox-bolt/`: the smallest script mod (one charged bolt) and a
  two-map challenge with breakable and burnable props.

Start every new mod by copying the example closest to it, then change the
`id` before anything else.

## The folder

```
your-mod/
  gearsmith_mod.json      manifest (required)
  strings.csv             display text, one row per key, one column per language
  scripts/*.sgd           sandboxed scripts
  assets/                 PNG sprites and icons, WAV sounds
  assets/covers/x.png     cover, at most 960 x 540, under 512 KiB
  reference/              design notes and reference art (repo only, see below)
```

`reference/` is for this repo and for people reading the mod. Keep it out of
the folder you put into the game or upload; the game ignores files the
manifest does not name, but the upload stays smaller and cleaner.

## Manifest top level

| field | rule |
| --- | --- |
| `api_version` | `3` |
| `id` | globally unique, lower case, `author.mod_name`. Two mods with the same id are both refused ("duplicate id"), so never ship a copy of someone's mod under their id. |
| `name`, `name_en`, `name_zh`, `name_<lang>` | one line each |
| `description`, `description_en`, `description_zh`, ... | shown on the Mods page |
| `version` | three numbers, `1.0.0`. Raise it on every release; co-op compares it. |
| `author` | your name |
| `logo` | PNG, 8 to 64 px a side, under 256 KiB |
| `cover` | PNG under `assets/covers/`, up to 960 x 540, under 512 KiB |
| `dependencies` | other mod ids this one needs, usually `[]` |
| `content` | the sections below |

Inside `content`, an id is local to your mod. Refer to your own content with
`@id` (`"@ruyi_staff"`), to the base game's with its plain id (`"iron_blade"`,
`"fire"`), and to another mod's with `package.id:local_id`. At runtime your
content is renamed to `package:local`, so never hard-code the full name in a
script; ask the API (`api.move_id(slot)` and friends).

## Content sections

### `strings`
`"strings": "strings.csv"`. First column `keys`, then `zh,en,ja,zh_TW,ko,ru,de,fr,es,pt_BR`.
Keys are upper case and include the mod id (see the monkey-king file for the
naming the game generates). Every text a player sees needs a row; missing
languages fall back to English.

### `items` (gear)
Each item inherits a base-game item: `"base": "iron_blade"`. Change it with
`stat_scale` (`damage`, `attack_speed`, `reach`, ...), give it `icon`
(16 x 16 PNG), `held` (the sprite in the hero's hand), `kind` (`"@your_line"`
to make it a weapon of your weapon line), `codex` unlock (exactly one of
`{"start": true}`, `{"boss": 0-4}`, `{"tier": n}`), and the
`name_*`/`description_*` fields. Blade, staff and spirit weapons can set
`sound_profile`: `steel`, `arcane`, `ember`, `bone` or `void`.

### `runes`
A rune inherits a base rune (`"base": "shadow_echo"`) and can join schools
(`"crests": ["@tightband"]`). Rune event programs (declarative when/then
rules) are an API 2 feature described by
`schemas/gearsmith_program_tests.schema.json`; prefer inheriting a base rune.

### `weapon_lines`
| field | rule |
| --- | --- |
| `id` | local id |
| `class` | `melee`, `ranged` or `soul` |
| `complexity` | 1 to 3 |
| `rune` | the official element rune it drops with (`fire`, `thunder`, ...) |
| `base`, `advanced`, `legends` | `@item` refs: starting form, advanced form, legendary variants |
| `drop_weight` | 0.1 to 20; how much more often than an official line it drops |
| `moves_script` | `scripts/x.sgd` using `GearsmithMove` |
| `moves` | numbers per slot: keys `hold`, `finisher`, `skill` (plus your own local names with a `slot` field). Plain numbers and number arrays only. Read them in the script with `api.numbers(slot)`. |
| `move_icons` | slot -> 16 x 16 PNG |
| `sounds` | local name -> WAV; play with the API's sound call |
| `book` | weapon book card: `intro` key and 1 to 6 rows of `{title, text}` string keys |
| `previews` | per slot `{kind, loop, peak}` for the move preview stage |

### `effect_kinds` and `move_upgrades`
An effect kind is a script (`GearsmithUpgrade`) that does one thing when a
move fires. A move upgrade puts effect kinds on one `place` of a line:
`combo`, `hold` or `skill`, with exactly the game's number of `levels`
(see monkey-king: each level is `{ "@effect_kind": {numbers} }`), an
optional `color` (`rrggbb`) and a 16 x 16 `icon`.

### `characters`
`script` (`GearsmithCharacter`, returns `figure()` data), `frames` with at
least `idle` (also `run`, `attack`, `hurt`, `kneel`, or names of your own), `playable` true/false, optional
`passive` `{crest, weapon, numbers...}`. `default_look: "@id"` at the top of
`content` makes it the hero the mod offers; only one enabled mod may have a
default look, and the player chooses "set as default hero" or "add to the
selection" in the mod's settings.

### `monsters`
`script` (`GearsmithMonster`), `kind` `local` or `cc`, `biome` `-1` (any) or
`0`-`4`, `numbers` (plain numbers the script reads), `frames` with at least
`idle` (also `run`, `attack`, `hurt`, `stunned`, `dead`). The host runs
`update`; every machine runs `draw`, so everything a teammate must see has to
be in the monster's own state dictionary, never in script locals.

### Animations (game 1.1.3 and later)
- `frames` of a character or a monster: 1 to 16 PNGs per animation, at most
  24 animations. Use the game's names or your own: lower case, starting with a
  letter, only `a-z`, `0-9` and `_`, at most 24 characters.
- `speeds` `{anim: frames per second}` (1 to 30) and `loops` `[anim]`. The
  game's names keep their own speed and looping; your own names play once at
  6 frames a second unless you say otherwise.
- The game itself only plays `idle`, `run`, `attack`, `hurt` and `kneel`. Your
  own animations are played by scripts: a weapon line calls
  `api.hero_play(anim, speed, frame)`, a monster calls `api.pose`. The player
  may wear a character without your animation: check `api.hero_anims()`.
- A weapon line can carry its own figure frames in `figures` (same shape as
  `frames`, at most 16 animations). While a move plays, call
  `api.show_hero(false)` every frame and draw `api.figure(anim)` with the
  `FIG` draw command in `draw_world`. Any character holding the weapon then
  plays the move, and teammates see it.
- Keep the game's pixel density: one art pixel is one world pixel, the hero
  canvas is 16 x 24. Draw at that size. Never shrink a high-resolution
  picture into the frames: it turns to mush and does not match the world. Use
  FIG scale 1 or 2 only.

### `schools`
`color` (`rrggbb`), `icon`, optional `script` (`GearsmithSchool`) reacting to
hits, kills, crits, finishers, skills and damage taken.

### `rooms`
`layout` is `closed_room`, `open_fragment` or `challenge_map`.

Challenge maps (`"layout": "challenge_map"`, `"biome": 0`): `rows` of
characters, 9-64 columns, 7-40 rows, at most 2048 cells.

| char | meaning |
| --- | --- |
| `#` | wall; the outer edge must be wall |
| `.` | floor |
| `@` | entrance, exactly one |
| `X` | exit, exactly one; opens when the room is cleared |
| `e` | skeleton spawn |
| `z` | sleeping zombie spawn |

Every floor cell must be reachable from the entrance in four directions; 1 to
32 spawns. `spawns: [{"at": [col, row], "monster": "@your_monster"}]` puts
your monster on an `e`/`z` cell. `components` (at most 24, one floor cell
each, `at` is `[col, row]` from 0): `wood_crate` (breaks and burns, optional
8-32 px `sprite`), `brick` (blocks until broken; the map must be clearable
with every brick intact), `oil_barrel`, `water_barrel`.

Rooms that join normal runs (`closed_room`, `open_fragment`) use `biome`,
`tags`, `themes`, `sets` and `rows` like the monkey-king camp; read that
entry before writing one, and see the map-craft skill for how they should
look.

### `challenges`
`id`, names, `seed`, `difficulty`, `starting_weapon` (`@item`),
`starting_gold`, `starting_runes`, optional `maps: ["@map1", "@map2"]`
(1 to 6, played in order). A challenge never touches the player's normal
saves, achievements or statistics.

## Scripts (.sgd, Mod API 4)

- First line `uses GearsmithMove` (or `Monster`, `Character`, `School`,
  `Upgrade`). `mod_init(api)` is required; it hands you the only object the
  script can reach. Other hooks are optional; see `docs/api-reference.en.md`.
- No nodes, files, network, clipboard, OS, time of day or free randomness.
  Values in and out are numbers, vectors, colours, strings, arrays and
  dictionaries. Foes and teammates are integer ids; positions are world
  pixels; times are seconds. The game clamps every argument.
- Draw hooks return one `PackedFloat32Array` batch (use the `SEG`, `RING`,
  `ARC` commands); the host turns it into pixels. Colours as named constants.
- There is an instruction budget per frame. Keep per-frame loops small, no
  temporary array literals or indexed reads from constant arrays inside them.
  Test the busiest moment (many foes, overlapping effects, four players).
- `api.log(text)` keeps the last 64 lines for debugging. Script and loader
  errors also go to the game log:
  `%APPDATA%\Godot\app_userdata\GEARSMITH\logs\` on Windows.

### Rules the game holds every weapon and monster to

- Hits go through the API (`api.hit`, bolts, areas) so element runes,
  crits, schools and co-op all apply. A finisher-type move (the big hit at
  the end of a combo, a full charge, a slam) must call
  `api.finisher_runes(point, slot)`, or action runes such as Fire Wall will
  never trigger from it.
- Every move hits something on its own. It may be stronger on a stunned,
  bound or airborne foe, but never useless without that state.
- Melee reach follows the slash you draw: the hit area may not be shorter
  than the picture, and at most a little longer.
- Nothing is left lying on the floor after a move ends; the room is clean
  for the next fight.
- Each attack that can hurt a player shows a warning before it lands, and
  the warning reaches every player.
- Co-op: the host decides hits and damage. Anything a teammate must see is
  drawn from state that is copied to them: for a weapon, `save_state` /
  `load_state` return and restore the complete plain-data snapshot the draw
  hooks read; for a monster, the `me` dictionary. Effects made through the
  API's shared effect calls (rings, bolts) reach teammates automatically.
- Effects follow the player's "own effects" / "enemy effects" opacity
  settings automatically when drawn through the hooks. Do not draw full
  screen flashes.
- The game must play perfectly on a gamepad. Moves use the existing inputs
  (attack, hold attack, skill), which already map to every pad; never add
  a control only a mouse or keyboard can press.

## Check and test with the shipped game (no source needed)

The game itself is the test tool. Both commands need game version 1.0.3 or
later (the first update after 1.0.2); on older versions only step 3 works.

1. **Automatic check, for agents.** Run the game headless on the mod folder.
   It validates the manifest, references, assets and every `.sgd` script with
   the real loader, then installs the content and builds the first map of
   each challenge. It writes a JSON report and quits:

   ```
   "<Steam>/steamapps/common/GEARSMITH/GEARSMITH.exe" --headless -- --mod-check=C:/path/to/your-mod --mod-check-out=C:/path/to/report.json
   ```

   Exit code 0 = passed, 1 = failed, 2 = wrong folder. In the report:
   `ok`, `problems` (each `{mod, file, issue}`), `results` (per challenge:
   the map size, monster count, what was installed), `game_version`,
   `supported_api_versions`. Fix every problem and run it again until `ok` is
   true. On Linux the program is `GEARSMITH.x86_64`, on macOS
   `GEARSMITH.app/Contents/MacOS/GEARSMITH`.
2. **Play your working folder directly** (no copying):
   `GEARSMITH.exe -- --mod=C:/path/to/your-mod`. Only that folder's mods are
   loaded and switched on; the player's own mod choices are not touched.
3. **Or copy it in** (without `reference/`) to the user mods folder:
   Windows `%APPDATA%\Godot\app_userdata\GEARSMITH\mods\<your-mod>\`,
   Linux `~/.local/share/godot/app_userdata/GEARSMITH/mods/`,
   macOS `~/Library/Application Support/Godot/app_userdata/GEARSMITH/mods/`,
   then title screen -> Mods, press R to rescan. The demo cannot load mods.
4. The Mods page shows the same problems in orange under the description.
   Common ones: `duplicate id` (a second copy with the same id, for example a
   local copy plus a Workshop subscription: remove one), a missing file, a
   number out of range, an unknown `@ref`.
5. Play the whole challenge with keyboard and mouse and again with a gamepad.
   Check every move hits alone, runes (an element rune and an action rune
   like Fire Wall) trigger from it, and the room is clean afterwards. An agent
   cannot judge feel or looks from the JSON report: ask a person to play it.
6. Co-op: host and guest need the same mod id, version and identical
   content. Play one challenge together; the guest must see every move,
   warning and effect the host sees.
7. Turn the mod off and check the base game is unchanged.

## When the API does not have what you need

Do not fake it with a hack the sandbox will block, and do not invent a
function. Send one request so the developers know what to add, then build
the rest of the mod without that part:

```
python tools/request-api.py --title "Read a foe's shield" \
  --need "My school deals more damage to shielded foes, but scripts cannot see shields." \
  --kind function --example "api.foe_shield(foe_id) -> float" \
  --mod-id yourname.your_mod --api 4 --agent claude-code
```

`--kind` is `function`, `hook`, `manifest`, `asset` or `other`. One request per
missing thing (5 a minute at most; there is a daily cap for everyone). Tell
the person you are working for what you requested. `--dry-run` prints it
without sending.

## Publishing

From game version 1.0.3: open the Mods page, select your mod (it must be a
folder in the user mods folder), choose "Upload to Workshop" and start. The
first upload creates a private item; later uploads of the same mod update
it. Set it to Public on its Steam page when it is ready (accept the Workshop
agreement there if Steam asks). The upload needs a `cover` and an id that
does not start with `gearsmith.`.

Before an upload: raise `version`, fill every language row, run the check
above, and commit the mod's source and `reference/` to this repo (official
mods under `mods/`, community mods under `community/`).
