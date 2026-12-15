# GEARSMITH 沙盒接口 · Mod API 4

<!-- Generated from the game's sandbox API stubs (sdk/*.sgd). Do not edit by hand. -->

沙盒脚本使用 `.sgd`。模组清单中的 `api_version` 填 `3`。

这是沙盒脚本的宿主接口。使用普通数值、向量、颜色、字符串、数组和字典。敌人和队友用编号引用，时间用秒，坐标用世界像素。清单的 api_version 仍填 3。

[作者入门](../.claude/skills/gearsmith-mod-api/SKILL.md) · [孙悟空示例](../mods/monkey-king/) · [JSON](../sdk/gearsmith_api.json) · [更新日志](api-changelog.zh.md)

## 沙盒里写得快

- 颜色和热路径中的表格值用命名常量。
- 每帧循环里少用常量数组下标、临时数组字面量和打包数组逐项写入。
- 每个绘图钩子合并成一次 PackedFloat32Array 返回。用 SEG、RING 和 ARC 把像素布置交给宿主。
- 用最重一帧验证预算，尤其要让持续特效同时出现。

## 地图专用接口

地图只有一个宿主函数 roll，不能调用战斗接口。

- `roll(salt: int, bound: int) -> int` **(楼层地图)** — 按楼层种子和编号 salt 取数，范围是 0 到 bound - 1。


## 通用

- `log(text: String) -> void` — 向模组诊断记录追加一行。
- `numbers(slot: String) -> Dictionary` — 读取该武器线指定招式栏的清单数值。招式栏可用 light、hold、finisher、skill。
- `move_id(slot: String) -> String` — 返回该武器线招式的完整 ID，格式为 `<line>.<slot>`。


## 主角

- `hero_vitals() -> Dictionary` **(武器线、改造效果、流派)** — 当前主角的 health、max_health 和 shield，非生效中的战斗回调返回空字典。
- `reduce_damage(share: float, seconds: float) -> void` **(武器线、改造效果、流派)** — 护盾前减伤。0.1 表示 10%，最多 40%，最长 4 秒，仍受游戏总减伤上限限制。
- `true_damage(share: float, seconds: float) -> void` **(武器线、改造效果、流派)** — 武器命中追加防御前伤害的一部分，最多 50%，最长 4 秒。不穿透完全格挡和无敌。
- `lifesteal(share: float, seconds: float) -> void` **(武器线、改造效果、流派)** — 按武器实际扣除的生命吸血，最多 25%，最长 4 秒，计入战斗回复额度。
- `heal_self(share: float) -> bool` **(武器线、改造效果、流派)** — 每 0.5 秒可回复最多 5% 最大生命，共用战斗回复额度。返回生命是否增加。
- `gain_shield(share: float) -> bool` **(武器线、改造效果、流派)** — 每秒可获得最多 5% 最大生命的护盾，受护盾上限限制。返回护盾是否增加。
- `dash_hero(dir: Vector2, distance: float, seconds: float) -> bool` **(武器线、改造效果、流派)** — 沿 dir 位移，最多 192 单位，间隔 0.5 秒。0 秒为闪现，其余为 0.05 到 0.4 秒的突进。遇墙停下，不附带无敌。
- `hero_position() -> Vector2` — 返回主角脚底的世界坐标。
- `hero_point(name: String) -> Vector2` — 返回 hand、head 或 feet 对应的世界坐标。
- `facing() -> Vector2` — 返回主角朝向的单位向量。
- `set_facing(dir: Vector2) -> void` **(武器线)** — 设置主角朝向，朝向会归一化。
- `aim(reach: float) -> Vector2` — 返回瞄准的单位向量。reach 是手柄瞄准辅助的取样距离。
- `attack_direction() -> Vector2` — 返回这次攻击的方向，无攻击时为零向量。
- `strike() -> Dictionary` — 返回当前攻击的 live、move、light_step、progress。
- `keep_combo_open() -> void` **(武器线)** — 将轻击连段窗口延长到当前攻击结束之后。
- `hold_charge() -> Dictionary` — 返回本武器线是否在蓄力及其 0 到 1 的进度，键为 charging 和 charge。
- `hero_pose(side: float, squash: Vector2, angle: float, lift: float) -> void` **(武器线)** — 设置主角姿势，给定左右朝向、缩放、旋转弧度和抬高像素。
- `hero_unpose() -> void` **(武器线)** — 恢复主角姿势。
- `hero_attack_anim() -> void` **(武器线)** — 播放一次主角攻击动画。
- `show_held_weapon(visible: bool) -> void` **(武器线)** — 显示或隐藏手上的武器。
- `show_hero(visible: bool) -> void` **(武器线)** — 显示或隐藏主角身体，供招式自己画人物时使用。隐藏从最后一次调用起持续 1.5 秒，招式进行中每帧再调一次，结束时恢复显示。倒地时不隐藏，队友看到的相同。
- `hero_anims() -> Array` — 返回主角当前造型拥有的动作列表，每项含 name、frames、loop，包括游戏自带的和模组角色自己的动作。
- `hero_play(anim: String, speed: float, frame: int) -> bool` **(武器线)** — 让主角播放当前造型的 anim 动作，代替站立和跑步。speed 为 1 按动作自己的速度播放，最高 4，为 0 时停在 frame 帧。从最后一次调用起持续 1.5 秒，传空字符串立即交还。造型没有这个动作或主角倒地时返回 false，玩家穿的角色不一定有这个动作，先用 hero_anims 查。队友看到的相同。
- `figure(anim: String) -> Dictionary` **(武器线)** — 返回本武器线清单 figures 中 anim 动作的 id、帧数和帧尺寸，用 FIG 绘图命令画出某一帧。没有时返回空字典。


