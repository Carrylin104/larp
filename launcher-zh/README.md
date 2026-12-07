# Larp 启动器（简体中文）

Windows 可视化启动器，包含画面设置、启动日志、运行库版本切换和存档管理。

## 安装

1. 准备已配置的 Windows 版 [Larp](https://github.com/larpcity/larp/releases)。
2. 从[公开发布页](https://github.com/Carrylin104/larp/releases/tag/launcher-zh-v0.1.0)下载 `larp-launcher-zh-v0.1.0-win-x64.zip`，解压到 Larp 根目录。`Larp 启动器.exe` 和原有的 `bin` 文件夹应位于同一级。解压时同步更新 `bin/launch.ps1`。
3. 打开 `Larp 启动器.exe`。如尚未配置游戏路径，先在界面中选择游戏所在目录。

## 使用

- **版本管理**从 GitHub 读取官方 Windows NVIDIA 稳定版，支持下载、SHA-256 校验、切换和恢复上一版。也可手动导入兼容的更新 ZIP。
- **存档管理**支持 Larp Xbox 格式的存档文件夹和 ZIP。启动器打开时，可拖入存档页或复制到 `save-inbox` 自动导入。点「使用选中存档」后，下次启动会读取该档案。可以随时选回「本机原存档」，也可以独立备份当前档案。

## 构建

在安装了 .NET Framework 4.8 的 64 位 Windows 上，从仓库根目录运行。

```powershell
.\build.ps1 -OutputPath '.\Larp 启动器.exe'
```

发布包包含启动器和配套启动脚本。Larp 运行库由上游发布页提供，游戏文件使用本地安装。

这是 Carrylin104 的社区启动器分支。配套的 `bin/launch.ps1` 基于上游 v1.2.3 脚本，遵循 GPL-3.0-or-later。完整许可证见分支根目录的 [LICENSE](../LICENSE)。
