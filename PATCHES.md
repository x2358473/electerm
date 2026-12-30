# 私有补丁清单（fork of electerm）

本仓库 = 官方 electerm **v7.0.6**（`faa8d15e`）+ 下列极简本地补丁。旧基线（v5.10.1）已备份在本地分支 `backup/v5.10.1`。

## 升级流程

1. **跟 release tag，不跟 master**（避免跟随未稳定特性如多窗口重构等）。
2. 在新 tag 上干净重建分支，按本表重放剩余补丁；每次升级先确认每条是否已被上游覆盖。
3. 验证（单文件直接跑，避免 sandbox 下 `node --test` spawn 受限）：
   ```bash
   node src/test/unit-ci/startup-queue.spec.js
   node src/test/unit-ci/startup-queue-injection.spec.js
   node src/test/unit-ci/sftp-path-follow.spec.js
   node src/test/unit-ci/attach-addon-custom.spec.js
   ```

## 1. 保留的堡垒机兜底补丁（上游未覆盖）

| 位置 | 内容 | 保留原因 |
|---|---|---|
| `src/client/components/terminal/startup-queue.js` | 新增 `retryShellIntegration()`：2s 节流、以 `sh` PS1（`startupWrite = true`）重试注入；复用认证/未提交输入/网络设备 CLI 检查，忽略菜单导航遗留的 `pendingUserInput` | 上游 `94c3fff5` 在 `exec` 探测被拒/超时时直接返回 `''` 放弃注入，且菜单吞掉首次注入后不会自动重试 |
| `src/client/components/sftp/sftp-entry.jsx` | 打开文件管理器且 `sftpPathFollowSsh && !cwd` 时触发 `retryShellIntegration()`（置于 `pendingInit` 早退之前） | 首次切换文件管理器时即可补救拿不到 `cwd` 的问题 |
| `src/client/components/sftp/sftp-entry.jsx` | `firstSync`：分屏/误点导致 `remotePath === '/'` 且无进行中传输时，清空 `remotePath` 并重开一次 SFTP 通道（`reconnect` 时重置 `remoteResynced`） | 上游 `#5063` 仅延迟非分屏建链，分屏或选资产前打开仍可能停在堡垒机 `/` |
| `src/client/components/sftp/sftp-entry.jsx` | `listDirectory` 捕获 `/no such file/i` 时以 `{ home: true, retryHome: true }` 回落一次 home | 上游仍只弹窗报错、不自动回落 home |
| `src/test/unit-ci/startup-queue-injection.spec.js` | 新增 `bastion retryShellIntegration` 单测（确认语义、2s 节流、输入/认证/网络设备拦截） | 保障升级重放时兜底逻辑不回归 |

## 2. 构建 / 产品 fork 化

- `src/build/bin/pug.js`、`src/build/vite/dev-server.js`：`disableUpgradeCheck: true`，禁用官方升级检查/弹窗（走上游现成 `window.et.disableUpgradeCheck` 开关），避免覆盖本地补丁。
- `.github/workflows/mac-arm.yml`：支持 `workflow_dispatch` 手动触发、禁用苹果签名/公证、上传 dmg artifact 并发布到 GitHub Release（保留上游移除 `npm install -g yarn` 的改动）。

## 3. 已删除的旧补丁（上游 v7.0.6 已修复）

| 原补丁 | 对应上游提交 / 机制 |
|---|---|
| `startup-queue.js` 注入确认后补回车与未提交输入保护 | `c5a34af2`（#4791）、`0d242f89`、`980bd8c9` |
| `attach-addon-custom.js` `detected` 确认回调改动 | `0d242f89`（仅带非空 `P;Cwd=` 的完整 OSC 633 帧才置 `confirmed = true`） |
| `sftp-entry.jsx` `remoteListSeq` 请求序号守卫 | `a54b428a`（`listDirectory` 使用 `this.requests[type]` 对象身份校验与 `connectRemote()` 单例复用） |
| `sftp-entry.jsx` `cwdWaitTimeout` / `pendingCwd` / `a4ae774d` / `followSync` | `39a122ed`（#5063 延迟 SFTP 初始化直到面板可见 + `pendingCwd`）与 `94c3fff5`（`sftp-path-follow.js`） |
| `sftp-entry.jsx` `onGoto` `initData(true)` 传参 bug | 重构为默认参数 `initData(terminalId = this.terminalId, port = this.port, ...)` |
| 桌面端传输层 IPC 化（原观望项） | `60f96a10`，已在 v6.0.6–v7.0.6 稳定落地 |
