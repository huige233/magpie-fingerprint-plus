# Magpie Fingerprint Plus

[English](README.md) · [改动记录](CHANGELOG.md) · [上游仓库](https://github.com/KaranocaVe/magpie-fingerprint) · [Magpie](https://github.com/yetone/magpie) · [lm-detector](https://github.com/Ikaleio/lm-detector)

> 本插件基于 [`KaranocaVe/magpie-fingerprint`](https://github.com/KaranocaVe/magpie-fingerprint) (`v0.2.13`, MIT) 二次开发并独立发布，使用独立包名 `magpie-fingerprint-plus`、数据目录 `fingerprint-plus` 与默认端口 `4389`（可与原版并存不冲突）。保留上游原生 Magpie UI 与核心检测能力，同时新增路由组检测、单账号/远端账号直连指定、样本不足自动重测、单目标取消与可折叠队列等能力。

## 相对上游的主要改动

- **路由组检测（本地 & 远端）**：读取 Magpie 本地 `providers.json` 中的路由组配置（支持 `:effort` 成员后缀、嵌套 `group/*`、通配符和停用状态）以及远端 Magpie 暴露的路由组（如 `<peer>/group/*`）。左侧面板支持在「模型 / 路由组」间切换，提供 `+ 选成员`、`+ 全账号`、`+ 直测组` 快捷操作；直测路由组时按组模式记录实际命中的渠道、模型与账号，不再误报 mismatch。
- **单账号 / 全账号独立检测 & 远端账号直连**：聚合本地 `/v1/magpie/quotas?kept=1`、`/v1/magpie/accounts` 与已配置 `remote-magpie` 节点的 `/v1/magpie/accounts`（自动过滤已禁用账号）。每个模型和路由组行可展开 `N号 ▾` 单独勾选任意账号或一键全选；当目标固定到 `remote-magpie` 远端账号时，本地代理自动直连远端 Magpie 节点、剥离 `<peer>/` 前缀并携带 `X-Magpie-Account`（绕过本地网关不透传远端账号头导致的 404），密钥仅在服务端使用并统一脱敏。
- **高并发与跨渠道交错调度**：单批最多支持 96 个目标，模型并行数扩展至 1–32（默认 4）；执行队列按提供商轮询交错调度，避免单一慢渠道阻塞全部并发槽位。
- **样本不足自动重测 & 异常项一键重测**：运行设置新增「样本不足自动重测」（0–3 次），仅对失败、截断或数字数量不足的单个挑战轮次自动重跑并保留最优样本；任务结束后支持一键「重测异常项」。
- **单目标手动取消与即时断流**：新增 `POST /api/jobs/:id/targets/:targetId/cancel` 及结果行单目标停止按钮；取消整批或单个目标时立即中止上游 SSE 流。
- **可折叠已选队列 UI**：在模型选择面板顶部新增默认折叠的「已选择 N ▾」队列抽屉，随时展开查看或逐项移除待测目标。

在 Magpie 内检查疑似模型替换：比较不同渠道的同名模型，或在服务变化后重新采样。复用已有登录与网关配置，基于 `lmfpd-sdk` 的数字指纹展示参考库中的相近候选，为核查保留证据。候选排名不能单独证明模型身份。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/dark.png">
  <img src="docs/preview.png" alt="使用示例数据的检测界面">
</picture>

- 一批最多选择 24 个模型，共用三个挑战，便于横向比较。
- 实时显示采样数量与状态，支持取消、总超时和并发设置。
- 保存实际路由、原始回答、推理参数与参考库版本。
- 高级设置提供 Codex CLI、OpenCode、Cline、Roo Code 的可编辑请求头预设，也支持手动填写；额外头需在 Magpie 供应商中配置 `passHeaders`。
- 展示候选排名、模型家族和部分样本等状态。
- 跟随 Magpie 的语言、主题和壁纸，支持本地服务重启后自动恢复。
- 本地历史、JSON 导出与复制；紧凑列表、键盘切换与窄屏布局。

## 安装

在 Magpie 的 **Plugins** 中安装此 GitHub 仓库，也可执行：

```sh
magpie plugin add github:huige233/magpie-fingerprint-plus
```

需要支持 `page.service` 的当前 Magpie 版本和 Bun 1.4.2+。启用后，从侧栏「模型指纹」或 provider 菜单「检测指纹」进入。点击开始会为每个模型发送三条采样请求，消耗对应通道的额度。

## 开发

在仓库根目录运行以下命令。源码、测试和可安装的 `dist/` 均纳入版本控制；MIT SDK 0.2.0 固定在 `vendor/lmfpd-sdk/`。安装插件及运行离线测试无需下载包，仅重建 UI、执行类型检查需要开发依赖。直接构建依赖在 `package.json` 中固定为精确版本，`bun.lock` 锁定完整依赖树并使用 `registry.npmjs.org`，构建使用 Bun 1.4.4；源码更新后重建并提交 `dist/`。准备 npm 包时，`prepack` 脚本会重新构建。

此版本同步了社区插件截至 [`8303a05`](https://github.com/magpie-community/plugins/commit/8303a05e871b1c7300c5ba676526ee1feae15c4a) 的改动。

```sh
bun run rebuild
bun start
```

`rebuild` 在隔离副本中使用 `--frozen-lockfile --ignore-scripts` 安装，完成类型检查、构建和测试，再复制 `dist/` 回来并清理临时目录，避免 Bun 使用父级 monorepo 的 workspace 配置。

## 服务和参考库

独立版默认端口为 `4389`（避免与原版 `4388` 冲突），Magpie 网关默认为 `http://127.0.0.1:3425`。如果 Windows 阻止了启动脚本加载，页面会在 6 秒后尝试默认端口。自定义端口用户可在浏览器中打开 `http://127.0.0.1:<端口>/`。

独立版默认开启 `autoCheckBank`，设为 `false` 即可关闭后台检查。点击「检查更新」可立即检查。已有缓存时，旁边的下载图标可重新下载同一版本。开始检测时，如果没有可用快照或上次检查已满 24 小时，插件也会先检查更新。更新失败时继续使用已有快照。

主源为 `https://lm.ikale.io/data/`，备用源为 `https://cdn.jsdmirror.com/npm/lmfpd-data@latest/`。这些站点会看到客户端 IP，检查和下载请求均不携带提供商凭证、模型标识、提示词或回答。仅主动开始任务才会通过网关发送采样提示。网关认证、`magpie web`、环境变量和离线数据源见 [integration.md](integration.md)。

## 范围与限制

首版实现数字指纹，分词器探测留待后续。每批任务保留其已加载的数据快照并记录 `builtAt`；远程参考库没有固定发布版本，也没有本地预置的哈希校验，备用源使用 `@latest`。概率只在参考库候选中分配，不能当成模型身份的证明。Magpie 的 middleware 和协议适配仍会生效；检测到实际 provider/model 变化时，该目标停止评分。固定账号可选，支持填写账号标识；已缓存的订阅账号可供补全。

`bun start --demo` 提供独立的示例模式，不调用真实模型。任务被宿主重启打断后会标为「已中断」，保留已收到的回答。

采用 MIT 许可证。第三方声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
