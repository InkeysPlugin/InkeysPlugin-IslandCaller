# IslandCaller 插件

<img src="icon.png" width="96" align="right" alt="IslandCaller 图标" />

[Inkeys](https://github.com/Alan-CRL/Inkeys) 的第三方插件：在主栏上添加一个“点名”按钮，点击后通过 [IslandCaller](https://github.com/HickoryTrail/IslandCaller) 的 IpcLite 接口随机抽取学生，由 IslandCaller 显示点名结果。

- 插件 ID：`hickorytrail.islandcaller`
- 作者：AlanCRL、HickoryTrail
- 许可证：GPL-3.0（见 [LICENSE](LICENSE)）
- 仓库：https://github.com/InkeysPlugin/InkeysPlugin-IslandCaller

## 使用前提

- 已安装 ClassIsland 与 **2.1.0.4 或更高版本**的 IslandCaller，并在 IslandCaller 里开启 IpcLite。
- Inkeys 支持插件 SDK 0.2.0（插件页能看到并启用本插件）。

## 安装与启用

Inkeys 自带一份本插件的安装版（内置第三方插件）：在设置的“插件”页找到 IslandCaller，点“安装”即可，安装后的启用、卸载、升级与降级都在它的详情页里。也可以手动安装：

1. 把整个插件目录 `hickorytrail.islandcaller\` 放进 Inkeys 程序目录下的 `Inkeys\Plugin\`。
2. 在 Inkeys 设置的“插件”页的“内置插件”块里启用本插件，重启 Inkeys。本插件是内置第三方插件，不受“第三方插件”总开关影响。
3. 在设置的组件页把“IslandCaller 点名”加入主栏。

## 设置项

在插件详情页里：

| 设置项 | 说明 | 默认 |
| --- | --- | --- |
| 点名人数 | 每次点名抽取的学生人数，1 到 10 | 1 |

## 工作方式

- 点击后在插件自己的后台线程上连接 `\\.\pipe\IslandCaller.Lite`（连接最多等 100 毫秒），写入一条 JSON 请求，然后读到 IslandCaller 断开连接为止，最多等 5 秒。不会卡住 Inkeys 的主栏。
- 同一时间只有一个请求；上一个还没结束时再点会被忽略。
- 只在点名时连接，不做周期探测：IslandCaller 服务端对管道的处理很脆弱，异常连接可能让它的 IPC 服务出问题。所以按钮始终可点。
- 失败（IslandCaller 没运行、超时等）只在 Inkeys 日志里写一条警告，不弹窗。
- Inkeys 退出时取消进行中的请求。

## 从源码生成

需要 Visual Studio 2022 或更新版本（“使用 C++ 的桌面开发”，含 ARM64 / x64 / x86 生成工具）和 Inkeys 插件 SDK。SDK 仓库暂未公开，公开后这里会给出地址。

1. 把 SDK 仓库与本仓库并排放在同一目录下（`..\SDK\`）；放在别处时设置环境变量 `INKEYS_PLUGIN_SDK` 指向 SDK 根目录。
2. 打开 `IslandCaller.sln`，选择配置与平台（Win32、x64、ARM64）生成；或用命令行：

   ```
   MSBuild IslandCaller.sln -p:Configuration=Release -p:Platform=ARM64
   ```

3. 生成后的标准插件目录在 `out\<配置>\hickorytrail.islandcaller\`。三种平台都生成一遍，就是一个完整的多架构插件目录。

Release 配置使用静态运行库，分发时用它；Debug 配置依赖 VC 调试运行库，只能在开发机上加载。

调试：设置环境变量 `INKEYS_DEBUG_EXE` 指向 `Inkeys.exe`（或在工程旁新建 `Inkeys.Plugin.user.props`），按 F5 会启动 Inkeys 并从生成目录加载本插件。详见 SDK 的文档。

## 源码说明

- `src/IslandCaller.cpp`：插件本体。
- `src/NamedPipe.h`：命名管道读写，复制自 Inkeys 仓库的 `Inkeys/Inkeys/Helper/NamedPipe.h`（GPL-3.0），文件头注明了来源提交。
- `icons/call.svg`：主栏按钮图标，取自 Inkeys 原内置 IslandCaller 组件的图标 `compRollCallSingle.svg`。
- `icon.png`：插件图标（清单的 `icon` 字段，Inkeys 插件页显示），由 [IslandCaller](https://github.com/HickoryTrail/IslandCaller) 仓库的 `ICON2.png`（GPL-3.0）缩小到 256×256。
