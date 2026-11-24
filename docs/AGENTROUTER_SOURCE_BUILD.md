# 含 AgentRouter 修复的 Windows 源码构建

当前源码已合入 Cockpit Tools v1.4.2 及后续 main，基线提交为
`6fb8221f5d0104fc18bce65ed6c82d7d7e75afea`，本地分支为
`codex/fix-agentrouter-client-headers`。

## 修复内容

旧版 Go Provider Gateway 丢失真实客户端的 `User-Agent` 和 `Originator`，
导致 AgentRouter 返回 `401 unauthorized client detected`。

上游已移除 Go 侧车，当前复用 Rust 原生网关的通用请求头透传实现：
`src-tauri/src/modules/codex_native_api/server.rs` 中的 `outbound_headers`
保留这两个标识，过滤客户端 Authorization、Cookie、API Key 和 ChatGPT 账号头；
`mapping.rs` 再叠加选定供应商凭据。Responses 和 Chat 请求都经过该路径。
因此不再保留或打包旧 Go 补丁，也不需要增加一套重复的请求头逻辑。

修复覆盖 Responses 和 Chat Completions 两种 Provider Gateway 协议。
它不包含当前电脑的账号、API Key 或混合模型路由配置，也不修改官方 OAuth 执行路径。

## 本地构建的推广默认设置

根目录 `build-config.json` 中的 `promotionsEnabled` 默认为 `false`，前端与 Rust
后端共用这一配置。该构建关闭顶部广告、赞助商推荐入口、赞助商线路自动同步及
关于页面的赞赏入口；远端数据无法覆盖这个本地开关，已有广告缓存也不会在首屏显示。
`announcements.json` 内的推广开关和用户设置中的顶部推广默认值也已关闭。
普通功能公告、项目作者信息和用户自行配置的供应商继续保留。

`automaticUpdatesEnabled` 同样默认为 `false`：禁用启动及每小时更新检查、更新提醒、
静默下载和升级说明自动弹窗。后端会屏蔽旧安装中保存的自动检查、自动安装和提醒设置，
设置界面的相关自动更新开关也会禁用。手动检查更新入口继续保留。

## 构建环境

适用于 Windows x64。先安装以下依赖，再打开新的终端：

- Git。
- Node.js 22 LTS，至少 22.12，附带 npm。
- Rust stable，使用 `x86_64-pc-windows-msvc` 工具链，确保 `cargo` 可用。
- Visual Studio 2022 或 Build Tools，安装“使用 C++ 的桌面开发”、MSVC v143 和 Windows SDK。
- Microsoft Edge WebView2 Runtime，用于运行桌面应用。

首次构建需要联网获取 npm、Cargo 依赖及 Tauri 安装包工具。
Visual Studio 安装在自定义目录时，推荐使用它的 **Developer PowerShell for VS 2022**。
仓库的构建脚本仅自动识别几种默认安装路径。

## 生成安装包

在这份已修改源码的仓库根目录执行。换电脑构建时，应复制这份源码及本地改动；
重新克隆上游仓库不会包含尚未提交到上游的修复。

```powershell
node --version
npm --version
cargo --version
go version

npm ci
if ($LASTEXITCODE -ne 0) { throw 'npm ci 失败' }

# 使用仓库已有的 CI 配置，关闭官方更新签名产物的生成。
npm run tauri -- build --bundles nsis --config src-tauri/tauri.ci.conf.json
if ($LASTEXITCODE -ne 0) { throw 'Cockpit 安装包构建失败' }
```

此配置只关闭更新签名产物的生成，无需官方更新私钥。上游当前应用版本字段为
1.4.2，但此源码还包含正式标签之后的 main 改动，并非原版 v1.4.2 安装包。
构建走 Tauri CLI，先打包前端，再编译包含原生网关的 Rust 主程序。
完整安装包不应通过直接执行 `cargo build` 生成。

默认产物位置（未设置 `CARGO_TARGET_DIR`、未额外指定 `--target`）：

```text
target/release/bundle/nsis/*-setup.exe
```

把生成的 **NSIS 安装程序** 复制到其他 Windows x64 电脑安装即可，
无需再手动替换网关文件。安装前完全退出 Cockpit，包括托盘中的实例。
其他电脑仍需在 Cockpit 中配置各自的官方账号、AgentRouter API Key 和混合模型路由，
再通过 Cockpit 重启对应 Codex 实例。

该安装包保留上游的手动更新来源，但默认不自动检查、推送或下载更新。
以后主动安装官方版本会替换本地修改；上游尚未合入修复时，
升级后需要重新将修复应用到新源码并构建。

## 定向验证

请求头回归测试使用本地模拟上游，不访问 AgentRouter，也不需要真实密钥：

```powershell
cargo test --locked -p cockpit-tools --lib ingress_network_headers -- --test-threads=1
cargo test --locked -p cockpit-tools --lib modules::update_checker::tests -- --test-threads=1
npm run typecheck
node scripts/run_ts_tests.cjs src/utils/updatePromptPolicy.test.ts tests/updaterDownload.test.ts tests/updaterReleaseNotes.test.ts
```

上游原生网关测试检查 Responses / Chat 入口的标识保留、供应商 Authorization、
客户端凭据与入口代理头过滤。更新测试检查旧设置屏蔽及原有提醒策略。
实际执行结果与限制见 [本次合并记录](UPSTREAM_MERGE_20261124.md)。

安装后分别在 Codex 菜单选择官方 GPT 与 `agentrouter / deepseek-v4-flash`，
各发送一条消息验证实际账号和路由配置。离线回归测试不能代替目标电脑上的这一步。
