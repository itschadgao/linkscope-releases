# 链路工坊 LinkScope

Windows x64 工业通信调试工具。可以在流程画布上配置采集、转换和 HMI Studio 变量映射，用 Trace 分析数据，也可以用离线示例验证流程。

**[查看最新发行版和安装包](https://github.com/itschadgao/linkscope-releases/releases/latest)**

## 安装与更新

1. 下载发行版附件中以 `.msi` 结尾的安装包。请先保存工程、停止通信并退出旧版。新版工作台需要 Microsoft Edge WebView2 Runtime。
2. 首次使用公开发行版时手动安装一次，包括此前安装的未配置更新通道的 V3.0.3。
3. 在「设置 → 软件更新」查看版本。启用每日检查后无需 GitHub 账号或令牌。可用更新先验证 Ed25519 签名，用户确认下载后再核对安装包大小和 SHA-256，正常退出后启动安装程序。

首次安装可核对发行说明中列出的 SHA-256。更新签名绑定了安装包的 SHA-256，属于应用内更新校验。Windows 安装包未附 Authenticode 证书。

## 连接 Agent

MCP 随软件自动启用。在「设置 → MCP 接入」复制通用配置，合并到客户端已有设置中，重新加载 MCP 服务。点击「检查本机服务」并复制只读测试提示，让 Agent 核对当前项目。

请只向可信客户端开放 MCP。**自 V3.0.4 起，Agent 默认可以使用全部功能，包括运行流程、写入真实设备和删除内容，不再弹窗确认。** 现场有人作业或设备带电时，请先在「设置 → MCP 接入」取消「允许 Agent 使用全部功能」。主界面底部可随时「暂停 Agent」。现场通信前请在隔离台架核对设备、方向和地址。

## 发行文件

| 附件 | 用途 |
| --- | --- |
| `LinkScope-V版本号-x64.msi` | 当前用户安装包 |
| `LinkScope-update.json` | 程序自动读取的更新清单 |
| `LinkScope-update.json.sig` | 清单的 Ed25519 分离签名 |

本仓库只用于发布。GitHub 自动生成的 Source code 压缩包仅对应本仓库里的说明文件。安装包保留第三方许可及独立 S7CommPlusDriver 库的配套源码。LinkScope 的源码在 [linkscope](https://github.com/itschadgao/linkscope) 仓库，以 MIT 许可证开源。
