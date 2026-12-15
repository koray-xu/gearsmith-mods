# GEARSMITH 模组接口更新日志

每次游戏更新开放的新接口都记在这里，最新的在最上面。本文件由 `tools/api-changelog.py` 按 `sdk/gearsmith_api.json` 的历史自动生成，不要手改。函数的完整说明见 [接口文档](api-reference.zh.md)。

## 2026-12-15 · 游戏 1.1.3 · Mod API 4

### 宿主函数

- 新增 `hero_vitals() -> Dictionary` **(武器线、改造效果、流派)** — 当前主角的 health、max_health 和 shield，非生效中的战斗回调返回空字典。
- 新增 `reduce_damage(share: float, seconds: float) -> void` **(武器线、改造效果、流派)** — 护盾前减伤。0.1 表示 10%，最多 40%，最长 4 秒，仍受游戏总减伤上限限制。
- 新增 `true_damage(share: float, seconds: float) -> void` **(武器线、改造效果、流派)** — 武器命中追加防御前伤害的一部分，最多 50%，最长 4 秒。不穿透完全格挡和无敌。
- 新增 `lifesteal(share: float, seconds: float) -> void` **(武器线、改造效果、流派)** — 按武器实际扣除的生命吸血，最多 25%，最长 4 秒，计入战斗回复额度。
- 新增 `heal_self(share: float) -> bool` **(武器线、改造效果、流派)** — 每 0.5 秒可回复最多 5% 最大生命，共用战斗回复额度。返回生命是否增加。
- 新增 `gain_shield(share: float) -> bool` **(武器线、改造效果、流派)** — 每秒可获得最多 5% 最大生命的护盾，受护盾上限限制。返回护盾是否增加。
- 新增 `dash_hero(dir: Vector2, distance: float, seconds: float) -> bool` **(武器线、改造效果、流派)** — 沿 dir 位移，最多 192 单位，间隔 0.5 秒。0 秒为闪现，其余为 0.05 到 0.4 秒的突进。遇墙停下，不附带无敌。
- 新增 `show_hero(visible: bool) -> void` **(武器线)** — 显示或隐藏主角身体，供招式自己画人物时使用。隐藏从最后一次调用起持续 1.5 秒，招式进行中每帧再调一次，结束时恢复显示。倒地时不隐藏，队友看到的相同。
- 新增 `hero_anims() -> Array` — 返回主角当前造型拥有的动作列表，每项含 name、frames、loop，包括游戏自带的和模组角色自己的动作。
- 新增 `hero_play(anim: String, speed: float, frame: int) -> bool` **(武器线)** — 让主角播放当前造型的 anim 动作，代替站立和跑步。speed 为 1 按动作自己的速度播放，最高 4，为 0 时停在 frame 帧。从最后一次调用起持续 1.5 秒，传空字符串立即交还。造型没有这个动作或主角倒地时返回 false，玩家穿的角色不一定有这个动作，先用 hero_anims 查。队友看到的相同。
- 新增 `figure(anim: String) -> Dictionary` **(武器线)** — 返回本武器线清单 figures 中 anim 动作的 id、帧数和帧尺寸，用 FIG 绘图命令画出某一帧。没有时返回空字典。
- 新增 `spawn_monster(id: int, monster: String, at: Vector2, life: float, fields: Dictionary) -> int` **(怪物)** — 在本脚本的怪物 id（活着或正在死亡）旁边生成本模组的一只新怪物。monster 填本模组清单里的怪物 id，留空表示同类。at 距离不超过 160 像素并会移到空地上，life 是该怪物正常生命的 0.05 到 1 倍，fields 是脚本自定义字段的初始值，在新怪物的 settle 之后才放上去，请在 update 里读。新怪物在钩子返回后出现，立即行动，不掉落。只在房主执行，队友由房主同步。每只怪物最多生成 4 只，最多 2 代，每个模组生成的怪物同时最多 12 只活着。返回新怪物编号，被拒绝时返回 -1。

### 地图专用接口

- 新增 `roll(salt: int, bound: int) -> int` **(楼层地图)** — 按楼层种子和编号 salt 取数，范围是 0 到 bound - 1。

### 新部件：楼层地图 · `GearsmithMap`

- `uses GearsmithMap` · `spire_maps`
- 必填 `mod_init(api: GearsmithApi) -> void`
- 必填 `generate(floor: int, seed: int, party: int) -> Dictionary`

### 绘图命令

- 新增 `9 FIG id frame x y sx sy turn r g b a` — 武器线 figures 的一帧，脚底对齐整像素；sx 为 -1 时镜像，缩放 1 或 2 保持像素方正

## 2026-12-13 · Mod API 4

首次公开：66 个宿主函数、5 种部件、9 个绘图命令。
