# GEARSMITH sandbox API · Mod API 4

<!-- Generated from the game's sandbox API stubs (sdk/*.sgd). Do not edit by hand. -->

Use `.sgd` for sandbox scripts and `3` for `api_version` in the package manifest.

Everything a mod script may ask of the game (Mod API 4, sandboxed). The mod gets one object of this kind in mod_init and nothing else: no nodes, no files, no network, no clipboard. Every value in and out is a number, a vector, a colour, a string, an array or a dictionary of those. Foes and teammates are named by an integer id; positions are world pixels; times are seconds. The game clamps every argument (counts, radii, times, damage scales), so a wrong number never breaks a run.

[Author guide](../.claude/skills/gearsmith-mod-api/SKILL.md) · [Monkey King example](../mods/monkey-king/) · [JSON](../sdk/gearsmith_api.json) · [Changelog](api-changelog.en.md)

## Performance

- Use named constants for colors and hot-path lookup values.
- Avoid indexed reads from constant arrays, temporary array literals and individual packed-array writes in per-frame loops.
- Return one PackedFloat32Array batch per draw hook. Use SEG, RING and ARC to let the host place pixels.
- Measure the busiest frame with overlapping effects to check the instruction budget.

## Map host

Maps have their own host interface. Only roll is available.

- `roll(salt: int, bound: int) -> int` **(Floor map)** — Returns an integer from zero to bound - 1 using the floor seed and salt.


## General

- `log(text: String) -> void` — One line to the mod log.
- `numbers(slot: String) -> Dictionary` — The numbers of this weapon line's move `slot` ("light", "hold", "finisher", "skill") from the manifest.
- `move_id(slot: String) -> String` — The full move id of `slot` on this line ("<line>.<slot>").


## Hero

- `hero_vitals() -> Dictionary` **(Weapon line、Upgrade effect、School)** — Current hero health, max_health and shield, or {} outside active gameplay hooks.
- `reduce_damage(share: float, seconds: float) -> void` **(Weapon line、Upgrade effect、School)** — Reduce incoming damage before shields. 0.1 means 10%. Up to 40% for 4 s, subject to the shared cap.
- `true_damage(share: float, seconds: float) -> void` **(Weapon line、Upgrade effect、School)** — Add up to 50% of pre-defence weapon damage for up to 4 s. No piercing full blocks or invulnerability.
- `lifesteal(share: float, seconds: float) -> void` **(Weapon line、Upgrade effect、School)** — Heal up to 25% of HP removed by weapon hits for up to 4 s. Shared combat recovery limit applies.
- `heal_self(share: float) -> bool` **(Weapon line、Upgrade effect、School)** — Recover up to 5% of max health once per 0.5 s within the combat allowance. Returns whether HP rose.
- `gain_shield(share: float) -> bool` **(Weapon line、Upgrade effect、School)** — Gain a shield of up to 5% max health once per second, subject to the ward cap. Returns whether shield rose.
- `dash_hero(dir: Vector2, distance: float, seconds: float) -> bool` **(Weapon line、Upgrade effect、School)** — Dash up to 192 units, once per 0.5 s. Zero seconds blinks, otherwise 0.05 to 0.4 s. Stops at walls, no invulnerability.
- `hero_position() -> Vector2` — Feet position.
- `hero_point(name: String) -> Vector2` — A point on the hero's body: "hand", "head" or "feet".
- `facing() -> Vector2` — The way the hero faces (unit vector).
- `set_facing(dir: Vector2) -> void` **(Weapon line)** — Sets the hero facing to the normalized direction.
- `aim(reach: float) -> Vector2` — The aim as a unit vector (`reach` ahead for pad aim assist).
- `attack_direction() -> Vector2` — The direction of the strike being played (ZERO when none).
- `strike() -> Dictionary` — The strike playing now: {live, move, light_step, progress}.
- `keep_combo_open() -> void` **(Weapon line)** — Keeps the light combo window open past the strike.
- `hold_charge() -> Dictionary` — This line's hold: {charging, charge} (charge 0..1).
- `hero_pose(side: float, squash: Vector2, angle: float, lift: float) -> void` **(Weapon line)** — Poses the hero's body: side (-1/1), squash, turn (radians), lift (px up).
- `hero_unpose() -> void` **(Weapon line)** — Restores the hero pose.
- `hero_attack_anim() -> void` **(Weapon line)** — Plays the hero's attack frames once.
- `show_held_weapon(visible: bool) -> void` **(Weapon line)** — Shows or hides the weapon in the hero's hand.
- `show_hero(visible: bool) -> void` **(Weapon line)** — Shows or hides the hero's body, for a move that draws its own figure (draw_world). Hidden lasts 1.5 seconds from the last call: ask again each frame while the move plays, show it when the move ends. Never hidden while down. Teammates see the same.
- `hero_anims() -> Array` — The animations the hero's figure has now: [{name, frames, loop}] (the game's idle, run, attack ... and a mod character's own).
- `hero_play(anim: String, speed: float, frame: int) -> bool` **(Weapon line)** — Plays animation `anim` of the hero's figure instead of standing or running: `speed` 1 at its own beat (up to 4), 0 held on `frame`. Lasts 1.5 seconds from the last call; "" gives the body back at once. False when the figure has no such animation (check hero_anims: the player may wear a character without it) or the hero is down. Teammates see it.
- `figure(anim: String) -> Dictionary` **(Weapon line)** — This weapon line's figure animation `anim` (manifest "figures"): {id, frames, size}; draw a frame with the FIG op. {} when it has none.


