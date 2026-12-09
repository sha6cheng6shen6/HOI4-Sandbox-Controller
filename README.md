# 玩家强化配置工作台 / Player Boost Configuration Workbench

《钢铁雄心 IV》的沙盒配置工具。可按国家设置加成、调整生产与资源，并自定义若干决议和全局规则，适用于单人沙盒、历史实验和联机约定玩法。

> 本项目与 Paradox Interactive、Valve 或《钢铁雄心 IV》官方开发团队无隶属、赞助或认可关系。安装包不包含游戏文件。

## 界面预览 / UI Preview

**简体中文（钢四沙盒台 v1.2.3）**
![钢四沙盒台 v1.2.3 中文界面预览](https://github.com/user-attachments/assets/44cb9d2b-a9a5-44dd-bb10-a01e04f8d2ed)

**English (HOI4 Sandbox v1.2.3)**
![HOI4 Sandbox v1.2.3 English UI Preview](https://github.com/user-attachments/assets/9925f59a-f418-4fc3-b747-c5d1c8af7532)

## 下载

前往本仓库的 [Releases](https://github.com/sha6cheng6shen6/HOI4-Sandbox-Controller/releases) 页面，下载最新版本的 `PlayerBoost-Setup.exe`；也可以下载完整归档包。发布包包含中英文指南、最终用户条款和第三方声明。

本仓库当前提供编译后的应用和发行文档，不包含配置器的 C# 源码。安装器尚未进行代码签名；Windows 可能显示“未知发布者”提示。请只从本仓库的 Releases 下载，并可用随包 SHA-256 文件核对 ZIP 完整性。

## 安装

1. 运行 `PlayerBoost-Setup.exe`，选择简体中文或 English，阅读对应的 `EULA-zh-CN.txt` 或 `EULA-en.txt` 并主动勾选同意。
2. 选择一个只包含英文和数字的安装路径。默认路径位于当前 Windows 用户的本地应用数据目录。
3. 默认关闭的 **“添加并启用到启动器当前活动播放集”** 是可选功能。不勾选时，安装器只注册模组，不修改播放集；之后可自行在 Paradox 启动器启用。勾选时，安装器会先备份 `launcher-v2.sqlite`，再把模组加入并启用在当前活动播放集。
4. 如果使用 Paradox 启动器，通常保留安装器默认的“启动器用户数据目录”和“模组目录”即可。如果使用懒狗等便携式/自定义启动器，请在安装器中将用户数据目录选到该启动器的钢四配置目录（其中应有 `launcher-v2.sqlite`），并将模组目录选到该启动器实际扫描的模组库。懒狗通常可以选择 `...langou123hoi4` 作为用户数据目录，并选择其 `data\mod-download-locations.json` 中配置的自定义模组库。
5. 如启用播放集集成，请先退出游戏及启动器，并确保已创建活动播放集。数据库备份会保存在原数据库旁边。如果数据库不可写，安装器仍会完成模组安装，并提示你手动启用。安装器不会主动关闭其他玩家强化模组；启用前请检查播放集，避免多个强化版本叠加。
6. 安装完成后，从桌面快捷方式打开配置工作台。选择强化对象、调整参数并点“保存并生成模组”。如果安装时没有选择自动启用，请在启动器中启用生成的模组。

升级时选择原安装目录，安装器会尝试沿用已有的 `last.xml` 配置。请先关闭游戏和配置工作台。重新生成配置后，重启游戏加载更改。

## 配置对象

- **当前操控国家**：加成跟随玩家控制的国家。纯 observe 时保留最后操控国家；重新操控另一国家后转移。
- **全部国家**：所有国家使用同一组常驻加成，适合观察 AI 对局。
- **指定国家标签**：例如 `SOV,FIN`。可以为每个国家分别设置参数；切换标签时工作台保留各自数值。

指定国家方案包含各国的常驻加成、装备可靠性、训练倍数和首次首都资源；不包含建设/核心化等决议或开局地图外工厂奖励。核打击规则是全局设置，不随国家标签切换。游戏中的实际结果还受版本、单位定义、地形、其他模组和引擎上限影响。

## 功能分类

145 项参数分为 18 个功能集：陆军攻击、防御与突破；陆军行军、补给与组织；海军交战；海军航程、登陆与损耗；空军任务与性能；经验与指挥；学说精通；征兵、训练与人力；装备可靠性；生产效率；工厂与建设；资源与燃油；首都建设决议；政治事务；占领与傀儡治理；科研与特殊项目；领土决议；核打击规则。

点击参数可查看用途、数值方向、示例和范围。常见口径：`+100%` 是额外增加基础值的 100%，单独计算时通常为基础的 2 倍；`-90%` 是减少 90%；训练倍数 `1` 为原速；战斗宽度减少 `0` 为无变化，最高可设为减少 90%。各项仍受游戏修正叠加和规则影响。

### 工厂、船坞与资源

地图外民工、军工和船坞可通过各自决议反复增加，不占州建筑槽。首都资源按资源类型分别填写；国家首次获得强化时，设定数量会直接加到该国首都州，不需要资源决议或政治点，每国发放一次。资源属于州，首都州易手时资源也可能被夺走。首次领取后再改数量不会自动补发。煤炭等资源只有在当前游戏或模组定义了对应资源时才有效。

### 一次性决议与永久效果

首都设施、突破点和占领地核心化等功能通过游戏内决议使用。部分决议每国仅能使用一次；重新生成模组不会重置已写入存档的使用标记。首都基础人口投资与核打击人口损失会改变存档中的州人口；核打击人口规则对所有国家生效。核武器、核心化和人口相关效果可能不可逆，请先备份存档。常规战斗造成的基础人口损失不包含在本工具中。

## 方案与联机

- **导入方案**：在导入窗口拖入 XML，或点击选择文件。导入只载入参数，不会自动生成或启用模组。
- **导出方案**：保存 XML，便于备份或分享。
- **另存为新版本**：创建独立的单套参数模组，不覆盖已有版本。此入口不合并多国独立配置。
- **联机说明**：所有联机玩家均需拥有并启用本 Mod，且游戏版本、加载顺序与**修改数值必须完全一致**；**强烈建议**由一人（房主）修改并生成 Mod 后，直接将生成的 Mod 文件夹（如 `PBU_Custom` 及 `PBU_Custom.mod`）打包发送给其余联机玩家放入各自 `mod` 目录开启，以减少手动填写失误和联机不同步（仅发送 XML 方案还不够，接收者需要生成对应模组）。

## 兼容性

本工具兼容《钢铁雄心 IV》**`1.20.*` 及以下版本**（注：煤炭、特殊项目、热核产线等较新版本引入的特性需视当前运行的游戏版本而定），以及绝大多数常见常规 Mod；**完美兼容《56之路》（The Road to 56）**。对于大幅重做底层机制的大型 Mod（如《烈焰升腾 / The Fire Rises》《千禧黎明 / Millennium Dawn》等），不保证所有参数均有效。煤炭等扩展资源、装备可靠性分类、核袭击脚本以及模组自定义规则均依赖当前游戏/模组定义；更新游戏或更改模组组合后，请检查错误日志并先用备份存档验证。

## 文件与隐私

程序在本机处理配置，不提供账户、遥测或自动更新服务。安装器会写入所选程序目录、注册生成的本地模组，并创建桌面快捷方式。只有主动勾选播放集集成时，安装器才会修改启动器数据库；修改前会创建数据库备份。排错日志可能包含本地文件路径，公开日志前请先检查并遮盖个人路径。

## 常见问题

**模组已安装但启动器里没启用？** 安装时未勾选播放集集成时，这是预期行为。打开启动器，在当前播放集中启用“玩家强化 - 自定义版”或“玩家强化 - 各国独立配置版”。

**改了参数但游戏没变化？** 点“保存并生成模组”，确认启动器启用的是对应版本，然后重启游戏。指定国家标签模式生成的是各国独立配置版。

**找不到自动加入播放集选项或注入失败？** 选项默认关闭。若主动启用，请关闭游戏和启动器，并确认本机 Paradox 启动器数据库存在且已有活动播放集。失败时查看错误提示；安装器在写入过程失败会尝试从旁边的备份恢复数据库。

**分享给朋友后数值不同？** 分享生成的模组目录或压缩包，并核对游戏版本、加载顺序与其他强化模组；只分享 XML 不会自动把模组装入启动器。

## 开发时间线与测试状态

首发原型始于约 6 个月前（2026 年 6 月），经历多轮迭代（2026 年 9–11 月逐步扩展多国与功能），于 **2026 年 12 月 9 日** 发布 `v1.2.3` 全面改版；经过**大量个人单机实验和少量联机实验**，目前运行较为稳定。

## 条款与反馈

使用前请阅读随包的 [简体中文条款](EULA-zh-CN.txt) 或 [English terms](EULA-en.txt)。条款不是法律意见，也不能排除当地法律规定不得排除的消费者权利。问题反馈请通过仓库 [Issues](https://github.com/sha6cheng6shen6/HOI4-Sandbox-Controller/issues) 提交；请勿上传包含私人路径或存档内容的日志。

---

# Player Boost Configuration Workbench

A sandbox configuration utility for *Hearts of Iron IV*. Set country-specific modifiers, tune production and resources, and configure selected decisions and global rules for sandbox games, alternate-history experiments and agreed multiplayer setups.

> This is an independent community project. It is not affiliated with, sponsored by or endorsed by Paradox Interactive, Valve, or the official *Hearts of Iron IV* development team. The installer does not include game files.

## Download

Visit the repository [Releases](https://github.com/sha6cheng6shen6/HOI4-Sandbox-Controller/releases) page and download `PlayerBoost-Setup.exe` or the complete archive. Each release includes Simplified Chinese and English guides, end-user terms and third-party notices.

This repository currently distributes the compiled application and release documents; it does not include the configurator's C# source code. The installer is not code-signed, so Windows may show an unknown-publisher warning. Download only from this repository's Releases page. Use the supplied SHA-256 file to verify the archive if desired.

## Installation

1. Run `PlayerBoost-Setup.exe`, choose Simplified Chinese or English, read the corresponding end-user terms and actively check the acceptance box.
2. Choose an installation path containing only ASCII letters and numbers. The default is under the current Windows user's local application data folder.
3. **Add and enable in the launcher's active playset** is optional and unchecked by default. When left unchecked, setup registers the mod but does not change a playset; enable the mod manually in the launcher. When checked, setup first backs up `launcher-v2.sqlite`, then adds and enables the mod in the currently active playset.
4. For the Paradox launcher, the default “Launcher data folder” and “Launcher mod folder” are normally correct. For Langou or another portable/custom launcher, set the data folder to its HOI4 profile (the folder containing `launcher-v2.sqlite`) and the mod folder to the library that launcher actually scans. For Langou, this is usually the custom mod library configured in `data/mod-download-locations.json`.
5. For playset integration, close the game and launcher and make sure an active playset exists. The database backup is stored beside the original database. If the database is unavailable or not writable, setup still installs the mod and tells you to enable it manually. Setup does not automatically disable other Player Boost mods; review the playset to avoid stacking multiple versions.
6. Open the desktop shortcut, choose a target mode, edit values and select **Save & Generate Mod**. If automatic playset integration was not selected, enable the generated mod in the launcher.

For an upgrade, select the existing installation folder. Setup attempts to preserve the existing `last.xml` configuration. Close the game and workbench first. Restart the game after generating changes.

## Target Modes

- **Player's country**: modifiers follow the country controlled by the player. In observe mode, the last player-controlled country is retained; taking control of another country transfers the effect.
- **All countries**: every country receives the same permanent modifier set, useful for observing AI-only games.
- **Selected country tags**: enter tags such as `SOV,FIN` and configure each country independently. Values are retained when switching between tags.

Country-specific profiles include permanent modifiers, equipment reliability, training multiplier and starting capital resources. They do not include construction/core decisions or starting off-map factory rewards. Nuclear rules are global and do not change with the selected country. Actual outcomes depend on game version, unit definitions, terrain, other mods and engine limits.

## Feature Sets

The workbench contains 145 parameters in 18 feature sets: land attack, defense and breakthrough; land movement, supply and organization; naval combat; naval range, invasions and attrition; air missions and performance; experience and command; doctrine mastery; recruitment, training and manpower; equipment reliability; production efficiency; factories and construction; resources and fuel; capital development decisions; political affairs; occupation and subjects; research and special projects; territorial decisions; and nuclear rules.

Select a parameter to see its purpose, direction, example and range. Common scales: `+100%` adds 100% to the base modifier and is typically 2x before other modifiers; `-90%` reduces it by 90%; training multiplier `1` is normal speed; combat-width reduction `0` means no change, up to a 90% reduction. Game rules and stacked modifiers still apply.

### Factories, Dockyards and Resources

Off-map civilian factories, military factories and dockyards can be added repeatedly through their respective decisions without using state building slots. Capital resources are configured separately by resource type. When a country first receives the modifier, the configured amount is added directly to its capital state; no resource decision or political power is required, and the grant occurs once per country. Resources belong to the state and may be captured if it changes hands. Editing the amount after the first grant does not issue it again. Coal and other extended resources work only when defined by the active game or mod.

### One-Time Decisions and Permanent Effects

Capital infrastructure, breakthrough points and state core decisions are accessed in-game. Some decisions are limited to once per country; regenerating the mod does not reset flags already written to a save. Capital base-population investments and nuclear population losses change state population in the save. Nuclear population rules apply to all countries. Nuclear, coring and population effects can be irreversible; back up saves first. Conventional-combat base-population loss is not included.

## Schemes and Multiplayer

- **Import**: drop an XML file into the import window or browse for it. Import loads values only; it does not generate or enable a mod.
- **Export**: save an XML scheme for backup or sharing.
- **Save as a new version**: create a separate single-profile mod without replacing existing versions. This option does not merge country-specific profiles.
- **Multiplayer**: Every player in a multiplayer session must have this mod installed and enabled with the exact same configured values, game version, and load order. **Recommended**: have one player (the host) configure and generate the mod, then zip and send the generated mod files (e.g., `PBU_Custom` and `PBU_Custom.mod`) directly to the remaining players to place in their `mod` folder and enable—reducing manual entry mistakes and desyncs (an XML scheme alone does not install the mod; recipients would otherwise need to generate it).

## Compatibility

The tool is compatible with *Hearts of Iron IV* **`1.20.*` and earlier versions** (note: features introduced in newer patches such as coal, special projects, and thermonuclear lines depend on the running game version), as well as almost all standard mods, with **full compatibility for The Road to 56**. Major total-conversion overhauls that heavily rework core mechanics (such as *The Fire Rises* or *Millennium Dawn*) are not guaranteed to have every parameter take effect. Extended resources such as coal, equipment-reliability categories, nuclear raid scripts, and custom rules depend on definitions in the active game/mod; after changing game or mod versions, check error logs and test with a backed-up save.

## Files and Privacy

Configuration is processed locally. The software has no account, telemetry or automatic-update service. The installer writes to the selected application folder, registers the generated local mod and creates a desktop shortcut. It accesses the launcher database only when playset integration is explicitly selected, and creates a backup before writing. Troubleshooting logs may include local file paths; review and redact them before sharing publicly.

## Troubleshooting

**The mod is installed but not enabled.** This is expected if playset integration was left unchecked. Enable “Player Boost - Custom” or “Player Boost - Country Profiles” in the active launcher playset.

**Changes do not appear in game.** Select **Save & Generate Mod**, verify that the launcher has the corresponding generated version enabled, then restart the game. Selected-country mode generates the country-specific version.

**Playset integration is missing or fails.** The option is off by default. To use it, close the game and launcher and make sure the launcher database and an active playset exist. Follow the error message; if a database write fails, setup attempts to restore its adjacent backup.

**A shared setup behaves differently on another PC.** Share the generated mod folder/archive and verify game version, load order and other active Player Boost versions. Sharing XML alone does not install a mod in the launcher.

## Timeline & Testing

The initial prototype began about 6 months ago (June 2026), went through multiple iterations (progressively expanding multi-country support and features between September and November 2026), and received a full overhaul in `v1.2.3` on **December 9, 2026**. Backed by **extensive solo playtesting and limited multiplayer testing**, it is currently relatively stable.

## Terms and Feedback

Read the included [Simplified Chinese terms](EULA-zh-CN.txt) or [English terms](EULA-en.txt) before use. These terms are not legal advice and do not remove consumer rights that local law makes non-waivable. Report issues through [GitHub Issues](https://github.com/sha6cheng6shen6/HOI4-Sandbox-Controller/issues). Do not upload logs containing private paths or save contents.
