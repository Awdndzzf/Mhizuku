# Mhizuku
ch：基于shizuku的ksuui版本
Mhizuku
基于 Shizuku 13.6.0 深度定制的 Android 特权服务框架。保留 Shizuku 的服务端与 API 兼容性（应用仍按 moe.shizuku.api 接入），管理端界面、激活流程、运行日志与视觉全部重写。

包名：moe.shizuku.privileged.api
版本：13.6.0_By_Shizuku（versionCode 1360）
兼容：minSdk 24 / targetSdk 36 / compileSdk 37
签名：release 自签名，可覆盖安装
一、它是什么
Shizuku 的原理是借 root 或 ADB 起一个驻留的 shell 权限进程，其他应用通过 binder 调用它来间接获得 shell（uid 2000）权限，无需 root。Mhizuku 在此之上做了三件事：

激活彻底就地化：不再跳转原版 Starter/PairingTutorial 页面，配对、握手、端口连接、服务拉起全在一个终端页里逐行输出。
视觉换成 Miuix（KernelSU 风格）+ 液态玻璃悬浮底栏。
加了一套可视化的命令审计：哪个应用、什么时候、通过 shell 还是 transact 调了什么，全部落盘可查。
二、功能
1. 三种激活方式
方式	前提	流程
ROOT	设备已 root，且有 su	Shell 以 root 执行 startAdbInternal，等待 binder 上线
无线调试	Android 11+（配对码）/ 更低版本（探测 5555 端口）	配对 → 目标端口连接 → 下发拉起命令 → 等 binder
有线 ADB	电脑已 adb tcpip 或已开 5555	直连 5555
激活页特性：

figlet ASCII Mhizuku logo 作为日志列表首项
中文逐行日志，12sp 等宽，[执行] / [i] / [!] / [Wait] / [✓] 分级着色
全选长按复制（SelectionContainer）
每一步动作都显式写出，例如 [执行] setprop ctl.restart adbd
不显示"上次用什么方式"之类的历史提示（用户不需要）
2. 连接重试策略
端口连接是一次尝试 → 等结果 → 失败才重启再试，不是连发：

下发一次 startAdbInternal
原地轮询 pingBinder 最多 8 秒，起来即成功
未起来 → 判失败 → setprop ctl.restart adbd 重启 adb 服务
等目标端口恢复（最多 15 秒，每 3 秒打印 [Wait] 等待端口恢复 … Ns）
端口恢复后再发起下一次，最多 10 次
10 次仍失败 → 提示稍后再试 / 重开无线调试
服务端已就绪时随时打 [✓] 运行成功，即将返回主页 并返回主页。

3. 自动重连
服务进程掉线后由 binderDeadListener 触发，延迟 1.5 秒重连，沿用上一次成功的方案（上次 ROOT 就 ROOT，上次 ADB 就用同一端口）。开关关闭时不重连。

4. 运行日志（命令审计）
服务端 CommandGuard 在 shell 进程侧记录每次调用，落到：

/sdcard/Android/data/moe.shizuku.privileged.api/files/command_log.jsonl
记录字段：t（时间）、proc、uid、pkg、cmd、dir、result。

覆盖三种入口：

newProcess：普通 Runtime.exec 类调用
logStdin：交互式 shell 写入的命令
logTransact：Service.transactRemote 原样转发的 binder 调用（rish 走这条），记成 proc=transact、cmd=transact <descriptor>#<code>
规则：

管理器自身（moe.shizuku.privileged.api）的调用不记录，避免日志被自身刷屏
含 pm uninstall / disable / suspend / hide / clear 且指向自身的命令直接拦截并抛 SecurityException
其余命令记录后放行
管理端"运行日志"页：

应用级列表（图标、名称、条数、最近一条命令摘要）→ 点进看该应用记录
详情底部弹窗：命令卡与"脚本返回"卡都包 SelectionContainer，可长按复制
应用被卸载后回退到 files/appcache/ 里缓存的名字、版本、图标
支持刷新、清空
5. 调试日志 logs.json
除命令审计外，应用自身运行日志（含未捕获异常栈）写在：

/sdcard/Android/data/moe.shizuku.privileged.api/files/logs.json
JSON 结构：app / session / package / device / updatedAt / entries[]，最多 600 条，落盘走后台单线程 + 400ms 合并写入。

