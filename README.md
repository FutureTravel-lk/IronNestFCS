<p align="center"><a href="./README_en.md">English</a> | 中文</p>

# 铁巢重炮：火控系统增强

> 功能整合自：
>
> 1. [svr2kos2/IronNestFCS](https://github.com/svr2kos2/IronNestFCS)（v1.0.7：功能核心，支持正式版游戏）
> 2. [gxpppp/IronNestFCS](https://github.com/gxpppp/IronNestFCS)（v1.0.8：功能增强，仅支持 Demo 版游戏）

---

## 📦 最新发布

- v1.0.1：初始版本，支持正式版游戏（2026-08-10更新），包含下述功能。
- **下载与更新日志**：[GitHub Release v1.0.1](https://github.com/FutureTravel-lk/IronNestFCS/releases/tag/v1.0.1)（详细改动说明见 Release 页面）

---

## 功能介绍

- `战术雷达`：每 3 秒自动扫描战场，通过实体 Icon/Role 位掩码精准识别敌方阵营（基于 [Iron Nest DB](https://ironnestdb.com/enemies) 数据），自动排除平民、警察、友军、参照点等非敌对目标。
- `持续扫荡模式`：`Numpad 0` 切换持续扫荡——开启后新出现的敌对目标自动入队打击，已入队目标不会重复添加。面板显示 `[Sweep ON]` 状态。
- `双重标点模式`：`Numpad 5` 切换自动/手动标点——自动模式由雷达自动放 `T1-T4` 标记到地图上，手动模式保留玩家自拖。右上角雷达标题显示 `[Auto]` / `[Manual]`。
- `优先打击`：自动扫荡按优先级排序——炮兵 & FDC 指挥官（P4）→ 装甲目标（P3）→ 其他敌对（P2）。P3+ 目标自动插队到队列最前面。
- `智能跳过装填`：开火前检查炮管状态——弹药类型匹配且装药充足则跳过装弹/装药，直接调角度开火。
- `炮管强制重置`：`Numpad 7/8/9` 分别重置左炮/右炮/双炮——停止当前协程、释放所有锁、被中止任务自动放回队首重试。
- `一键打击`：点击地图右侧的目标按钮（T1\~T4）或按 `Numpad 1-4`，自动为该目标入队一次完整的打击任务。
- `双炮管任务调度`：任务进入队列后由调度器自动派给空闲炮管，一管炮打完一发自动拉取下一个任务，两管炮并行作业。
- `自动弹道解算`：读取目标的方向角与距离，自动设定装药、弹种并解算所需仰角。
- `多弹种支持`：AP / HCHE / HE / STAR / SMK，可通过控制台旁的按钮选择当前弹种；弹仓缺弹时自动到采购台购买。
- `自动击发（可选）`：通过面板上的 `Auto Fire` 开关切换是否自动完成最后的击发动作。
- `最大装药（可选）`：通过 `Max Charge` 开关可强制使用 6 号装药，适用于追求极限射程的场景。
- `状态面板`：IMGUI 窗口实时显示两管炮的当前任务、目标参数、预估仰角/装药、队列等待数、扫荡开关状态。
- `热重载开发`：火控逻辑独立成可卸载的程序集，开发时改完代码按 `F9` 即可在不重启游戏的情况下重新加载。
- `自定义唱片机（附带的独立 Mod）`：扫描 UserData/CustomRecords/ 下的音频文件（.mp3/.wav/.flac），用其内嵌封面与音频替换游戏内的 RecordDisk。

---

## 键盘快捷键

| 按键 (Numpad) |  笔记本替代  | 功能                                        |
| :-----------: | :----------: | ------------------------------------------- |
|     `F9`      |      —       | 热重载火控逻辑（开发用）                    |
|  `Numpad 0`   |  `Ctrl + 0`  | 切换扫荡（面板 `[Sweep ON]`，强制自动标点） |
| `Numpad 1-4`  | `Ctrl + 1-4` | 击发 T1-T4                                  |
|  `Numpad 5`   |  `Ctrl + 5`  | 切换自动/手动标点                           |
|  `Numpad 7`   |  `Ctrl + 7`  | 重置左炮                                    |
|  `Numpad 8`   |  `Ctrl + 8`  | 重置右炮                                    |
|  `Numpad 9`   |  `Ctrl + 9`  | 重置双炮                                    |
|  `Numpad +`   |      —       | 一键拧开所有蒸汽阀门（最大）                |
|  `Numpad -`   |      —       | 一键拧紧所有蒸汽阀门（关闭）                |

---

## 架构

工程拆分为四个程序集，核心是为**热重载**服务的宿主 / 逻辑分离设计：

|            项目             |     角色     | 说明                                                                                                                |
| :-------------------------: | :----------: | ------------------------------------------------------------------------------------------------------------------- |
|        `IronNestFCS`        | **宿主 Mod** | 稳定加载、永不重载。负责首次加载 Logic、监听 F9 触发热重载、转发生命周期回调。                                      |
| `IronNestFCS.Abstractions`  |   **契约**   | 仅含 `IFcsModule` 接口。只加载一份，是唯一能安全跨 `AssemblyLoadContext` 边界传递的类型。                           |
|     `IronNestFCS.Logic`     | **火控逻辑** | 所有高频改动的火控代码：弹道解算、任务调度、炮塔/炮管操控、UI。被装进可回收的 ALC，按 F9 卸载并重载。               |
| `IronNestFCS.CustomRecords` | **独立 Mod** | 与火控无关的场景装饰，扫描 `UserData/CustomRecords/` 下的音频文件，为每个文件克隆一张 RecordDisk 并替换音轨与封面。 |

> 热重载的关键点：Logic 程序集从内存字节加载（不锁住磁盘 dll），装进 `isCollectible` 的 `AssemblyLoadContext`；重载时先 `Shutdown`（撤销 Harmony 补丁、停止协程、清空 IL2CPP 引用）再卸载旧 ALC，最后从磁盘重新加载新版本。详见 [LogicReloader.cs](IronNestFCS/LogicReloader.cs) 与 [FSC.cs](IronNestFCS.Logic/FSC.cs) 中的注释。

---

## 安装与开发

### 前提

- .NET 6.0 SDK [官方下载地址](https://dotnet.microsoft.com/en-us/download/dotnet/6.0)
- MelonLoader [GitHub下载地址](https://github.com/LavaGang/MelonLoader/releases/tag/v0.7.3)
- 为游戏安装 MelonLoader（Windows）
  > 1.  双击 MelonLoader-Installer.exe 打开
  > 2.  选择扫描出的对应游戏进行安装
  > 3.  成功后启动游戏一次，使MelonLoader下载相关资源
  >
  > 游戏启动时会显示MelonLoader控制台，若要不显示，请修改游戏根目录下 `./UserData/Loader.cfg` 的 `hide_console = true`
  >
  > 注：网络环境需自行解决

### 安装

1. 从 [GitHub Releases](https://github.com/IronNestFCS/IronNestFCS-enhanced/releases/tag/v1.0.1) 下载最新版本
2. 解压后将以下**目录**复制到游戏根目录即可

> `/Mods`
>
> `/UserLibs`
>
> `/UserData`

### 开发

#### 配置游戏路径

1. 各 `.csproj` 通过 `GameDir` 属性定位游戏目录下的 `MelonLoader` 程序集。请把 [Directory.Build.props](Directory.Build.props) 里的 `GameDir` 改成你本机的游戏安装路径：

```xml
<GameDir>\SteamLibrary\steamapps\common\Iron Nest Heavy Turret Simulator</GameDir>
```

2. 使用 下方命令 构建项目

```bash
dotnet build IronNestFCS.sln -c Release
```

构建项目的同时，会自动将 `*.dll` 文件复制到游戏根目录的相关目录下，无需手动复制构建产物。

构建产物信息

|            项目             |     角色     | 游戏内路径                                    |
| :-------------------------: | :----------: | --------------------------------------------- |
|        `IronNestFCS`        | **宿主 Mod** | `/Mods/IronNestFCS.dll`                       |
| `IronNestFCS.Abstractions`  |   **契约**   | `/UserLibs/IronNestFCS.Abstractions.dll`      |
|     `IronNestFCS.Logic`     | **火控逻辑** | `/UserData/IronNestFCS/IronNestFCS.Logic.dll` |
| `IronNestFCS.CustomRecords` | **独立 Mod** | `/Mods/IronNestFCS.CustomRecords.dll`         |

第三方依赖信息

|                        依赖                         |          用途           | 说明                            |
| :-------------------------------------------------: | :---------------------: | :------------------------------ |
|      [CSCore](https://github.com/filoe/cscore)      | 音频解码 (mp3/wav/flac) | 仅 CustomRecords 使用，纯托管库 |
| [TagLibSharp](https://github.com/mono/taglib-sharp) |    音频标签/封面读取    | 仅 CustomRecords 使用，纯托管库 |

---

## 许可

MIT License

---

## 免责声明

本 Mod 为非官方的第三方 Mod，与游戏开发商无关，仅用于学习、研究和非商业用途。作者不承担任何责任或损害，使用风险自负。