## World

- `foes() -> Array` — Living foes in play: [{id, position, hp, boss}].
- `foes_in_strip(from: Vector2, dir: Vector2, length: float, half: float, back: float) -> Array` — Foes whose body touches the strip from `from` along `dir`.
- `foes_in_arc(origin: Vector2, dir: Vector2, reach: float, half: float) -> Array` — Foes whose body is inside the arc of `half` radians round `dir`.
- `foes_in_circle(center: Vector2, radius: float) -> Array` — Foes whose body touches the circle.
- `foe(id: int) -> Dictionary` — One foe by id ({} when gone).
- `line_clear(from: Vector2, to: Vector2) -> bool` — Whether nothing solid lies between two points.
- `nearest_floor(point: Vector2) -> Vector2` — The nearest walkable point.
- `mates() -> Array` — Other living heroes: [{id, position}].
- `move_mate(id: int, at: Vector2) -> void` **(Weapon line)** — Moves a teammate (a toss).


## Actions and effects

- `hit(id: int, scale: float, impulse: Vector2, slot: String) -> void` **(Weapon line)** — One weapon hit of this line's move `slot` on foe `id`: the hero's damage times `scale`, crit rolled, runes run.
- `launch_bolt(dir: Vector2, speed: float, life: float, scale: float, tint: Color, pierce: int, slot: String) -> bool` **(Weapon line)** — Launch a friendly bolt from the hero’s hand using normal collision and weapon runes. Weapon lines only. Speed 40–800 px/s, lifetime 0.05–2 s, damage scale 0–12, pierce 0–3. At most 16 in flight per line. Returns whether it was launched.
- `lift_foe(id: int, time: float) -> void` **(Weapon line)** — Throws foe `id` into the air for `time` (never a boss).
- `spin_foe(id: int, angle: float) -> void` **(Weapon line)** — Turns foe `id`'s body (radians); 0 puts it back.
- `shake(amount: float) -> void` — Camera shake (0..8).
- `hit_stop(time: float) -> void` — Freezes the action for `time` (a heavy hit).
- `sound(name: String, db: float, pitch: float) -> void` — Plays sound `name` from this line's manifest "sounds".
- `noise(at: Vector2, radius: float) -> void` — Foes within `radius` of `at` hear it.
- `sparks(at: Vector2, dir: Vector2, colors: Array, count: int) -> void` — A spray of sparks from `at` along `dir`.
- `spark(at: Vector2, velocity: Vector2, color: Color, life: float) -> void` — One spark.
- `finisher_runes(at: Vector2, slot: String) -> void` **(Weapon line)** — Runs the runes that fire on a finisher, at `at`.
- `break_props(center: Vector2, radius: float) -> void` **(Weapon line)** — Breaks barrels and crates in a circle / along a line.
- `break_props_line(from: Vector2, to: Vector2, width: float, heavy: bool) -> void` **(Weapon line)** — Breaks props along a line.
- `attack_motion(duration: float, angles: Array, strike_end: float, trail: String, radius: float) -> Dictionary` — A strike profile for light_profile / finisher_profile to return.


## Timing

- `later(seconds: float, hook: String, args: Array) -> void` — Calls this script's own function `hook` with `args` after `seconds` (0..4), while the run goes on. At most 64 wait in a queue. Across all scripts, at most 16 callbacks run per game frame. Extra due calls wait.