## 场景

- `foes() -> Array` — 列出活着的敌人，每项含 id、position、hp、boss。
- `foes_in_strip(from: Vector2, dir: Vector2, length: float, half: float, back: float) -> Array` — 列出身体碰到有向长条的敌人。back 表示起点后方延伸的长度。
- `foes_in_arc(origin: Vector2, dir: Vector2, reach: float, half: float) -> Array` — 列出身体碰到扇形的敌人。half 是从中央方向到边缘的弧度。
- `foes_in_circle(center: Vector2, radius: float) -> Array` — 列出身体碰到圆形范围的敌人。
- `foe(id: int) -> Dictionary` — 按编号查询活着的敌人。目标不存在时返回空字典。
- `line_clear(from: Vector2, to: Vector2) -> bool` — 判断两点之间是否没有实体阻挡。
- `nearest_floor(point: Vector2) -> Vector2` — 返回最近的可行走位置。
- `mates() -> Array` — 列出其他活着的英雄，包含 id、position 和 remote。
- `move_mate(id: int, at: Vector2) -> void` **(武器线)** — 将编号对应的队友移至给定位置，用于抛接玩法。


## 动作与特效

- `hit(id: int, scale: float, impulse: Vector2, slot: String) -> void` **(武器线)** — 用该武器线的招式对目标结算武器伤害、暴击和符文。scale 是伤害倍率。
- `launch_bolt(dir: Vector2, speed: float, life: float, scale: float, tint: Color, pierce: int, slot: String) -> bool` **(武器线)** — 用正常碰撞和武器符文，从主角手上发射友方弹道。仅武器线。速度限 40 到 800 像素每秒，寿命限 0.05 到 2 秒，伤害倍率限 0 到 12，穿透限 0 到 3。每条武器线最多同时 16 发。返回是否发射。
- `lift_foe(id: int, time: float) -> void` **(武器线)** — 将非首领敌人挑空一段时间。
- `spin_foe(id: int, angle: float) -> void` **(武器线)** — 按弧度旋转目标敌人的外观。传 0 恢复。
- `shake(amount: float) -> void` — 提高镜头震动到 0 到 8 的指定强度。
- `hit_stop(time: float) -> void` — 暂停动作一小段时间，用于重击反馈。
- `sound(name: String, db: float, pitch: float) -> void` — 播放该武器线清单 sounds 中登记的音效。
- `noise(at: Vector2, radius: float) -> void` — 让指定位置附近的敌人听见响动。
- `sparks(at: Vector2, dir: Vector2, colors: Array, count: int) -> void` — 从指定位置向给定方向成批喷出火花。
- `spark(at: Vector2, velocity: Vector2, color: Color, life: float) -> void` — 生成一颗火花。
- `finisher_runes(at: Vector2, slot: String) -> void` **(武器线)** — 触发指定攻击位置的终结击符文。
- `break_props(center: Vector2, radius: float) -> void` **(武器线)** — 打碎圆形范围内的木桶、箱子等物件。
- `break_props_line(from: Vector2, to: Vector2, width: float, heavy: bool) -> void` **(武器线)** — 打碎线段附近的木桶、箱子等物件。
- `attack_motion(duration: float, angles: Array, strike_end: float, trail: String, radius: float) -> Dictionary` — 构造供 light_profile 或 finisher_profile 返回的攻击动作。


