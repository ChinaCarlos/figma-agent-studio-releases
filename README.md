# Figma Agent Studio

在 Figma 里用对话生成可编辑原型，连接本地助手并预览交互效果。

[官网](https://chinacarlos.github.io/figma-agent-studio-releases/zh/) · [下载与安装](https://chinacarlos.github.io/figma-agent-studio-releases/zh/guide/downloads.html) · [全部版本](https://github.com/ChinaCarlos/figma-agent-studio-releases/releases)

## 获取安装包

- [桌面客户端 0.1.0-beta.18](https://github.com/ChinaCarlos/figma-agent-studio-releases/releases/tag/desktop-v0.1.0-beta.18) 提供 macOS Apple Silicon、macOS Intel 与 Windows x64 安装包。首次启动会准备本地服务并同步插件。
- [独立 Figma 插件 0.1.0-beta.18](https://github.com/ChinaCarlos/figma-agent-studio-releases/releases/tag/figma-agent-studio-mcp-v0.1.0-beta.18) 仅提供插件 ZIP，需配套的本地服务。已使用桌面端同步的插件时，无需再下载 ZIP。
- 安装前可使用各版本的 SHA256SUMS 校验下载文件。请从版本附件中选择安装包。

**使用 beta.16 或更早版本？** 请先结束任务，关闭预览和插件，退出 Studio，手动下载并安装一次上方的 beta.18 桌面客户端。迁移后的 beta.16 安装包与原版一致，重装 beta.16 仍会使用旧地址。升级后可在「设置 → 组件与更新」检查后续版本。

## 在 Figma 中导入插件

打开桌面客户端，在「设置 → 组件与更新 → Figma 插件 → 安装详情」复制 `manifest.json` 路径。在 Figma Desktop 选择 **Plugins → Development → Import plugin from manifest**，导入该清单并在目标文件中打开插件。已导入相同路径的清单时，重新打开插件即可。

如果使用独立 ZIP，请将其解压到单独的固定目录，导入其中的 `manifest.json`。只需选择一种安装方式。

## 版本服务

[插件与 Web 更新清单](https://github.com/ChinaCarlos/figma-agent-studio-releases/releases/download/studio-updates/components.json) · [桌面测试版更新清单](https://github.com/ChinaCarlos/figma-agent-studio-releases/releases/download/desktop-updates/beta.json)

本仓库用于分发公开安装包、版本信息和官网静态页面。问题反馈请勿附带账号凭据、私有文件或本机插件目录。

## 使用许可

当前许可仅允许非商业使用原版软件。商用、企业内部生产、接单、提供付费服务、修改或二次开发前，须取得权利人的书面许可。详见[许可协议](LICENSE)。
