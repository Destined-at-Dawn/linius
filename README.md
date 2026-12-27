<div align="center">

# Linius

### 下载后，资料留在你的电脑里。

Windows x64 本地应用：导入你主动选择的资料，搜索聊天内容和附件，把需要的上下文接回 Linius 工作台。

[**下载 Linius 0.8.1**](https://github.com/Destined-at-Dawn/linius/releases/tag/v0.8.1) · [**打开下载页**](https://download.yulitongxing.com/#livis) · [使用说明](docs/getting-started.md) · [问题反馈](https://github.com/Destined-at-Dawn/linius/issues)

![Linius Windows 实际运行画面](docs/assets/livis-windows.png)

<sub>截图使用合成测试资料，不是真实聊天。</sub>

</div>

## 当前版本

Linius 0.8.1 是稳定版，提供 Windows x64 安装包和便携包，可以直接覆盖安装 0.8.0，聊天记录、设置和本地知识库都会保留。Linius 是 Livis 的新名字，数据目录和更新通道沿用原来的位置。这一版重做了本地助手（学员、讲师、开发者三种模式），新增先查再做、整理文件夹和今天清单，第一次打开也更清爽。

安装包 SHA-256

`7c90f3afd40af58a17667d27d6ae8943a309e34b087b0b4610d04f621715b203`

便携包 SHA-256

`31dceaf64b94034064db0e18a7baea7db1594f0c659354c2f922be0ae8123359`

- [安装包与校验材料](downloads/0.8.1/)
- [GitHub Release 下载](https://github.com/Destined-at-Dawn/linius/releases/tag/v0.8.1)

## 下载后能做什么

- **保留原件。** 导入 ZIP、TXT 和附件，原文件与解析结果分开保存。
- **查找记录。** 对已导入的聊天文本和附件进行搜索，必要时打开原文件。
- **读取本机 Agent 会话。** Agent Desk 在白名单目录内读取本机 Claude Code、Codex 和 Pi 会话 JSONL，展示可检索的会话详情。
- **整理文件夹。** 先列出要怎么移动和改名，你勾好才动，动完能整次撤回。
- **按需装插件。** Linius 全程免费，现有插件目前也都免费，在插件库里自己选装。
- **保护本机数据。** 用户资料、账号凭据和设备环境不会打进公开仓库或下载页。

## 三步开始

1. 从 [GitHub Release](https://github.com/Destined-at-Dawn/linius/releases/tag/v0.8.1) 或[官方下载页](https://download.yulitongxing.com/#livis)取得安装包。
2. 用 `Get-FileHash .\Linius-Setup-0.8.1-x64.exe -Algorithm SHA256` 核对 SHA-256，再运行安装程序。
3. 启动 Linius，选择本机资料位置，导入主动选择的资料；需要额外能力时再到插件库选装。

## 示例文件

仓库中的 [examples](examples/) 使用虚构人物与内容，可先用来熟悉导入流程。

## 数据与隐私

程序文件和用户资料分开保存。具体目录、备份和反馈文件说明见[文件与数据](docs/files-and-data.md)。Linius 不会把本机聊天库、授权码、API Key 或密码提交到这个仓库。

## 第三方工具

Linius 目录会显示 [WeChat Local Vault](https://github.com/Destined-at-Dawn/wechat-website) 作为独立第三方工具。它不随 Linius 安装包或本仓库发布。

## 关于这个仓库

这里提供下载入口、版本校验材料、使用说明、示例和问题反馈，不提供应用核心源码、Git 元数据、用户文件或开发环境。