## 时序

- `later(seconds: float, hook: String, args: Array) -> void` — 战斗中延迟 0 到 4 秒调用本脚本的函数。每个队列最多等候 64 项，整个游戏每帧最多执行 16 项。到期但未执行的回调继续等候。


## 改造效果

- `look(shape: String, life: float, fields: Dictionary, wait: float) -> void` **(改造效果)** — 登记由该改造的 draw_look 绘制的短效外观。fields 带自定义数据，wait 是延迟秒数。
- `upgrade_hit(upgrade: String, id: int, scale: float, push: Vector2) -> void` **(改造效果)** — 用改造 p.id 对编号敌人造成武器伤害乘以 scale 的一次命中。
- `upgrade_ring_hit(upgrade: String, center: Vector2, radius: float, scale: float, push: float) -> Array` **(改造效果)** — 伤害圆形范围内的所有敌人并返回编号。负推力把敌人往里拉。
- `upgrade_line_hit(upgrade: String, from: Vector2, to: Vector2, half: float, scale: float, push: float) -> Array` **(改造效果)** — 伤害线段两侧各 half 范围内的敌人并返回编号。
- `line_ask(name: String) -> Dictionary` — 查询武器线的 hold_line、skill_span 或 clones。返回含 value 的字典，无答案时为空。


## 怪物

- `number(key: String) -> float` **(怪物)** — 读取本怪物清单 numbers 内的一项数值。
- `windup(seconds: float) -> float` — 按本局难度换算预警时间。
- `interval(seconds: float) -> float` — 按本局难度换算出招间隔。
- `walk(id: int, step: Vector2) -> Vector2` **(怪物)** — 把本部件所属怪物沿 step 移动，受墙阻挡，并返回最终位置。
- `chase_point(id: int) -> Vector2` **(怪物)** — 取得该怪物朝所追英雄前进的下一处坐标。
- `pose(id: int, anim: String, frame: int, at: Vector2) -> void` **(怪物)** — 在与原位置接近的 at 绘制该怪物，定格在 anim 的 frame。
- `face_left(id: int, left: bool) -> void` **(怪物)** — 指定怪物是否面向左侧。
- `kin() -> Array` **(怪物)** — 返回这一类活着的怪物，结构与 me 相同但没有 target。
- `heroes_near(at: Vector2, radius: float) -> Array` **(怪物)** — 返回范围内活着的英雄，包含 slot、position、open。open 表示未被另一只怪物困住。
- `hurt_hero(slot: int, damage: float, from: Vector2) -> void` **(怪物)** — 对指定联机席位的英雄结算一次怪物伤害。
- `push_hero(slot: int, velocity: Vector2) -> void` **(怪物)** — 推开指定席位的英雄。
- `fence_hero(slot: int, center: Vector2, radius: float, squash: float) -> void` **(怪物)** — 将本机负责的英雄留在地面椭圆内。更新钩子和绘制钩子均可调用。
- `spawn_monster(id: int, monster: String, at: Vector2, life: float, fields: Dictionary) -> int` **(怪物)** — 在本脚本的怪物 id（活着或正在死亡）旁边生成本模组的一只新怪物。monster 填本模组清单里的怪物 id，留空表示同类。at 距离不超过 160 像素并会移到空地上，life 是该怪物正常生命的 0.05 到 1 倍，fields 是脚本自定义字段的初始值，在新怪物的 settle 之后才放上去，请在 update 里读。新怪物在钩子返回后出现，立即行动，不掉落。只在房主执行，队友由房主同步。每只怪物最多生成 4 只，最多 2 代，每个模组生成的怪物同时最多 12 只活着。返回新怪物编号，被拒绝时返回 -1。
- `label(at: Vector2, key: String, color: Color) -> void` **(怪物)** — 显示本模组 strings.csv 中的短提示。
- `warn(hot: bool) -> Color` — 返回当前地点的普通或即将命中的预警色。
- `game_sound(name: String, db: float, pitch: float) -> void` **(怪物)** — 播放游戏允许的战斗音效，例如 swing、heavy、hit、block、clang。


