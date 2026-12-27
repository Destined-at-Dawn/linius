# Linius 0.8.1 下载材料

公开仓库只保留下载说明、校验材料和示例，不提供核心程序源码和密钥材料。

- 安装包：`Linius-Setup-0.8.1-x64.exe`
- 便携包：`Linius-Portable-0.8.1-win-x64.zip`
- 数据目录：`%LOCALAPPDATA%\Livis\data`（沿用改名前的目录，覆盖安装后数据保留）
- 下载地址：https://github.com/Destined-at-Dawn/linius/releases/tag/v0.8.1 或 https://download.yulitongxing.com/

校验方法：

```powershell
Get-FileHash .\Linius-Setup-0.8.1-x64.exe -Algorithm SHA256
```

结果应与同目录 `Linius-Setup-0.8.1-x64.exe.sha256` 中的值一致。