崩溃时除了记录栈，还会尝试 800ms 后自动拉起界面。设置页的"运行日志 logs.json"卡片点按复制文件内容（超长时只复制末尾最新 6 万字，避免剪贴板 binder 溢出闪退）。

6. 授权
授权弹窗：始终允许 / 仅此一次 / 拒绝
"始终允许"会真正把授权写入 AuthorizationManager（修复了旧版只回执不落库、导致反复弹窗的漏洞）
仅此一次不落库，下次仍询问
7. 界面
首页 / 命令终端 / 授权管理 / 运行日志 / 设置 五页 HorizontalPager
翻页动画为非线性平移：横向位移随进度衰减 p * (1 - 0.45p)，叠加轻微缩放与淡入淡出
液态玻璃悬浮底栏（com.liquidglass.java.miba）：直接 addContentView 挂到窗口层，左右 16dp、底部 24dp + 导航栏 inset，才能正确抓宿主窗口背景做折射/模糊；打开弹窗时 220ms 渐隐
弹窗体系：底部 ModalBottomSheet、25dp 圆角、25dp 内边距、下滑关闭带动画；标题与内容 15dp 间距，按钮之间 10dp；次按钮配色 #F2F2F7 / #1B1B1F，危险操作 #E64340
三、目录结构
shizuku/
├── api/                     服务端与公共 API
│   ├── server/              驻留服务进程（含 Service.transactRemote）
│   ├── server-shared/       CommandGuard 等共享逻辑
│   ├── aidl/                binder 接口定义
│   └── shared/              常量、Starter 内部命令
├── manager/                 管理器 UI（Compose + Miuix）
│   ├── libs/miba.jar        液态玻璃库（133 个类）
│   └── src/main/java/moe/shizuku/manager/
│       ├── ActivateActivity.kt      就地激活终端
│       ├── MainActivity.kt          主界面、底栏、弹窗、转场
│       ├── ui/MhizukuFloatingBar.kt 底栏窗口层挂载
│       ├── ui/MhizukuDialogs.kt     底部弹窗与按钮
│       ├── ui/MhizukuLog.kt         运行日志页
│       ├── ui/MhizukuCommand.kt     命令终端页
│       ├── log/CommandLog.kt        命令日志读写
│       ├── utils/Logs.kt            logs.json
│       └── utils/AppBadge.kt        应用名/版本/图标缓存
├── starter/                 拉起服务的入口（root / adb）
├── rish/                    终端里以 shell 权限执行的 rish
└── shared/                  通用工具
四、构建
环境要求：

JDK 21
Android SDK Platform 37 + Build-Tools 37.0.0
Gradle 8.14
export JAVA_HOME=/path/to/jdk-21
export ANDROID_HOME=/path/to/android-sdk
cd shizuku
gradle :manager:assembleRelease
产物：manager/build/outputs/apk/release/mhizuku-v13.6.0_By_Shizuku-release.apk

已知坑：

必须联网。加 --offline 会在 :manager:produceReleaseComposeMapping 因 composeMappingProducerClasspath 未缓存而失败。
内存按 gradle.properties 里的 -Xmx2048m -XX:MaxMetaspaceSize=768m 保留，改成 1000m 会显著拖慢甚至反复失败。
R8 已是快速模式（android.enableR8.fullMode=false）。R8 阶段耗时 6–12 分钟，建议 tmux 跑并把日志重定向到文件。
编译中断不要 clean，直接原样重跑，走增量。
五、使用
安装 APK 并打开，进入激活页
选择激活方式：
有 root：选 ROOT
Android 11+：开发者选项里打开"无线调试"，选无线 → 输配对码 → 等日志跑完
没有无线调试：手机连电脑，电脑执行 adb tcpip 5555，再选有线
日志出现 [✓] 运行成功，即将返回主页 即激活完成，服务会常驻
在"授权管理"里给需要用的应用授权，第三方应用即可通过 Shizuku API 获得 shell 权限
需要查审计：进"运行日志"，按应用查看每条命令和返回值；需要排查崩溃：设置页复制 logs.json
六、声明
本项目为 Shizuku（RikkaApps，Apache-2.0）的个人改版，仅用于本地设备管理与调试场景。shell 权限等同于设备最高管理权限，请勿安装来路不明的第三方应用、勿把日志或 rish 交付给不可信程序。