## 流派

- `school_level() -> int` **(流派)** — 返回流派当前的 0、2、4 或 6 档。
- `school_hit(id: int, scale: float) -> void` **(流派)** — 对目标结算武器伤害乘以 scale 的流派命中。
- `daze(id: int, seconds: float) -> void` **(流派)** — 使非首领目标短暂眩晕。
- `ring_fx(at: Vector2, radius: float, color: Color, speed: float) -> void` — 在指定位置绘制一个向外扩散的光圈。
- `foe_get(id: int, key: String) -> float` **(流派)** — 读取该模组在敌人身上的数字标记。没有标记时返回 0。
- `foe_set(id: int, key: String, value: float) -> void` **(流派)** — 在敌人身上写入该模组的数字标记。

## 绘图

绘图钩子返回一批命令。按顺序写入操作码及其参数。

- `0 PX x y size r g b a` — 像素块
- `1 RECT x y w h r g b a` — 实心矩形
- `2 POLY n x1 y1 ... xn yn r g b a` — 3 到 64 个顶点的实心多边形
- `3 LINE ax ay bx by width r g b a` — 直线
- `4 GHOST x y turn sx sy ox oy r g b a` — 着色主角残影
- `5 SEG ax ay bx by size r g b a` — 由像素块铺出的线段
- `6 RING x y radius squash turn double alpha baseRGBA runRGBA inkRGBA innerRGBA` — 有描边和亮段的地面圆环
- `7 ARC x y radius squash from to points width r g b a` — 地面椭圆弧
- `8 MASK x y w h` — 排除框内的 PX、SEG、RING 像素，w 不大于 0 时清除
- `9 FIG id frame x y sx sy turn r g b a` — 武器线 figures 的一帧，脚底对齐整像素；sx 为 -1 时镜像，缩放 1 或 2 保持像素方正

## 部件钩子

### 楼层地图 · `GearsmithMap`

每层重新创建脚本。所有随机选择都从 seed 算。

`uses GearsmithMap` · `spire_maps`

**必填**

- `mod_init(api: GearsmithApi) -> void` — 初始化时没有战斗状态。
- `generate(floor: int, seed: int, party: int) -> Dictionary` — 返回连通的挑战地图，包含 rows、spawns 和 components。

### 角色 · `GearsmithCharacter`

角色脚本只在启用时取得 figure() 的造型数据。主角图像帧由清单声明。

`uses GearsmithCharacter` · `characters`

**必填**

- `mod_init(api: GearsmithApi) -> void` — 初始化时收到该脚本唯一的宿主接口。
- `figure() -> Dictionary` — 返回角色造型数据。

### 怪物 · `GearsmithMonster`

怪物钩子接收普通字典 me。怪物自定义状态由宿主保留并随联机快照传递。

`uses GearsmithMonster` · `monsters`

**必填**

- `mod_init(api: GearsmithApi) -> void` — 初始化时收到该脚本唯一的宿主接口。

**可选**

- `settle(me: Dictionary) -> Dictionary` — 怪物生成。
- `update(me: Dictionary, delta: float) -> Dictionary` — 房主逐帧更新。
- `interrupt(me: Dictionary) -> Dictionary` — 怪物被晕、冻住或击退。
- `adjust_damage(me: Dictionary, damage: float, kind: String) -> Dictionary` — 通过返回的 me.damage 改变所受伤害。
- `on_death(me: Dictionary) -> Dictionary` — 怪物死亡。
- `draw(me: Dictionary) -> PackedFloat32Array` — 各客户端绘制怪物特效。

### 武器线 · `GearsmithMove`

武器线钩子可以定义平击、长按、第三击、技能与绘制。未实现的钩子走宿主默认行为。

`uses GearsmithMove` · `weapon_lines`

**必填**