## Upgrade effects

- `look(shape: String, life: float, fields: Dictionary, wait: float) -> void` **(Upgrade effect)** — A short look of the effect kind being asked (drawn by its draw_look while it lives): `fields` are yours, `wait` delays it (s). Upgrade scripts only.
- `upgrade_hit(upgrade: String, id: int, scale: float, push: Vector2) -> void` **(Upgrade effect)** — One hit of upgrade `upgrade` (p.id) on foe `id`: `scale` x the weapon's damage.
- `upgrade_ring_hit(upgrade: String, center: Vector2, radius: float, scale: float, push: float) -> Array` **(Upgrade effect)** — Hits every body touching the circle, pushed out from it (push < 0 pulls in); returns the ids it caught.
- `upgrade_line_hit(upgrade: String, from: Vector2, to: Vector2, half: float, scale: float, push: float) -> Array` **(Upgrade effect)** — Hits every body touching the segment (`half` either side); returns ids.
- `line_ask(name: String) -> Dictionary` — What the hero's weapon line answers to `name`: "hold_line" ({from, dir, length, delay} or {}), "skill_span" (seconds), "clones" ([{at}]). {"value": answer}, {} when the line has no answer.


## Monsters

- `number(key: String) -> float` **(Monster)** — This monster's number `key` from its manifest "numbers".
- `windup(seconds: float) -> float` — A wind-up or a rest of `seconds` at the run's difficulty.
- `interval(seconds: float) -> float` — Scales the recovery interval for run difficulty.
- `walk(id: int, step: Vector2) -> Vector2` **(Monster)** — Moves monster `id` (of this script's kind) by `step`, stopped by walls; returns where it ends up.
- `chase_point(id: int) -> Vector2` **(Monster)** — The next point on monster `id`'s way to its hero.
- `pose(id: int, anim: String, frame: int, at: Vector2) -> void` **(Monster)** — Shows monster `id` at frame `frame` of `anim` (held), its feet drawn at `at` (near the monster: a lift, a shake).
- `face_left(id: int, left: bool) -> void` **(Monster)** — Sets whether the monster faces left.
- `kin() -> Array` **(Monster)** — Every living monster of this script's kind, as `me` (without target).
- `heroes_near(at: Vector2, radius: float) -> Array` **(Monster)** — Living heroes whose body is within `radius`: [{slot, position, open}] (`open`: not already held by another monster).
- `hurt_hero(slot: int, damage: float, from: Vector2) -> void` **(Monster)** — Applies a monster hit to the specified hero slot.
- `push_hero(slot: int, velocity: Vector2) -> void` **(Monster)** — Pushes the hero in that slot.
- `fence_hero(slot: int, center: Vector2, radius: float, squash: float) -> void` **(Monster)** — Keeps the hero of `slot` inside a ground ellipse, on this machine only (call it from update and from draw: each machine holds its own hero).
- `spawn_monster(id: int, monster: String, at: Vector2, life: float, fields: Dictionary) -> int` **(Monster)** — Asks for a new monster of this mod beside monster `id` (one of this script's kind, alive or dying). `monster` is the manifest id of one of this mod's monsters ("" for the same kind), `at` at most 160 pixels away (moved onto open floor), `life` 0.05 to 1 of that kind's normal life, `fields` the script's own fields to start it with (put on after its settle; read them in update). It appears when the hook returns, awake, and drops nothing. Host only: guests get it from the host. At most 4 from one monster, 2 generations deep, 12 of a mod's spawned monsters alive. Returns the new monster's id, -1 when refused.
- `label(at: Vector2, key: String, color: Color) -> void` **(Monster)** — A word over the field: `key` from this mod's strings.csv.
- `warn(hot: bool) -> Color` — The ground's warning colours here: a wind-up (`hot` false) and its last moment (`hot` true); they change with the place so they always read.
- `game_sound(name: String, db: float, pitch: float) -> void` **(Monster)** — A sound of the game's own fights: swing, heavy, hit, block, clang ...


## Schools

- `school_level() -> int` **(School)** — The woken tier of this school: 0, 2, 4 or 6.
- `school_hit(id: int, scale: float) -> void` **(School)** — A hit of the school on foe `id`: `scale` x the weapon's damage.
- `daze(id: int, seconds: float) -> void` **(School)** — Dazes foe `id` for `seconds` (never a boss).
- `ring_fx(at: Vector2, radius: float, color: Color, speed: float) -> void` — A ring of light spreading from `at`.
- `foe_get(id: int, key: String) -> float` **(School)** — This mod's mark `key` on foe `id` (0 when none) / sets it (a number).
- `foe_set(id: int, key: String, value: float) -> void` **(School)** — Writes the mod’s numeric mark on a foe.

## Drawing

A draw hook returns a batch of commands. Write each opcode followed by its parameters.

- `0 PX x y size r g b a` — Snapped pixel cell
- `1 RECT x y w h r g b a` — Filled rectangle
- `2 POLY n x1 y1 ... xn yn r g b a` — Filled polygon with 3 to 64 vertices
- `3 LINE ax ay bx by width r g b a` — Line
- `4 GHOST x y turn sx sy ox oy r g b a` — Tinted hero afterimage
- `5 SEG ax ay bx by size r g b a` — Line of pixel cells
- `6 RING x y radius squash turn double alpha baseRGBA runRGBA inkRGBA innerRGBA` — Floor ring with an outline and bright segment
- `7 ARC x y radius squash from to points width r g b a` — Elliptical ground arc
- `8 MASK x y w h` — Skip PX, SEG and RING cells inside this rectangle. Clear it with w <= 0
- `9 FIG id frame x y sx sy turn r g b a` — A frame of the weapon line's figures, feet on whole pixels; sx -1 mirrors, scale 1 or 2 keeps pixels square

## Part hooks

### Floor map · `GearsmithMap`

A fresh instance per floor. Use seed for all choices.

`uses GearsmithMap` · `spire_maps`

**Required**

- `mod_init(api: GearsmithApi) -> void` — Initialize without any gameplay state.
- `generate(floor: int, seed: int, party: int) -> Dictionary` — Return rows, spawns and components for a connected challenge map.

### Character · `GearsmithCharacter`

What a character script must have (Mod API 4; a manifest "characters" entry): its figure as data. The game asks figure() once when the mod is enabled and closes the script. Fields (as CharacterDef, all optional but size and animations): name_key, size (Vector2i), animations {anim: frames}, fallback, anchors {feet, core, chest, pivot, hand, off_hand, back, head}, bands, moves {anim: [[bob, breathe, lean]...]}, overrides {anim: {frame: {anchor: Vector2}}}, hand_angle, fixed_look, playable.

`uses GearsmithCharacter` · `characters`

**Required**

- `mod_init(api: GearsmithApi) -> void` — Called once with the only object this script may reach.
- `figure() -> Dictionary` — The data describing this character’s appearance.

### Monster · `GearsmithMonster`

What a monster script must have (Mod API 4; a manifest "monsters" entry). Only mod_init is required. One script serves every monster of its role; each monster is a plain dictionary `me` the game hands in and takes back:   id, position, hp, max_hp, boss, wait, move, stunned, blind, shown,   slowed (bool), target {slot, position, alive} plus every field the script put on it before (its own state: any name the game does not use, numbers, vectors, strings, bools). The game keeps the script's fields on the monster, so co-op guests get them and draw. Of the game's fields a script may change wait, move, shown, stunned (up only), stun_pose, velocity and position (a short step; api.walk for a walk that respects walls). Most hooks return the changed `me`.

`uses GearsmithMonster` · `monsters`

**Required**

- `mod_init(api: GearsmithApi) -> void` — Called once with the only object this script may reach.

**Optional**

- `settle(me: Dictionary) -> Dictionary` — Monster spawn.
- `update(me: Dictionary, delta: float) -> Dictionary` — Update once per frame on the host.
- `interrupt(me: Dictionary) -> Dictionary` — Interrupted by a stun, freeze or knockback.
- `adjust_damage(me: Dictionary, damage: float, kind: String) -> Dictionary` — Set me.damage to adjust incoming damage.
- `on_death(me: Dictionary) -> Dictionary` — Monster death.
- `draw(me: Dictionary) -> PackedFloat32Array` — Draw monster effects on each client.

### Weapon line · `GearsmithMove`

What a mod script must have (Mod API 4). Only mod_init is required; the game calls the other hooks of the part it loaded the script for when the script has them (a weapon line: light_profile, finisher_profile, resolve_hit, release, skill, process, draw_world, draw_ground ...; see docs/modding-api.md). Draw hooks return a PackedFloat32Array of draw commands (docs/modding-api.md, Drawing).

`uses GearsmithMove` · `weapon_lines`

**Required**

- `mod_init(api: GearsmithApi) -> void` — Called once with the only object this script may reach.

**Optional**

- `light_profile(step: int, interval: float) -> Dictionary` — Light-strike profile or empty for the generic profile.
- `finisher_profile(id: String, style: String, interval: float) -> Dictionary` — Finisher strike profile.
- `resolve_hit(id: String, strike: Dictionary, index: int) -> void` — Resolve the custom strike at a hit frame.
- `release(id: String, power: float) -> void` — Release a charged attack.
- `skill(id: String) -> void` — Trigger the skill.
- `hold_style(id: String) -> String` — Hold behavior, defaulting to charge.
- `channel_start(id: String) -> void` — Begin channeling.
- `channel_tick(id: String, delta: float, held: float) -> void` — Update a channel.
- `channel_end(id: String, held: float) -> void` — End the channel.
- `custom_defaults() -> bool` — Whether the script replaces generic moves.
- `quiet_hits() -> bool` — Whether to suppress generic hit sounds.
- `can_replay(id: String) -> bool` — Whether the move can be triggered again.
- `free_press(id: String) -> bool` — Whether this press may skip the normal charge cost.
- `absorb_hit(source: Vector2) -> bool` — Whether to absorb an incoming hit from this point.
- `process(delta: float) -> void` — Update once per combat frame.
- `speed_scale() -> float` — Return a movement speed multiplier.
- `busy() -> bool` — Whether the move still holds the hero busy.
- `height() -> float` — Return the hero’s vertical lift in pixels.
- `clear() -> void` — Clear move state on a room reset.
- `draw_world() -> PackedFloat32Array` — Draw effects around the hero.
- `draw_ground() -> PackedFloat32Array` — Draw ground effects.
- `draw_preview(id: String, rect: Rect2, t: float) -> PackedFloat32Array` — Draw the move preview.
- `dev_range(id: String) -> float` — Framing distance for developer previews.
- `save_state() -> Dictionary` — Return the complete plain-data snapshot used by co-op rendering.
- `load_state(state: Dictionary) -> void` — Restore draw state from the complete snapshot, resetting missing values.

### School · `GearsmithSchool`

What a school (crest) script must have (Mod API 4; a manifest "schools" entry). Only mod_init is required. Foes are plain views {id, position, hp, boss}; marks a school leaves on a foe go through api.foe_get / api.foe_set.

`uses GearsmithSchool` · `schools`

**Required**

- `mod_init(api: GearsmithApi) -> void` — Called once with the only object this script may reach.

**Optional**

- `on_weapon_hit(foe: Dictionary) -> void` — A weapon hit landed.
- `on_kill(foe: Dictionary) -> void` — A foe was killed.
- `on_crit(foe: Dictionary, damage: float, kind: String) -> void` — A critical hit landed.
- `on_finisher(point: Vector2, foe: Dictionary) -> void` — A finisher or full heavy landed. Foe may be empty.
- `on_heavy(charge: float) -> void` — A heavy attack.
- `on_skill(id: String) -> void` — A skill was triggered.
- `on_hurt(source: Vector2, damage: float) -> void` — The hero took damage.
- `on_stage() -> void` — Enter a new map.
- `damage_scale(foe: Dictionary, kind: String) -> float` — Return the damage multiplier, 1 for no change.
- `process(delta: float) -> void` — Update while the school is active.

### Upgrade effect · `GearsmithUpgrade`

What an upgrade effect script must have (Mod API 4; a manifest "effect_kinds" entry). Only mod_init is required. One script may serve several effect kinds: `p.kind` says which one is asked. Hooks fire only while an upgrade of the kind is worn. `p` holds its numbers, id, level and kind.

`uses GearsmithUpgrade` · `effect_kinds`

**Required**

- `mod_init(api: GearsmithApi) -> void` — Called once with the only object this script may reach.

**Optional**

- `on_strike(p: Dictionary, strike: Dictionary) -> void` — A strike started.
- `after_hit(p: Dictionary, foe: int, slot: String) -> void` — Our hit landed on the foe ID.
- `on_landing(p: Dictionary, point: Vector2) -> void` — The third strike landed at this point.
- `on_hold(p: Dictionary, power: float) -> void` — A charged attack fired with power from 0 to 1.
- `on_skill(p: Dictionary) -> void` — The skill fired.
- `draw_look(look: Dictionary, t: float) -> PackedFloat32Array` — Draw the look registered by api.look at progress t from 0 to 1.
