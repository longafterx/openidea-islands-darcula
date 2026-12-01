# Islands Darcula for OpenIDEA

[English](README.md) | 简体中文

<img src="icon.svg" width="80" height="80" alt="Islands Darcula logo">

将 IntelliJ IDEA 内置 **Islands Darcula** 的低对比度深色界面与 Darcula 编辑器配色带到 OpenIDEA。适用于 **OpenIDEA 0.1.40**（Plugin API 1.2+）。

## 主题特色

- 柔和的深灰界面，搭配 Darcula 橙色关键字、绿色字符串和紫色字段。
- 配套编辑器、弹窗、搜索、Diff、VCS 和终端 ANSI 配色。
- 保留 OpenIDEA 的 Islands 布局、间距与圆角；纯配置，无需 Rust/WASM 或额外权限。

## Darcula Contrast

插件同时提供可选的 **Darcula Contrast** 主题，使用 JetBrains 原始的高对比度编辑器配色，编辑器背景为 `#1E1F22`，PHP 变量和字段为紫色，函数与方法调用为金色。原有 **Islands Darcula** 主题及其颜色保持不变。

在 **Settings → Appearance → Theme** 选择 **Darcula Contrast**，编辑器配色使用 **Theme default**。颜色来源见 [Darcula Contrast](docs/DARCULA-CONTRAST.md)。

## 效果截图

macOS / OpenIDEA 0.1.43 实机截图，示例项目为 [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI)（[MIT](licenses/CLIProxyAPI-MIT.txt)）。

**主题效果图**

![Islands Darcula 的 Go 语法配色与项目树，示例为 CLIProxyAPI](docs/images/cliproxyapi-go.png)

![Islands Darcula 的搜索弹窗、匹配高亮与选中状态](docs/images/cliproxyapi-search.png)

## 安装

1. 打开 OpenIDEA 的 **Settings → Plugins → Available**。
2. 搜索 **Islands Darcula** 并安装；若未找到，点击 **⚙ → Rescan Plugins** 刷新列表。
3. 在 **Settings → Appearance → Theme** 选择 **Islands Darcula**，编辑器配色使用 **Theme default**。

也可从 [Releases](https://github.com/longafterx/openidea-islands-darcula/releases/latest) 下载 `.oiplugin`，通过 **Settings → Plugins → ⚙ → Install Plugin from Package File…** 手动安装。

## 必要说明

- 部分语法分类与控件颜色为近似移植，不承诺像素级一致。已在 macOS 验证，Windows/Linux 尚未实测。
- **禁用或卸载前，先切回内置 Islands Dark**，以规避 OpenIDEA 0.1.40 禁用当前主题时可能出现的“主题不可用”提示。
- Apache-2.0；原配色来自 JetBrains，另参考 Gerry 的主题。详见[颜色来源](docs/COLOR-SOURCES.md)、[第三方许可](THIRD_PARTY_LICENSES.md)和 [NOTICE](NOTICE)。本项目为社区移植。

## 发布新版本

首次配置时，在本仓库的 **Settings → Secrets and variables → Actions** 添加两个 repository secret。

| Secret | 内容 |
| --- | --- |
| `OPENIDEA_SIGNING_KEY` | `openidea-plugin keygen` 生成、与市场登记公钥配对的 `longafter.key` 文件内容。可用 `gh secret set OPENIDEA_SIGNING_KEY < ~/.config/openidea-signing/longafter.key` 从文件直接设置。 |
| `MARKETPLACE_TOKEN` | 使用已登记的发布者账号 `longafterx` 创建的 classic PAT，勾选 `public_repo`。工作流用它向 `longafterx/openidea-plugins` 推送分支，并向社区仓库提交 PR。 |

每次发布时，先在 `plugin.toml` 中更新 `version` 和 `change-notes`，将修改提交并推送到 `main`。然后在该提交上打与清单版本一致的标签并推送，例如：

```sh
git tag -a v0.3.0 -m "Islands Darcula v0.3.0"
git push origin v0.3.0
```

在 **Actions → Publish theme** 查看进度。工作流会校验两套主题、签名打包并核对市场登记的公钥，然后将 `.oiplugin` 和 `SHA256SUMS` 上传到 GitHub Release。`change-notes` 同时用于 Release 正文和插件内的 **What's New**。

最后，工作流会向[社区插件市场](https://github.com/l0ng-ai/openidea-plugins)提交版本更新 PR。维护者合并后，市场会同步新版本。如果只有市场步骤失败，修复原因后可在该次运行中选择 **Re-run failed jobs**。
