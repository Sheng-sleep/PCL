# PCL Round 修改版

第三方基于 [Plain Craft Launcher (PCL)](https://github.com/Meloong-Git/PCL) 独立进行二次创作的修改版，**并非 PCL 官方发布**。原作者：龙腾猫跃，赞助链接：https://meloong.com/afd/a/LTCat

## 许可证

遵循仓库内 `LICENCE`（《PCL 分发有限许可》及合理使用指南）的重度使用要求：

- 名称以 Plain Craft Launcher (PCL) 为基础并带第三方后缀（PCL Round 修改版）；
- 关于页首位给出龙腾猫跃署名与赞助链接；
- 公开源代码，继续使用 `LICENCE` 作为指南；
- 保留正版购买劝导与赞助劝导逻辑；
- 界面主要色相保持蓝色，不含与赞助解锁类似的功能或表现。

## 本修改版改了什么

- 显示名 / 窗口标题 / 程序集 Title、Product 改为「PCL Round 修改版」；
- 关于页首位新增二次创作声明卡片（署名 + 赞助原作者按钮）；
- 启动页新增 Round 专属欢迎横幅（蓝色渐变）；
- v2 深蓝夜空风界面：主背景深海军蓝→午夜蓝夜空渐变、顶栏深蓝渐变（色相 220，仍为蓝色），左侧栏与卡片保持浅色底保证文字可读；
- 启动页星空大横幅（渐变夜空 + 星点 + 月亮 + 发光标题「欢迎回来，Round！」），启动按钮亮蓝发光光晕；
- 卡片圆角 12、阴影加强，按钮圆角加大；联机页创建/加入卡片与关于页横幅同步夜空发光风格；
- GitHub Actions 产物名改为 `PCL-Round-...`。

未改动的内部标识（避免破坏兼容）：程序集名 `Plain Craft Launcher 2`（exe 文件名不变）、根命名空间 `PCL`、单例互斥锁名、注册表文件夹名、更新相关路径。注意：因此本修改版与官方版不能同时运行（共用单例锁），且开源版不含官方更新功能（检查更新会提示该版本不包含更新功能）。

## 拿到 exe 的方法

### 方法一：GitHub Actions 云端编译（推荐，不用装 VS）

1. 在 GitHub 新建一个**公开**仓库（许可证要求公开源码），把本目录全部文件推上去（注意包含 `MeloongCore` 子模块内容；用 `git clone --recurse-submodules` 拉的源码直接推送即可，如子模块以 gitlink 形式存在需确保其指向可公开访问的仓库）。
2. 打开仓库的 **Actions** 页，选择 “Build PCL Round 修改版”，点 **Run workflow**（或推送到 `Plain Craft Launcher 2/**` 路径下会自动触发）。
3. 编译完成后，在该次运行页面底部 **Artifacts** 下载 `PCL-Round-Release-...`，里面就是 exe。

可选：在仓库 Settings → Secrets and variables → Actions 里添加 `CLIENT_ID`（你自己在 Azure 注册的 Microsoft 登录应用 Client ID）和 `CURSEFORGE_API_KEY`，否则微软正版登录 / CurseForge 资源搜索可能不可用（离线登录不受影响）。

### 方法二：本地 Visual Studio 编译

1. Windows 上安装 Visual Studio 2022，勾选「.NET 桌面开发」和 .NET Framework 4.8 目标包；
2. 用 VS 打开 `Plain Craft Launcher 2.sln`（确保 `MeloongCore` 子模块已拉取）；
3. 配置选 Release，生成解决方案，产物在 `Plain Craft Launcher 2\obj\Release\Plain Craft Launcher 2.exe` 附近（以 VS 输出窗口为准）。

## 说明

本修改版在 Linux 环境下完成源码修改，未做本地编译验证；首次云端编译如报错，把 Actions 日志发回来再修。

## 局域网联机（Round 修改版新增）

官方开源版的联机页依赖官方服务器下发的配置（ServerConfig），开源版拿不到，所以原本点联机就会报错。本修改版给它补了本地默认配置，让联机能跑：

- **联机模块**：首次创建/加入房间时，自动从 EasyTier 官方 GitHub Releases 下载 v2.7.2 的 Windows 包（按 CPU 架构选 x86_64 / i686 / arm64，约 40MB），解压后改名为「联机模块.exe / 联机模块 CLI.exe」。国内直连 GitHub 可能较慢，下载失败时多重试几次，或开代理后再试。
- **节点**：优先从 EasyTier 社区节点列表（uptime.easytier.cn）按负载选发现/中继节点；列表拿不到时回退到内置公共节点 `tcp://public.easytier.cn:11010` 与 `tcp://mc1.easytier.cn:55558`。公共节点是社区无偿提供的，**可用性和延迟不保证**；想稳定联机，建议自备一台有公网 IP 的服务器搭 EasyTier 节点，在「设置 → 联机 → 自定义节点」里填写（房主和加入者必须填相同节点）。
- **用法**：房主进单人游戏 → 暂停 → 对局域网开放 → 回启动器联机页「创建房间」输入端口 → 把邀请码发给朋友；朋友在联机页「加入房间」输邀请码，然后在多人游戏列表最下方进房间（离线登录不要手动输 IP）。
- **已知限制**：邀请码与官方 PCL 互通格式一致，但双方最好都用本修改版或官方版；NAT 环境太差（如双方都是对称型 NAT）时只能靠节点中继，延迟会高；联机模块版本写死为 v2.7.2，后续 EasyTier 出新版需改 `PageLinkMain.xaml.vb` 里 `BuildLocalLinkConfig` 的版本号与下载链接。