- `mod_init(api: GearsmithApi) -> void` — 初始化时收到该脚本唯一的宿主接口。

**可选**

- `light_profile(step: int, interval: float) -> Dictionary` — 轻击动作规格，空字典走通用动作。
- `finisher_profile(id: String, style: String, interval: float) -> Dictionary` — 终结击动作规格。
- `resolve_hit(id: String, strike: Dictionary, index: int) -> void` — 到达自定义攻击命中帧。
- `release(id: String, power: float) -> void` — 释放蓄力攻击。
- `skill(id: String) -> void` — 施放技能。
- `hold_style(id: String) -> String` — 返回长按方式，默认 charge。
- `channel_start(id: String) -> void` — 引导开始。
- `channel_tick(id: String, delta: float, held: float) -> void` — 引导中更新。
- `channel_end(id: String, held: float) -> void` — 引导结束。
- `custom_defaults() -> bool` — 是否接管武器线的默认招式。
- `quiet_hits() -> bool` — 是否抑制通用命中音效。
- `can_replay(id: String) -> bool` — 活动中能否再施放本招。
- `free_press(id: String) -> bool` — 是否允许这次技能按键免耗充能。
- `absorb_hit(source: Vector2) -> bool` — 是否吸收来自该位置的攻击。
- `process(delta: float) -> void` — 战斗中逐帧更新。
- `speed_scale() -> float` — 返回移动速度倍率。
- `busy() -> bool` — 招式是否仍占用角色。
- `height() -> float` — 返回角色抬高像素。
- `clear() -> void` — 换房时清理动作状态。
- `draw_world() -> PackedFloat32Array` — 绘制角色周围的特效。
- `draw_ground() -> PackedFloat32Array` — 绘制地面特效。
- `draw_preview(id: String, rect: Rect2, t: float) -> PackedFloat32Array` — 绘制招式预览。
- `dev_range(id: String) -> float` — 开发者预览的取景距离。
- `save_state() -> Dictionary` — 返回联机绘制所需的完整普通数据快照。
- `load_state(state: Dictionary) -> void` — 从快照完整恢复绘制状态，缺项恢复默认值。

### 流派 · `GearsmithSchool`

流派在觉醒或装备相应符文时接收事件。foe 是敌人编号、位置、生命和首领标记组成的字典。

`uses GearsmithSchool` · `schools`

**必填**

- `mod_init(api: GearsmithApi) -> void` — 初始化时收到该脚本唯一的宿主接口。

**可选**

- `on_weapon_hit(foe: Dictionary) -> void` — 武器命中。
- `on_kill(foe: Dictionary) -> void` — 击杀。
- `on_crit(foe: Dictionary, damage: float, kind: String) -> void` — 暴击。
- `on_finisher(point: Vector2, foe: Dictionary) -> void` — 第三击或全力重击，foe 可以为空。
- `on_heavy(charge: float) -> void` — 重击。
- `on_skill(id: String) -> void` — 技能发动。
- `on_hurt(source: Vector2, damage: float) -> void` — 主角受伤。
- `on_stage() -> void` — 进新地图。
- `damage_scale(foe: Dictionary, kind: String) -> float` — 返回伤害倍率，1 表示不变。
- `process(delta: float) -> void` — 在流派启用时逐帧更新。

### 改造效果 · `GearsmithUpgrade`

改造效果只在装备时接收事件。p 带有 id、level、kind 和清单数值。

`uses GearsmithUpgrade` · `effect_kinds`

**必填**

- `mod_init(api: GearsmithApi) -> void` — 初始化时收到该脚本唯一的宿主接口。

**可选**

- `on_strike(p: Dictionary, strike: Dictionary) -> void` — 攻击开始。
- `after_hit(p: Dictionary, foe: int, slot: String) -> void` — 我方命中编号对应的敌人。
- `on_landing(p: Dictionary, point: Vector2) -> void` — 第三击的落点。
- `on_hold(p: Dictionary, power: float) -> void` — 蓄力攻击发动，power 为 0 到 1。
- `on_skill(p: Dictionary) -> void` — 技能发动。
- `draw_look(look: Dictionary, t: float) -> PackedFloat32Array` — 绘制 api.look 登记的外观，t 为 0 到 1。
