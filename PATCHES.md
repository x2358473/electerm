# 私有补丁清单（fork of electerm）

本仓库 = 官方 electerm **v5.10.1** + 下列本地补丁。这张表是为了升级官方 tag 时能按清单重放，
以及判断某个补丁是否已被上游追平（追平就删掉，别重复造轮子）。

## 升级流程

1. **跟 release tag，不跟 master**（master 正在把传输层从 websocket 换成 IPC，大改期间不要 rebase）。
2. 在官方 tag 上按本表顺序重放补丁；每条先查「上游状态」列，已被上游实现的直接删。
3. 验证：`node src/test/unit-ci/startup-queue.spec.js`（可直接单文件运行）。
   本机 `node --test` 会因 sandbox 拒绝 spawn 而失败，单文件直接跑即可。

## 1. 通用修复 —— 有资格提上游 PR，合并后可删除

| 位置 | 内容 | 上游状态 |
|---|---|---|
| `src/client/components/sftp/sftp-entry.jsx:819,910,957,1135` | `remoteList` 请求序号守卫：丢弃过期结果、销毁多余 sftp 通道。修「点 FTP 先显示正确目录、过一会跳回 home，上传落到 home」 | **未修**（v5.20.0 仍是 `if (!noPathInit) { update.remotePath = remotePath }`） |
| `src/client/components/sftp/sftp-entry.jsx:1197` | `onGoto` 里 `initData(true)` 把 `true` 当 terminalId | 上游改用默认参数 `initData = (terminalId = this.terminalId, port = this.port, ...)` 解决同一问题 |
| `src/client/components/terminal/startup-queue.js:215` | 注入确认后才补回车，且用户有未提交输入时不补 | 上游 `c5a34af2`（#4791，v5.20.0）已修 |
| `src/client/components/terminal/startup-queue.js:443` | SSH 会话下用户正在输入时跳过注入 | 同上 |
| `src/client/components/terminal/attach-addon-custom.js:294-350` | `startOutputSuppression` / `stopOutputSuppression` 把 `detected` 传给回调，`shellInjected` 只在真正检测到 OSC 633 时置位 | 上游 #4791 依赖同类语义 |

## 2. 堡垒机/私有行为 —— 上游不会有，尽量收窄

| 位置 | 内容 | 备注 |
|---|---|---|
| `sftp-entry.jsx:50,891-895` | `cwdWaitTimeout = 1200`，cwd 未到时等一小会再决定初始路径 | 堡垒机 shell 提示符比 sftp 通道晚 |
| `sftp-entry.jsx:427` | `pendingCwd` 回填（cwd 在 `inited` 之前到达时暂存，列表完成后校正） | 上游直接丢弃 |
| `sftp-entry.jsx:125,131-146` | `followSync`：切到 FTP 面板且 cwd 为空时重开通道 | 与 `remoteListSeq` 配合，注意别绕过序号 |
| `sftp-entry.jsx:963` | `/no such file/i` 时回落 home 并重试一次（`retried` 参数） | 目录已不存在时避免白屏 |
| `startup-queue.js:465` | `retryShellIntegration()`：堡垒机登录菜单吞掉注入脚本，cwd 永远不来，2s 节流重试 | 上游 #4791 追平后有机会删除 |

## 3. 构建/产品 fork 化 —— 不是 bug 修复

- `src/build/bin/pug.js`、`src/build/vite/dev-server.js`：`disableUpgradeCheck: true`。
  这是 fork，不再提示升级（官方 `window.et.disableUpgradeCheck` 开关，走 `upgrade.jsx` /
  `info-modal.jsx` 现成分支），避免误导用户装回官方版覆盖本地补丁。
- mac arm 打包：`b13cc9a1`、`71b76bf6`、`61da26c4`。

## 4. 已知未修

- `sftp-entry.jsx` 的 `remoteList` 重试分支仍是 `setTimeout(() => this.initData(true), sftpRetryInterval)`，`true` 仍被当 terminalId。

## 5. 上游有、本仓库没有 —— 升级时值得吸收

- `startup-queue.js` 的 shell integration 重写：安静窗口 `_waitForPrompt` + `sawOutput` 用
  `hasReceivedInitialData` 播种（提示符早于 shell 探测到达时不再干等）。
- `command-tracker-addon.js` 的 `_deserializeOscValue` 单遍重写（修 OSC 633 值反转义，
  如 `D:\x86\build` 被解析成 `D:V\build`）。
- `sftp-entry.jsx` 的 `initData` 默认参数、`ftpLifetime` AbortController、`sessionEndpoint`。
- 传输层 IPC 化（`60f96a10`）：大改，暂不跟。
