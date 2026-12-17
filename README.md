# GEARSMITH Mods · 装备大师模组

> **This repository has moved to [DLHTX/gearsmith-mods](https://github.com/DLHTX/gearsmith-mods).** I forgot the password of this account, so new updates go there. This copy is no longer updated.
>
> **仓库已迁到 [DLHTX/gearsmith-mods](https://github.com/DLHTX/gearsmith-mods)。** 突然忘了这个账号的密码，所以迁了过去，以后的更新都在那边，这里不再更新。

[English](#english) · [中文](#中文)

---

## English

Official mods for [GEARSMITH](https://store.steampowered.com/app/5467120/) with their full source and
reference art, plus everything an AI coding agent needs to make new ones.

The game itself is closed source. This repository holds only what a mod author needs: the mod API,
examples, AI skills, and the mods we publish.

### What is here

| path | what |
| --- | --- |
| `mods/` | official mods, full source. Each has `reference/` with its design record and reference art. |
| `mods/monkey-king/` | Monkey King: Ruyi Staff weapon line, hero skin, Cymbal Fiend, Tightband school, Cymbal Trial. [On the Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3843355059). |
| `mods/sandbox-bolt/` | Ember Bolt: the smallest script mod, with a hand-made two-map challenge. |
| `community/` | mods from other authors, one folder each, added by pull request. |
| `.claude/skills/` | skills for AI agents (Claude Code, Codex and others that read `SKILL.md`). |
| `docs/api-reference.en.md` | every sandbox function and hook. |
| `docs/api-changelog.en.md` | which game update opened which API, newest first (updated automatically). |
| `sdk/`, `schemas/` | the API as `.sgd` stubs and JSON; JSON Schema for manifests. |
| `tools/request-api.py` | ask us for an API the mod needs but the game does not have yet. |

### Make a mod with an AI agent

1. Clone this repository and open it in your agent. Claude Code reads `CLAUDE.md` and
   `.claude/skills/` by itself; point other agents at `AGENTS.md`.
2. Describe the mod you want. The agent starts from the `make-a-mod` skill: design first, then art,
   manifest, scripts and tests, using `gearsmith-mod-api`, `character-sprites`, `map-craft`,
   `pixel-style` and `outdoor-craft` where needed.
3. The agent checks the mod with the game itself (game 1.0.3 or later), no source code needed:

   ```
   GEARSMITH.exe --headless -- --mod-check=C:/path/to/your-mod --mod-check-out=C:/path/to/report.json
   ```

   It validates everything, builds each challenge's first map and writes a JSON report.
4. Play it: `GEARSMITH.exe -- --mod=C:/path/to/your-mod`, or copy the folder (without `reference/`)
   into `%APPDATA%\Godot\app_userdata\GEARSMITH\mods\` and press R on the in-game Mods page. Play with
   keyboard and mouse and with a gamepad. The demo cannot load mods.
5. If the API lacks something, the agent sends a request with `tools/request-api.py`. We read every
   request when we plan the next API version.
6. Publish from the game: Mods page, select your mod, "Upload to Workshop". It goes up private;
   make it public on its Steam page when it is ready.

The in-game Mods page has a "Make mods with AI" entry that opens this repository.

### Licence

- Scripts, manifests, string tables, docs and skills: MIT (`LICENSE`).
- Art and audio under `mods/*/assets/` and `mods/*/reference/`: CC BY-NC 4.0 (`LICENSE-ASSETS`).
  Use them in free mods for GEARSMITH with credit; do not sell them.
- Community mods carry their own licence in their folder.

---

## 中文

[装备大师 GEARSMITH](https://store.steampowered.com/app/5467120/) 的官方模组，带完整源码和参考图，
还有让 AI 帮你做模组需要的全部材料。

游戏本身不开源。这个仓库只放做模组需要的东西：模组接口、示例、给 AI 用的 skill，以及我们发布的模组。

### 仓库里有什么

| 路径 | 内容 |
| --- | --- |
| `mods/` | 官方模组的完整源码。每个模组都有 `reference/`，放设计记录和参考图。 |
| `mods/monkey-king/` | 孙悟空：金箍棒武器线、孙悟空皮肤、金铙妖、紧箍流派、金铙试炼。[创意工坊页面](https://steamcommunity.com/sharedfiles/filedetails/?id=3843355059)。 |
| `mods/sandbox-bolt/` | 余火法弹：最小的脚本模组，带两张手搭地图的挑战。 |
| `community/` | 其他作者的模组，每个一个文件夹，用 Pull Request 加进来。 |
| `.claude/skills/` | 给 AI 用的 skill（Claude Code、Codex 等会读 `SKILL.md` 的工具）。 |
| `docs/api-reference.zh.md` | 沙盒里能用的全部函数和钩子（英文版 `api-reference.en.md`）。 |
| `docs/api-changelog.zh.md` | 每次游戏更新开放了哪些接口，最新的在最上面（自动更新）。 |
| `sdk/`、`schemas/` | 接口的 `.sgd` 存根和 JSON；清单的 JSON Schema。 |
| `tools/request-api.py` | 模组需要、游戏还没有的接口，用它告诉我们。 |

### 用 AI 做模组

1. 克隆本仓库，用 AI 打开。Claude Code 会自己读 `CLAUDE.md` 和 `.claude/skills/`；别的工具让它先读 `AGENTS.md`。
2. 说出你想做的模组。AI 从 `make-a-mod` 开始：先写设计，再做图、写清单、写脚本、测试，需要时读
   `gearsmith-mod-api`、`character-sprites`、`map-craft`、`pixel-style`、`outdoor-craft`。
3. AI 直接用游戏本体检查模组（需要游戏 1.0.3 及以后），不需要源码：

   ```
   GEARSMITH.exe --headless -- --mod-check=C:/你的模组目录 --mod-check-out=C:/report.json
   ```

   它会用游戏的加载器检查全部内容，把每个挑战的第一张地图真的生成一遍，结果写成 JSON。
4. 试玩：`GEARSMITH.exe -- --mod=C:/你的模组目录`，或者把模组文件夹（不含 `reference/`）复制到
   `%APPDATA%\Godot\app_userdata\GEARSMITH\mods\`，在游戏标题页「模组」里按 R 重新扫描。
   键鼠和手柄各玩一遍。试玩版不能加载模组。
5. 接口不够用时，AI 用 `tools/request-api.py` 提交请求。我们规划下一版接口时会逐条看。
6. 在游戏里发布：「模组」页选中你的模组，点「上传到创意工坊」。先传成仅自己可见，准备好了再到 Steam
   条目页改成公开。

游戏的「模组」页左上角有「用 AI 做模组」，点开就是这个仓库。

### 许可

- 脚本、清单、字符串表、文档和 skill：MIT（`LICENSE`）。
- `mods/*/assets/` 和 `mods/*/reference/` 里的美术和音效：CC BY-NC 4.0（`LICENSE-ASSETS`）。
  可以署名后用在装备大师的免费模组里，不能拿去卖。
- 社区模组的许可写在各自的文件夹里。
