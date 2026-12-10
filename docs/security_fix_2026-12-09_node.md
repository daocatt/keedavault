# 安全补丁：Node.js 2026-12-09 安全版本（CI node 20 EOL → 24.24.0）

> 状态：**已打补丁、已验证 build，未发布新版本**（发布由打 tag 触发）。

## 1. 公告

- 公告：<https://nodejs.org/en/blog/vulnerability/december-2026-security-releases>
- 发布日期：2026-12-09（`nodejs.org/dist/index.json` 中标记日期为 2026-12-07，`security: true`）
- 修复版本：**22.24.0 / 24.24.0 / 26.15.0**
- 漏洞数量：**17 个**（4 high / 12 medium / 1 low）
- 附带依赖更新：llhttp、openssl、undici、zstd

## 2. 本项目的特殊情况：CI 还钉在 Node 20（已 EOL）

`.github/workflows/release.yml` 第 34 行原本是 `node-version: 20`。

**Node 20.x 自 2026-04 起已 EOL**，这 17 个 CVE **根本没有 20.x 的补丁版本**——
也就是说，只要 CI 还跑在 20 上，这些漏洞就一直存在，无法通过「升个小版本」解决。
所以本次不是补丁号推进，而是**跨大版本迁移**：`20` → `24.24.0`。

选 `24.24.0` 而不是 `22.24.0`：24.x 是 Active LTS（Krypton，EOL 2028-04），
22.x 已进入 Maintenance LTS（Jod，EOL 2027-04）；且与仓库内其余项目对齐到同一条 24.x 线。

## 3. 影响判定：Node 只是构建工具链，不进产物

本项目是 **Tauri 桌面应用**：

- 前端：Vite + TypeScript（`npm run build` = `tsc && vite build`）
- 后端/外壳：Rust + Tauri，最终产物是 macOS `.app` / `.dmg`
- 运行时：**系统 WebView（WKWebView）+ Rust 二进制**，**不含 Node.js 运行时**

所以这 17 个 CVE **对最终用户拿到的安装包零影响**。本次升级的实际意义：

1. **CI 构建环境**（`actions/setup-node` + `npm install` + `tauri-action`）跑在受支持的
   Node 版本上——Node 20 已 EOL，继续用等于让 CI 长期暴露在无补丁的运行时里；
2. **本地开发环境对齐**（新增 `.nvmrc`）；
3. 避免 `npm install` 在 Node 20 上因依赖 `engines` 要求而失败（`@types/node@24` 等）。

| CVE | 严重度 | 本项目的情况 |
| :--- | :--- | :--- |
| CVE-2026-143941 HTTP/2 `respondWithFD()` 在途读 use-after-free | high | 不适用：产物无 Node 运行时；构建期不启 `http2` |
| CVE-2026-143942 TLS 重协商换证书后 `authorized` 仍为 true | high | 不适用：无 mTLS |
| CVE-2026-143943 带括号 IPv6 字面量（`[::1]`）跳过 IP SAN 匹配 | high | 不适用：无 `checkServerIdentity` 路径 |
| CVE-2026-143948 crypto 解析带 `Proc-Type`/`DEK-Info` 的 PEM 公钥时同步读 stdin/TTY | high | 不适用：`src/` 内无 `createPublicKey` / `publicEncrypt` / `publicDecrypt` / `createVerify` / `encapsulate` 调用 |
| CVE-2026-143884 / 143936 HTTP/2 会话挂起与 `maxSessionMemory` 绕过 | medium | 不适用：无 `http2` |
| CVE-2026-144275 `ERR_PROXY_INVALID_CONFIG` 泄露代理凭据 | medium | 不适用：无 `NODE_USE_ENV_PROXY` |
| CVE-2026-143937 / 143938 / 143940 / 143947 PSK / SNI / CRL / session cache | medium | 不适用：无 mTLS / `addContext()` / `crl` / TLS-PSK |
| CVE-2026-143946 Permission Model 下 Buffer 路径 TOCTOU | medium | 不适用：不用 `--permission` |
| CVE-2026-144276 / 144277 TLS 会话复用跳过 `checkServerIdentity` / 主机名校验 | medium | 不适用：无自建 `https.Agent` |
| CVE-2026-143949 `net.Server` 的 `blockList` 在 Worker 转移时被丢弃 | medium | 不适用：无 `net.Server` |
| CVE-2026-144283 `secureConnection` 中 `socket.destroy()` 后仍执行请求处理器 | medium | 不适用：不监听 TLS |
| CVE-2026-123873 `v8.setHeapSnapshotNearHeapLimit()` 写出 `--allow-fs-write` 之外 | low | 不适用：不用 Permission Model |

## 4. 改动清单

| 文件 | 改动 |
| :--- | :--- |
| `.github/workflows/release.yml` | `node-version: 20` → `node-version: 24.24.0`（**修 EOL**） |
| `package.json` | 新增 `engines.node: ">=24.24.0"`（之前完全没有 `engines` 字段）；`@types/node` `^24.10.1` → `^24.19.2` |
| `package-lock.json` | `npm install` 同步：`@types/node` 升到 24.19.5、补上根 `engines`；**顺带修掉一处既有漂移**——lock 里的 `version` 还是 `0.1.0`，而 `package.json` 早就是 `0.2.3` |
| `.nvmrc`（新增） | `24.24.0` |
| `docs/security_fix_2026-12-09_node.md`（新增） | 本文件 |

### 未改动

- 业务代码零改动：`src/`、`src-tauri/` 全部未动。
- Rust 依赖（`Cargo.toml` / `Cargo.lock`）未动。
- 其余 npm 依赖版本未动。

## 5. 验证结果

本地在 **Node v24.24.0** 下执行：

| 检查 | 结果 |
| :--- | :--- |
| `npm install --legacy-peer-deps`（与 CI 同参数） | ✅ 通过 |
| `npm run build`（`tsc && vite build`） | ✅ 通过，8.58s |

> `vite build` 输出的 `(!) Some chunks are larger than 500 kB after minification`
> 是**既有告警**（`index-*.js` 1.16 MB），与本次 Node 版本变更无关。
>
> 未跑 `npm run tauri build`：那需要完整 Rust 工具链 + macOS 签名环境，
> 且本次改动不涉及 Rust 侧与打包配置。CI 的 `tauri-action` 会在打 tag 时验证。

## 6. 部署 / 发布方需要做的事

本项目没有「部署」，只有「发版」：

1. 打 tag 触发 `.github/workflows/release.yml`：

   ```bash
   git tag v0.2.4        # 或下一个版本号
   git push origin v0.2.4
   ```

2. CI 会用 **Node 24.24.0** 构建 macOS（aarch64 + x86_64）产物，产出 draft release。
3. 到 GitHub Releases 检查 draft，确认 `KeedaVault_*_aarch64.dmg` / `_x64.dmg` 都在，再发布。

> ⚠️ 本次**没有**打 tag、没有触发发版。CI 配置的改动要等下次发版才生效。

## 7. 回滚

把 `.github/workflows/release.yml` 的 `node-version` 改回 `20`、删掉 `package.json` 的
`engines` 字段、`.nvmrc` 改回不存在即可。

> 但**不建议回滚**：Node 20 已 EOL，回滚等于把 CI 放回无补丁的运行时。
> 如果 Node 24 在 CI 上出问题，正确做法是降到 `22.24.0`（Maintenance LTS，仍有补丁），
> 而不是回到 20。
