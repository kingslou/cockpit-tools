# 2026-11-24 上游 main 合并记录

## 来源与回退点

- 维护分支：`codex/fix-agentrouter-client-headers`。
- 合并前：`180a2de77841bf230adc8db08bb1446fc5aaa90b`，基于上游 v1.3.70。
- 本地备份分支：`codex/backup-before-main-20261124`。
- 本次上游快照：`6fb8221f5d0104fc18bce65ed6c82d7d7e75afea`，提交时间为 2026-11-23。
- 参考正式版本：`v1.4.2`，对应提交 `586d409df963610a51a48da24256ffd30b924493`。
- 本次按 main 合并，包含 v1.4.2 之后尚未正式发布的更新；上游版本字段仍为 1.4.2。
- 本次只完成本地源码合并，没有推送、发布、构建或安装新版程序。

## 合入的更新

完整保留该 main 快照的源码。上游主要更新包括：

- Codex 模型和价格目录更新、会话续跑、命名账号池、客户端 Key 用量统计。
- 原生 Rust API 网关、DeepSeek 推理历史兼容、严格上游的工具参数适配。
- Codex 实例复制的续接历史索引校验、会话索引修复、静默 incomplete 流中止。
- 账号额度、订阅状态、代理与 Windows 进程识别，以及多平台账号和界面修复。

具体条目以 `CHANGELOG.zh-CN.md` 中 v1.4.2 与 Unreleased 两节为准。

## 定制保留与冲突处理

1. **AgentRouter 客户端标识**：上游已移除 Go 侧车，旧补丁与对应 Go 测试随之删除。
   新网关的 `codex_native_api/server.rs::outbound_headers` 已保留真实 `User-Agent`
   和 `Originator`，并过滤客户端 Authorization、Cookie、API Key 与 ChatGPT 账号头；
   `mapping.rs` 叠加选定供应商凭据。复用该实现，避免遗留失效侧车或重复补丁。
   为上游已有的本地 HTTP 请求头测试补充 Cookie 隔离断言。
2. **关闭推广**：保留前后端构建开关、旧广告缓存屏蔽、赞助商推荐与线路同步拦截、
   赞赏入口屏蔽和设置禁用，`promotionsEnabled` 继续为 false。
3. **关闭自动更新**：保留启动和定时检查、自动提醒、后台下载与升级说明弹窗的屏蔽，
   读取及保存设置时继续覆盖旧版的自动更新偏好，`automaticUpdatesEnabled` 为 false。
   手动检查入口保留；此开关不关闭上游新增的模型、价格或账号刷新功能。
4. **设置组件冲突**：采用新版 `SettingsDropdown` 的字符串回调和上游新增组件，
   同时保留定制开关，避免恢复旧 DOM 事件回调导致类型错误。
5. **更新模块拆分冲突**：沿用上游 `update_checker_local.rs` 的发布说明实现，
   仅保留本地策略函数，避免引用已删除的常量或重复定义接口。
6. **测试适配**：更新下载测试的 VM 上下文注入构建配置和上游新增的错误提示函数；
   原自动更新测试显式使用启用开关的夹具，另验证真实定制开关下后台任务完全跳过、
   手动下载仍可执行。新增 Rust 旧设置策略测试，尚未执行，见下方限制。

## 验证结果

- `npm run typecheck`：通过。
- 以下 4 个 TypeScript 文件共 22 项测试全部通过：

  ```powershell
  node scripts/run_ts_tests.cjs src/utils/updatePromptPolicy.test.ts src/utils/updateApplyFailureMessage.test.ts tests/updaterDownload.test.ts tests/updaterReleaseNotes.test.ts
  ```

- 使用本地已有的广告策略验证脚本，通过模拟旧 localStorage 缓存及 Tauri 调用，确认
  广告首屏为空、缓存被清空、普通及强制刷新不获取赞助商，也不调用线路同步。
- `git diff --check origin/main -- src src-tauri tests README.md`：通过；未遗留冲突标记。
  对整个上游差异做检查时，另有上游既存的两处文件末尾空行，不属于本次定制改动。
- 原有已修改文件保留 UTF-8、无 BOM 及原来的 CRLF/LF；未提交依赖安装产生的锁文件变动。
- Rust 定向测试尝试命令：

  ```powershell
  cargo test --offline --locked -p cockpit-tools --lib ingress_network_headers -- --test-threads=1
  ```

  依赖解析阶段因本机缓存没有 `yawc` 而停止，未进入编译或测试，不表示 Rust 验证通过。
  补齐对应依赖后，还应执行：

  ```powershell
  cargo test --locked -p cockpit-tools --lib ingress_network_headers -- --test-threads=1
  cargo test --locked -p cockpit-tools --lib modules::update_checker::tests -- --test-threads=1
  ```

未执行完整 Rust 编译、安装包构建、安装或真实官方 GPT / AgentRouter 请求。
安装验证前，应按 [构建说明](AGENTROUTER_SOURCE_BUILD.md) 生成定制包，备份应用数据，
再验证现有账号、模型路由、旧设置与广告缓存的实际升级行为。
源码合并不会更新当前运行的程序或改变本机账号和路由配置。

## 复查旧版

需要复查旧版时，可以从备份分支创建独立目录，保留当前合并结果：

```powershell
git worktree add ../cockpit-tools-before-upgrade codex/backup-before-main-20261124
```

旧版源码与既有安装包可以恢复程序版本；若未来安装了新版，其数据格式是否兼容旧版
仍需单独确认，不能仅凭源码回退推断。
