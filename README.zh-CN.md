# OpenCore 资源包插件（opencore.assets）

[English](README.md) | **简体中文**

这是一个给 [Reims-Go](https://github.com/Nwflower/Reims-Go) 用的可导入插件（L3 独立进程插件），用来准备 `reims-util` 在构建 macOS 虚拟机 OpenCore 镜像时需要从 GitHub 下载的两个固定资源包：

| 文件 | 上游来源 | SHA-256 |
| :--- | :--- | :--- |
| `OpenCore-1.0.8-RELEASE.zip` | `acidanthera/OpenCorePkg` 1.0.8 Release | `2011e8b7216ecb2645d97ea710df965947edd406846e92050b9bc4190be6d27b` |
| `OcBinaryData-32500d5e3313f11cad00351ba1c6f9a4aa6cb0f7.zip` | `acidanthera/OcBinaryData` 提交 `32500d5e` 的归档 | `1ced15b42352a3a6c1b76ca95951f337fa79899acfb4ed80f329191716623741` |

摘要取自 `reims-util` 0.1.0（提交 `7867384`）的固定值。插件把通过校验的文件放进 `<数据目录>/cache/reims-util/`，也就是 `reims-util` 读取缓存的位置。

## 为什么需要它

Reims-Go 创建 macOS 虚拟机时需要上面两个包。直连 GitHub 失败或速度很慢时，创建会卡在下载上。这个插件提供三种准备方式：

1. **直连下载**：从 GitHub 下载并校验。
2. **镜像站重试**：直连失败时，依次尝试镜像前缀 `https://gh-proxy.org/`、`https://ghfast.top/`、`https://gh-proxy.com/`。每个镜像拿到的文件仍按上表的 SHA-256 校验，校验不过就换下一个。
3. **本地导入**：把事先下载好的 zip 导入，插件按 SHA-256 自动识别它是哪一个包，校验通过后复制进缓存。

无论用哪种方式，只要缓存里已有摘要正确的文件就不会重复下载。

## 安装

1. 下载本仓库根目录的 [`opencore.assets-1.0.3.zip`](opencore.assets-1.0.3.zip)。
2. 在 Reims-Go 打开「插件」页，选择从 zip 导入，选中这个文件。
3. 插件安装后默认是停用状态。点击启用并确认提示：这是一个 L3 插件，包含原生可执行程序，会以当前 Windows 账户权限运行；声明的权限只有 `ui:slot`（提供视图与命令入口）。
4. 启用后，在「设置 → 网络」里会出现「OpenCore 资源包」一行，显示两个包是否就绪、缺少哪些包，以及「导入资源包」按钮；也可以从插件页打开同名视图查看完整状态。

命令行等价操作：

```powershell
reims-go plugin install opencore.assets-1.0.3.zip
reims-go plugin enable --approve-high-risk opencore.assets
reims-go plugin run opencore.assets status
```

## 使用

插件视图里可以：

- 查看两个固定包的名字、是否已就绪（绿点）、SHA-256，以及当前缺失列表和缓存目录；
- **刷新**：重新读取状态；
- **下载资源包**：开始下载缺失的包，直连失败时按勾选的「直连失败时经镜像站重试」依次尝试镜像，并显示文件名、当前主机、百分比或已下载 MB；
- **导入本地包**：弹出系统文件选择框，选择本地 zip，校验通过后显示「已导入」并刷新状态；
- **复制目录**：复制缓存目录路径。

插件只负责 `OpenCore-1.0.8-RELEASE.zip` 与 `OcBinaryData-32500d5e….zip` 这两个包。较新的 Reims-Go（`>=0.3.1-alpha`）还会准备 OVMF 包，那部分由 Reims-Go 自身的预取逻辑处理，不在本插件范围内。

## 兼容性

- 平台：`windows-x64`
- Reims-Go：`>=0.2.16`
- 插件 API：`pluginApi >=1.3.0 <2.0.0`、`uiApi >=2.2.0 <3.0.0`、`bridgeApi >=1.0.0 <2.0.0`
- 与 Reims-Go 内置的「OpenCore 资源准备」插件共用同一组固定摘要和同一个缓存目录，两者谁先把缓存补齐都可以；即使内置插件被停用，本插件也能单独使用。

## 仓库内容

```
opencore.assets-1.0.3.zip          可直接导入 Reims-Go 的插件包
plugins/opencore-assets/
  plugin.json                      插件清单（ID、权限、命令、视图）
  README.md                        构建与打包说明
  index.html                       包根跳转页（meta refresh 到 view/index.html）
  view/index.html                  插件界面
  sidecar/main.go                  独立进程：status / prepare / import 命令
  sidecar/main_test.go             侧车测试
  sidecar/dialog_windows.go        导入时调用系统文件对话框
  sidecar/dialog_other.go          非 Windows 占位
LICENSE
README.md                          英文说明
README.zh-CN.md                    本文件
```

## 构建（可选）

在 Reims-Go 源码树根目录执行（需要 Go 与源码里的 `pkg/pluginsdk`，Go 模块为 `github.com/Nwflower/reims-go`）：

```powershell
go build -trimpath -ldflags "-s -w" -o plugins/opencore-assets/bin/opencore-assets.exe ./plugins/opencore-assets/sidecar
reims-go plugin pack --out opencore.assets-1.0.3.zip plugins/opencore-assets
```

打包产物包含 `plugin.json`、视图页面、侧车源码、`README.md`、`bin/opencore-assets.exe` 和 `SHA256SUMS`。`plugin pack` 会做静态扫描与清单校验。

推送 `v*` 标签时，公开工作流 [`.github/workflows/release.yml`](.github/workflows/release.yml) 会构建并发布 GitHub Release；仓库里提交的 zip 与 `v1.0.3` Release 资产是同一个文件。

## 工作方式与边界

- 侧车从插件私有数据目录 `<数据根>/plugins/data/opencore.assets/` 向上找到数据根，使用 `<数据根>/cache/reims-util/` 作为缓存目录。
- 视图通过宿主插件桥（`postMessage` RPC）调用 `command/invoke`：`status`、`prepare {allow_mirror}`、`import {path}`；`import` 不传路径时调用原生文件选择框。
- 界面配色通过宿主下发的 `reims:theme` / `theme.changed` 消息映射到页面自己的变量，深色、浅色、跟随系统都可读；不依赖宿主注入的 CSS 变量。
- 下载与导入都会校验 SHA-256，校验失败不会留下临时文件；插件不修改虚拟机配置，也不把本机数据发给除 GitHub 与其镜像站之外的地址。
- 导入只接受上表中摘要匹配的两个包，其他文件会被拒绝并提示。
- 停用插件后设置页入口消失，已缓存的包保留给 `reims-util` 继续使用。
- 视图入口声明为 `entry.panelDir: "view"` + 视图 `entry: "index.html"`（即 `view/index.html`）；包根的 `index.html` 只是一个跳转页，用于兼容把 `entry` 当作相对包根解析的宿主。两种解析方式的 Reims-Go 都能显示页面。

## 校验

`opencore.assets-1.0.3.zip` 的 SHA-256：

```
7a039b06fed2986e7b15494f0635895a50766a434180486dd66918d4ca2347c4
```

## 许可

插件清单声明为 `Apache-2.0`；仓库根目录的 `LICENSE` 保持仓库创建时的 MIT 许可。
