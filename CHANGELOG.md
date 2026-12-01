# Changelog

All notable changes to WebDAVrSync are documented in this file.

## 1.5.2 — 2026-12-01

### Changed

- 作者信息改为 **tarnishedxxx**（`manifest.json` 的 author / authorUrl、LICENSE、README、CONTRIBUTING）。
- 文档统一以本插件表述。
- 共享配置文件更名为 `shared-config.json`。

## 1.5.1 — 2026-12-01

### Fixed

- **移动端看不到同步进度**：Obsidian 移动端没有状态栏，`addStatusBarItem()` 的内容不会显示，
  同步时完全没有任何反馈。现在同步开始会创建一条**常驻通知**，实时显示
  `WebDAVrSync 12/34 · 35% · 文件名`，结束自动关闭。

### Changed

- `refreshStatus()` 不再在状态栏缺失时直接 return，而是改为同时更新状态栏与通知。

## 1.5.0 — 2026-12-01

### Added

- **移动端支持（iPad / Android）**：`manifest.json` 的 `isDesktopOnly` 改为 `false`。
  此前该标记会让 Obsidian 移动端直接拒绝加载插件。
- **纯 JS 的 SHA-256 / HMAC-SHA256 兜底**：iOS 的 WKWebView 可能没有
  `crypto.subtle`，此前会导致内容哈希与 FODI token 签名抛错。现在自动退回
  纯 JS 实现（与 Node crypto 结果逐字节一致，已对空串/中文/长输入/长密钥验证）。

### Notes

- 移动端首次同步会把整个远端库拉下来，文件多时较慢；建议先用「只同步指定路径」。
- 插件本身没有任何桌面专属 API（无 fs / electron / child_process），Buffer 相关路径均有兜底。

## 1.4.4 — 2026-11-16

### Added

- **网络诊断命令**（`命令面板 → 网络诊断（连通性 / 认证 / 延迟）`）：
  - 匿名 `OPTIONS`：只测路由连通性，不涉及认证
  - 带认证 `PROPFIND`：测认证与远端目录
  - 连续 3 次 `OPTIONS`：观察链路抖动
  - 结果弹出提示，并写入 `state.lastDiagnostic`（含每步状态、耗时、错误原文），
    便于事后判断是「连不上」「认证失败」还是「偶发断连」。

## 1.4.3 — 2026-11-16

### Fixed

- **状态栏显示不一致**：同步中显示「进度 · 百分比 · 文件名」，空闲时显示「上次同步时间」，
  长文件名还会把状态栏撑成两行，看起来像两种控件。现在统一为单行定宽、超长省略。
- 进度里的文件名截断从 42 字符改为 18 字符，避免挤占状态栏。

### Added

- 插件加载时弹出一条 `WebDAVrSync 插件已加载 vX.Y.Z` 提示，便于确认插件确实被启动
  （当它排在加载失败的插件之后时，不会出现任何 UI，很难判断）。

## 1.4.2 — 2026-11-16

### Added

- **内容哈希增量（SHA-256）**：新增 `contentHash` 开关。判断「远端有没有变」不再
  依赖 `etag` / `mtime`，而是比对内容哈希；远端哈希写在根目录的
  `.webdavrsync-hashes.json` 清单里（一次 GET / 一次 PUT，不是每文件一个 sidecar）。
  清单与远端元数据不一致时会自动忽略（防止信任过期数据）。
- **FODI 兼容下载（`downloadAuthMode: fodi-token`）**：部分网关（如 FODI）的 GET 会
  302 到对象存储预签名直链，而运行环境跟随重定向时会把 `Authorization` 一并带过去，
  直链因此返回 401；但去掉认证又会被网关自身拒绝。该模式改用 HMAC 签名参数
  （`token` + `te` + `ts`）走 GET，请求中完全不带认证头。
- **干跑模式（`dryRun`）**：只列出将要执行的上传/下载/删除，不写入任何文件。
- **路径白名单（`includePaths`）**：每行一个目录或文件前缀，留空表示整个库。
- **删除前确认（`verifyRemoteMissing`）**：远端列表里没看到已同步文件时，先单独
  PROPFIND 确认再决定是否删本地，避免因目录缓存延迟误删。
- **失败重试（`maxRetries` / `retryBaseDelayMs`）**：429 限流、5xx 与网络错误按指数退避重试。
- **进度细化（`progressDetail`）**：状态栏显示 `已处理/总数 · 百分比 · 当前文件名`。
- **错误落盘**：每次同步的结果写入 `state.lastSummary`（含最多 5 条错误明细），
  异常写入 `state.lastError`，便于事后定位，无需截图。

### Changed

- `remoteChanged()` 改为**时间戳优先**：时间戳可用时以时间戳为准，`etag` 仅在时间戳
  缺失时兜底。此前 OneDrive 的 etag 代次号（形如 `"{GUID},4"`）经缓存抖动会导致
  「内容完全没变却报冲突」。
- `get()` 接受 3xx 并手动跟随 `Location`；遇到 401 时去掉认证头重试一次。
- `statRemoteAfterWrite()` 在上传后多次重试读取远端属性，避免把缓存里的旧 size/etag
  记入状态。
- 401 的诊断信息整体包进 `try`，任何意外都不会覆盖原始错误。

### Fixed

- 上传/下载写状态时丢失内容哈希，导致哈希清单长期为空。
- 401 诊断代码中的属性访问缺少引号（`headers[www-authenticate]`），运行时抛
  `ReferenceError` 并掩盖真实的 401 原因。

## 1.2.3 — 2026-11-14

### Changed

