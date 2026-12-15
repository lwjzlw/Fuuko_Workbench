# 风子工作台

Windows 上的个人工具入口。电脑里零零散散的本地小工具（这里叫「工作台」）都可以收进来，在同一个窗口里打开、切换、关掉。

各个工具都是独立项目，可以单独运行。风子工作台负责发现和启动它们。

## 功能

- **首页**：常用的、最近用过的、正在运行的都摆在首页，其余按分类放好。
- **标签页**：网页类工具可以直接在风子工作台的标签页里打开，也能单独开窗口。
- **快速打开**：`Ctrl+K` 搜名字直接打开，`Alt+数字` 切换标签页。
- **管理**：扫描文件夹找工作台，或者手动导入一个 `workbench.json`；分类、隐藏、看运行状态、关服务都在这里。
- **小细节**：浅色、深色或跟随系统；在左上角头像上连点五下，可以改名字和头像。

## 已有的工作台

- **[模型工作台（Model Workbench）](https://github.com/lwjzlw/Fuuko_ModelWorkbench)**：Windows 本机多模型 AI 工作台，把多家 API 与本机 CLI（Claude Code、Codex、Antigravity、Kimi Code、DSH）收进同一窗口，带长期记忆、工作地图与可选手机遥控。下载后可直接启动，详细配置可交给仓库里的 AI 技能自动完成。
- **[会议助手（Meeting Workbench）](https://github.com/lwjzlw/Fuuko_MeetingWorkbench)**　独立的 Windows 录音录屏工具。支持腾讯会议和 Zoom、双语字幕、演示画面识别和带时间戳的纪要。可单独运行，也可在风子工作台 0.5.1 及以上版本的标签页内录制。[下载会议助手](https://github.com/lwjzlw/Fuuko_MeetingWorkbench/releases/latest) · [让 AI 帮你配置](https://github.com/lwjzlw/Fuuko_MeetingWorkbench/blob/main/skills/meeting-setup/SKILL.md)
- **[HBR 研究室](https://github.com/lwjzlw/Fuuko_HBR)**：《炽焰天穹》本地工具，用于记 box、导出 box 图、排轴与查 Boss 资料。

把这些工具放在与风子工作台同级的目录里，再到「管理」里点「保存并扫描」，就能将它们加到首页。

## 开始使用

需要 Python 3.10 以上，不用装任何第三方包。

```powershell
python -B fuuko_app.py
```

地址是 `http://127.0.0.1:17800`。构建过独立窗口程序就会在桌面窗口里打开，没构建就自动用默认浏览器。

第一次打开首页是空的，去「管理」里加工作台：

1. 在「扫描目录」填上放工作台的文件夹（默认会扫描风子工作台所在目录的上一级），点「保存并扫描」；
2. 或者在「导入说明文件」里粘贴某个工作台的 `workbench.json` 路径。

运行数据默认放在 `%LOCALAPPDATA%\Fuuko`（也可用 `--data-dir` 或环境变量 `FUUKO_DATA` 指定）。

## 写一个自己的工作台

在工作台根目录放一个 `workbench.json`，写清楚名字、怎么启动、怎么打开就行。格式见 [接入协议](docs/workbench-protocol.md)，最小示例在 [examples/hello](examples/hello/README.md)，也可以参考 [模型工作台](https://github.com/lwjzlw/Fuuko_ModelWorkbench) 或 [HBR 研究室](https://github.com/lwjzlw/Fuuko_HBR) 的接入写法。

## 构建独立窗口（可选）

想要脱离浏览器在独立桌面窗口里使用，只需 Windows x64、系统自带的 .NET Framework 4.8 C# 编译器和 WebView2 Runtime：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File shared/host/build.ps1
```

生成的文件在 `shared/host/bin/`。

## 许可

代码用 [MIT](LICENSE) 协议开源，第三方组件见 [NOTICE.md](NOTICE.md)。

## 支持项目

如果这个项目帮到了你，欢迎[给风子投喂 🍙](https://afdian.com/a/fuuko)。