- **文档合规（面向 Obsidian 社区目录审核）**
  - README 改为英文在前、中文在后：新增完整的 English 章节（功能、安装、依赖、
    注意事项、联系方式），原中文内容保留在「中文说明」下。社区目录要求 README
    必须包含英文说明。
  - 新增 `CONTRIBUTING.md`：问题反馈信息清单、开发与测试方法、PR 约定、发布清单。
- 本次仅文档变更，插件行为与 1.2.2 完全一致（`main.js` 只更新了版本号常量）。

## 1.2.2 — 2026-10-29

### Changed

- **回收站变成“只增不删”的存档**：开启“同步回收站”时，`.trash` 下的删除只在本机生效，
  不再传播到远端。
  - 本地清空回收站 → WebDAV 上的备份仍然保留，下次同步也不会把它当成新文件拉回本地；
  - 远端存档缺了某一份 → 下次同步会用本地副本补回去；
  - 另一台设备新放进回收站的文件照常下载。
  这样回收站可以当作“删除内容的最后一道保险”，而不是跟着本地一起被清空。
  需要让删除照常传播时，关闭“同步回收站”即可。

## 1.2.1 — 2026-10-26

### Fixed

- **回收站内容不再丢失**：`.trash` 以前在默认忽略规则里，远端删除一个文件时本地会把它移入
  Obsidian 回收站，而回收站又不参与同步，于是内容在本地和远端同时消失。现在回收站默认参与
  同步（新增“同步回收站”开关），删除的内容照样备份到 WebDAV。该开关优先于忽略规则里
  `.trash` 的写法，两处设置不会再互相打架。
- **符号链接目录不再卡住同步**：目录软链接（例如 `.opencode/skills/* -> copilot/skills/*`）
  以前既无法上传，也无法清理远端同名文件，每轮同步都会一直“跳过”。现在会被识别为别名目录：
  不上传、不下载，并按“删除同步”设置清理远端残留。
- **本地 mtime 精度比较**：文件系统的 mtime 可能带亚毫秒小数，直接比较会让同一份文件每次
  同步都被判定为“本地已修改”从而反复上传。现在统一取整后比较。

### Added

- **同步空目录**：新增“同步空目录”开关，开启后本地没有文件的目录也会在 WebDAV 上建立同名
  目录，浏览器里看到的目录结构与本地仓库一致。
- **加密备份上传后自动回读校验**：确认远端文件已落地且大小一致，失败时直接报出具体原因。
- 命令面板新增“创建并上传加密备份”，不用翻到设置页底部。
- 设置页显示最近一次备份的结果。

## 1.2.0 — 2026-10-26

### Added

- 加密插件配置与密钥备份（`.wdrsbackup`）：
  - 收集所有插件的 `data.json`、`manifest.json` 和 JSON/YAML/TOML/INI/CONF/TXT 配置文件；
  - 可选包含插件代码（`main.js`、`styles.css` 等）；
  - 读取 Copilot 在 Obsidian Keychain / SecretStorage 中的 API Key：
    provider 的 `apiKeyKeychainId`，以及 `copilot-v<vaultId>-...` 形式的旧版/模型级密钥；
  - 其他插件明文写入 `data.json` 的 token/key 会随配置文件进入备份；
  - AES-256-GCM + PBKDF2-SHA256（210,000 次）加密，密码不保存；
  - 本地下载 + WebDAV 上传，支持保留最近 N 个备份；
  - 从本地 `.wdrsbackup` 或远端备份列表恢复；
  - 恢复前生成 `.pre-restore-*.bak`，恢复 Copilot 密钥到 Keychain。
- 备份文件夹默认 `.webdavrsync-backups`，已加入同步忽略规则，避免被普通同步拉回本地。

### Changed

- 版本号升至 1.2.0。
- 设置项新增 `backupFolder`、`backupKeep`、`backupIncludePluginCode`。
- 使用手册增加加密备份/恢复、Copilot Keychain 机制和安全说明。

### Tested

- 29 个 Bun 集成测试通过，新增插件备份收集、Copilot Keychain 密钥、明文 token 扫描、
  加密/解密、恢复、SecretStorage 不可用、manifest 恢复策略等用例。

## 1.1.0 — 2026-10-26

### Added

- 配置导出 / 导入：
  - 导出含密码的 JSON，可直接在另一台机器恢复全部设置；
  - 导出不含密码的 JSON，导入时保留当前密码；
  - 可直接导入插件目录下的 `data.json`（只读取 settings，忽略 state）；
  - 导入前弹窗显示服务器、根目录、密码处理方式；
  - 服务器或远程根目录变化时自动清空文件对照表。
- 专门的 `使用手册.md`，包含其他机器安装、配置导入导出、SFTPGo/Unraid 故障排查。
- `CHANGELOG.md`。

### Changed

- 连接失败提示现在包含实际请求 URL，并提示检查 SFTPGo 的 Docker 端口映射和防火墙。
- 设置加载统一经过 `normalizeSettings`，自动修正非法间隔、冲突策略等字段。
- 版本号升至 1.1.0。

### Tested

- 20 个 Bun 集成测试通过，新增配置导出/导入、密码保留、状态清空/保留、无效配置拒绝等用例。

## 1.0.0 — 2026-10-25

### Added

- 本地 Obsidian 仓库与 WebDAV 双向同步。
- 上传、下载、删除传播、冲突副本。
- 手动同步、启动同步、定时同步、编辑停止后自动同步。
- 可选同步 `.obsidian` 配置；本插件目录始终排除。
- 忽略规则 glob、内容校验、状态栏进度。
- `install.ps1` 安装脚本和 MIT 许可证。
