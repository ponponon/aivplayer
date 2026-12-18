# AIVPlayer 版本发布手册

本文档记录当前项目的正式发布流程，目标是让任何维护者都能按同一套步骤发布新版本。

当前发布入口仍是 GitHub Release；视觉模型、平台特定 Vision Pack 和官网当前版本的安装包由发布工作流同步到 Cloudflare R2。GitHub Release 是完整历史版本的权威来源，R2 只承担官网的低延迟下载入口，不替代 GitHub Release 的安装包校验，也不进入正式安装包资产清单。

## 一、发布链路总览

    修改版本号
      ↓
    本地检查与 release dry-run
      ↓
    提交版本变更
      ↓
    检查 push readiness
      ↓
    推送 main
      ↓
    创建并推送 v<version> tag
      ↓
    GitHub Actions 自动触发
      ├─ FFmpeg 归档地址预检
      ├─ macOS 构建
      ├─ Windows x64 构建
      ├─ Windows arm64 构建
      ├─ Linux x64 构建 → Snap x64 构建
      └─ Linux arm64 构建 → Snap arm64 构建
      ↓
    汇总安装包、更新元数据与 Vision Pack
      ↓
    上传 Vision Pack 到 Cloudflare R2
      ↓
    版本、格式、架构、资源、证据和 SHA-256 校验
      ↓
    创建 GitHub Release
      ↓
    通过 GitHub API 回读并校验远端资产
      ↓
    将当前版安装包同步到 R2，删除所有更早下载对象并更新只包含当前版本的稳定清单

正式发布工作流位于 `.github/workflows/release.yml`，由以下事件触发：

- 推送匹配 `v*` 的 Git tag，例如 `v0.6.0`；这是正式发布方式。
- 手动执行 `workflow_dispatch`；默认用于 `verify_only` 预演。如果某个 tag 已经推送但 Release 尚未创建，可在包含修复的分支上将 `verify_only` 设为 `false` 重跑该 tag；已发布版本不得用此方式覆盖资产。

### Release 文案约定

每个正式版本都必须在 `docs/releases/v<version>.md` 保存可直接展示在 GitHub Release 的正文。发布工作流会在创建 Release 前校验该文件并通过 `body_path` 使用它；缺少文案时，发布会在上传资产前失败。

正文只使用英文，不在同一条 Release 中重复放置中文翻译或其他语言版本。按清晰结构组织：先写用户可感知的 `Features`、`Performance and Reliability`、`UI Improvements` 和 `Bug Fixes`；在底部使用英文的 `Downloads` 标题，按 Windows、macOS、Linux 分平台，并把架构与安装包格式直接写成链接；最后保留 `Full Changelog`。需要本地化说明时，放到 README 或官网对应语言页面，不要复制进 GitHub Release 正文。

下载镜像使用发布工作流同步后的 R2 公共路径：`https://releases.quniv.cn/aivplayer/releases/<version>/<asset>`。Release 正文中统一称为 `Downloads` 或 `Download mirror`，不要使用面向特定地区的标题。链接中的资产名称必须与 `release-manifest.json` 和 GitHub Release 完全一致；如果某个平台没有对应架构，只展示实际存在的安装包，不编造链接。

发布工作流会检查当前版本的 Release 文案不能包含中、日、韩字符。当前版本已按此规则整理；其余历史版本文案不回溯改写，后续新增文案必须遵循英文单一正文规则。

## 二、发布前准备

### 1. 确认版本规则

应用版本来自 `package.json` 的 `version` 字段，必须是三段式版本，例如 `0.6.0`。正式 tag 必须是对应的 `v` 前缀形式：

    package.json: 0.6.0
    Git tag:      v0.6.0

已发布版本视为不可变版本。不要移动或复用已经推送过的 tag；如果安装包内容发生变化，应递增版本号并创建新的 tag。

### 2. 更新版本号

推荐使用 npm 同时更新 `package.json` 和 `package-lock.json`：

    npm version 0.6.0 --no-git-tag-version

然后确认两个文件中的版本一致：

    node -e "const p=require('./package.json'); const l=require('./package-lock.json'); console.log({package:p.version, lock:l.version})"

如果本次版本包含明显的用户可见功能或修复，同时检查是否需要更新 README、版本说明或 Cloudflare Pages 页面。不要为了发布流程本身编造额外功能说明。

### 3. 固定 FFmpeg 构建源

`.github/workflows/release.yml` 中的 Windows / Linux FFmpeg 归档来自 `BtbN/FFmpeg-Builds`。上游只保留最近 14 个日构建；每月最后一个构建会保留两年。发布固定版本时应使用月末构建 tag，避免 pin 到很快过期的日构建；不要使用会浮动的 `latest` 替代固定版本。

更新 FFmpeg 时，需同步修改版本号、构建 revision、月末 release tag、四个平台的归档 URL 和 SHA-256，以及 macOS 官方源码包的 SHA-256。确认四个平台资产都属于同一 tag；发布工作流的 `Verify pinned FFmpeg archives` job 会先检查地址可用性，各平台下载步骤仍会校验归档 SHA-256。

### 4. 本地验证

最低检查集：

    npm run typecheck
    npm run release:dry-run
    npm test

`release:dry-run` 会使用小型 fixture 模拟 macOS、Windows 和 Linux 的产物，验证平台契约、安装包格式、合并 evidence、版本、manifest 和 SHA-256。它不会联网、不会创建 Release，也不会上传文件。

完整 `npm test` 如果遇到需要监听本机端口或访问宿主运行时的测试，应在宿主权限环境中重跑并记录真实结果；不能把默认沙盒的 `EPERM` 直接当成代码回归。

### 5. 检查版本差异

发布前确认工作区只包含预期修改：

    git diff --check
    git status --short
    git diff -- package.json package-lock.json

提交前检查新增内容中没有 API key、token、密码、私钥或其他敏感信息。尤其不要把本地签名文件、证书、云服务凭据和安装包提交到 Git 仓库。

### 6. GitHub Actions 签名密钥

从注册账号到用户双击的完整流程图（含「做一次 / 每个 App / 每次发布」的频次区分）见 `docs/macos-distribution-flow.html`。

macOS 发布需要在 GitHub Actions Secrets 中配置以下变量：

- `MACOS_CSC_LINK`：`.p12` 文件的 Base64 内容；
- `MACOS_CSC_KEY_PASSWORD`：导出 `.p12` 时设置的密码；
- `APPLE_API_KEY`：App Store Connect API Key 的 `.p8` **正文**（不是路径）；
- `APPLE_API_KEY_ID`：该 Key 的 10 位 ID；
- `APPLE_API_ISSUER`：该 Key 的 Issuer ID（UUID）。

公证用 **App Store Connect API Key**，不走 Apple ID + App 专用密码：API Key 不绑定个人账号、可单独吊销，也不会因为改 Apple ID 密码而失效，更适合 CI 长期使用。证书与 API Key 必须属于同一个团队，否则签名会过、公证一定失败。

`APPLE_API_KEY` 装的是 `.p8` 的文件内容，而 `electron-builder` 会把这个环境变量当成**文件路径**去打开，因此所有打包命令都必须显式带 `-c.mac.notarize=false`，由工作流自己跑 `notarytool`；不能只改环境变量不改打包参数。

工作流会把 `.p12` 导入临时钥匙串 `signing_temp`，设置 `codesign` 的访问权限，并在任务结束时清理。`.p8` 落在 `$RUNNER_TEMP`，步骤结束时 `trap` 删除。不要把 `.p12`、`.p8`、私钥、导出密码或 Issuer ID 写入仓库文件、workflow 明文或 Release 资产。

这 5 个值用 `scripts/set-macos-signing-secrets.sh --p12 <证书.p12> --p8 <AuthKey_XXXX.p8>` 写入：脚本校验证书类型必须是 `Developer ID Application`、校验 `.p8` 是有效私钥，并从文件名推断 Key ID；所有密码用 `read -s` 读取、通过 stdin 交给 `gh secret set`，不打印、不进 shell history、不落在命令行参数里。手工设置时也必须遵循同样的约束（`gh secret set NAME < 文件`，不要用 `--body`）。

判断证书类型：`security find-identity -v -p codesigning` 列出本机全部身份。`Apple Development: xxx (TEAMID)` 只能在本机调试，**不能分发、不能公证**；分发必须 `Developer ID Application: xxx (TEAMID)`。同一台机器同时存在两种身份时，凭据和证书必须来自同一个团队，否则签名会过、公证一定失败。

macOS job 会先只生成签名 `.app`，再使用 `notarytool` 提交并显式轮询公证状态，最多等待 60 分钟；只有状态为 `Accepted`、完成 staple 和验证后，才会用 `--prepackaged` 生成 DMG / ZIP。这样 Apple 公证队列或网络异常会在独立步骤中暴露，不会被误判为 DMG 打包卡住。

macOS 的 `--dir` 目标不会自动生成 `app-update.yml`；因此必须把固定的 `resources/app-update.yml` 配置作为 macOS 专属 `extraResources` 在签名前放入 `.app`。Windows / Linux 继续使用 electron-builder 原有的更新元数据生成流程。不能在签名后再改写应用资源；后续 `release:check-packaged-resources` 只对 macOS 校验该文件存在且包含完整配置，防止自动更新正常构建但在安装后报 `ENOENT`。

同一个 macOS 资源门禁还会递归检查 `Contents/Resources/heif`、`ffmpeg` 和 `whisper.cpp` 下的 native runtime 文件是否具备所有者写权限。可执行文件保持 `0755`，动态库和 sidecar 至少为 `0644`；否则 ShipIt 清理 quarantine 属性时可能以 `Permission denied (Code 13)` 放弃更新。

### 7. 更换 Apple 签名团队

迁移到新的 Apple Developer 团队时，仓库代码不需要改动：`electron-builder.yml` 的 `mac` 段不写死 `identity`，验签步骤只用 `codesign --verify` / `stapler` / `spctl`，不比对团队。只需要替换 5 个 Secrets：

- `MACOS_CSC_LINK` / `MACOS_CSC_KEY_PASSWORD`：新团队的 **Developer ID Application** 证书（含私钥导出的 `.p12`）及其导出密码；
- `APPLE_API_KEY` / `APPLE_API_KEY_ID` / `APPLE_API_ISSUER`：新团队在 App Store Connect → Integrations 生成的 API Key（`.p8` 正文）、Key ID、Issuer ID。`.p8` 只能下载一次，丢失只能吊销重建。

`appId` / bundle identifier 必须保持 `cn.quniv.aivplayer` 不变，否则用户数据目录和更新渠道都会断。新团队在 App Store Connect 的协议必须已经签署，否则公证会返回 `403 A required agreement is missing or has expired`，与证书无关——这个报错通常意味着当前 Secrets 还挂着某个协议过期的旧团队。

**Developer ID 证书只有 1 年有效期，必须每年续签**。2027-02-01 之后旧的 Developer ID 证书颁发机构到期，由 G2 Sub-CA 签发的新证书有效期为一年，因此申请时若被要求选择中介机构，只能选 `G2 Sub-CA (Xcode 11.4.1 or later)`。同团队最多同时持有 5 张 Developer ID Application 证书，可以在旧证到期前先建好新的再替换 Secrets。证书过期不影响已发布软件：Gatekeeper 在用户**安装时**校验证书，只要签名当时证书有效，过期后旧版本仍可下载运行；但新版本和更新必须用新证书重签。若证书被**吊销**则相反，已安装的应用也无法再启动。

更换签名身份有两个必须提前告知用户的后果：

1. **macOS 自动更新跨不过签名身份**：Squirrel.Mac 用当前运行 app 的 designated requirement（含 Team ID）校验更新包，旧签名版本拿到新签名 zip 会被拒绝，只能手动下载 DMG 覆盖安装一次；发布说明必须写明。
2. **`safeStorage` 里保存的密钥会解不出来**：Keychain ACL 绑定签名身份，切换后 `decodeSecretValue` 返回 null，用户需要在设置里重新填写 API Key（代码已降级处理，不会崩溃）。

验证方式：改完 Secrets 先跑一次 `verify_only` 的 Release workflow，确认 `build-macos` 的签名与公证通过，再正式发布。

### 8. macOS 分发物的三层签名

用户下载的是 DMG，不是 `.app`，所以 macOS 侧要签三个层次，缺一层都会在别人的机器上被 Gatekeeper 拦：

1. **`.app` 本体**：`electron-builder` 用 `mac.identity` 签名（打包必须带 `-c.mac.notarize=false`，见第 6 节的环境变量说明），公证由 `build-macos` 的 `Notarize macOS app` 步骤用 `notarytool` 提交并 `stapler staple` 到 app 上。
2. **DMG 容器**：`electron-builder` 默认**不签** DMG。`electron-builder.yml` 里必须显式写 `dmg.sign: true`，否则下载下来的 DMG 被 `spctl` 判成 `no usable signature`。
3. **DMG 公证**：`stapler staple` 只能盖已经公证过的对象。DMG 是 `.app` 打包完之后才生成的容器，electron-builder 的公证不会覆盖它，所以 `Notarize macOS disk image` 步骤单独提交一次 `notarytool submit`、轮询 `notarytool info`，再 `stapler staple` / `stapler validate`。

顺序不可调换：**先签 DMG → 再公证 DMG → 再 staple**。`stapler staple` 会把 ticket 追加进磁盘映像，改变文件字节和长度，因此这一步之后必须执行 `npm run release:refresh-mac-dmg-checksum -- --metadata release/latest-mac.yml --dmg <dmg>`，把 `latest-mac.yml` 里那条 DMG 的 `sha512` / `size` 重新算一遍；否则发布清单元数据和实际产物不一致（Squirrel 只读 ZIP 那条，但下载页和校验脚本读的是 DMG 那条）。

`Verify macOS signature and notarization` 步骤是验收关口，`.app` 和 DMG 各查一遍：

    codesign --verify --deep --strict --verbose=2 "$app_path"
    xcrun stapler validate "$app_path"
    spctl --assess --type execute --verbose=4 "$app_path"
    codesign --verify --verbose=2 "$dmg_path"
    xcrun stapler validate "$dmg_path"
    spctl --assess --type open --context context:primary-signature --verbose=4 "$dmg_path"

注意 DMG 的 `spctl` 必须带 `--type open --context context:primary-signature`：它评估的是"能不能挂载"，用 `--type execute` 查 DMG 一定失败。

公证失败时，`release/dmg-notarization-info.json` 和 `release/dmg-notarization-log.txt` 会作为 `release-evidence-macos` 证据上传，直接看 log 里的 `issues` 字段，不要靠猜。

## 三、提交、检查并触发正式发布

### 1. 提交版本变更

使用项目约定的中文 commit message：

    git add package.json package-lock.json
    git commit -m "chore(发布) : 准备 0.6.0 版本"

如果还有与本版本直接相关的文档或代码变更，应一并审阅并按范围提交；不要把无关的本地修改混入发布提交。

### 2. 执行 push 前审计

先确保远端 `main` 已经是最新，然后执行只读审计：

    git fetch origin main
    npm run release:check-push -- --base-ref origin/main

该命令检查：

- 工作区是否干净；
- 相对 `origin/main` 的变更是否可追踪；
- commit message 是否符合项目格式和长度限制；
- 新增内容是否命中常见敏感信息模式；
- 内部计划文件是否误进入提交；
- 脚本自身不会执行 push 或 workflow 写操作。

### 3. 推送提交和 tag

审计通过后，先推送版本提交，再创建并推送正式 tag：

    git push origin main
    git tag -a v0.6.0 -m "发布 v0.6.0"
    git push origin v0.6.0

最后一个命令会触发 `Release` workflow。tag 推送前必须再次确认：

    git show -s --format='%h %s' HEAD
    git show -s --format='%D' v0.6.0
    git status --short

工作区应保持干净，tag 应指向刚刚推送的版本提交。

## 四、GitHub Actions 会做什么

### 1. 五个平台构建 job

以下五个构建 job 必须全部成功，`publish-release` 才会开始：

| Job | 目标 |
| --- | --- |
| `build-macos` | macOS arm64 安装包 |
| `build-windows` | Windows x64 安装包 |
| `build-windows-arm64` | Windows arm64 安装包 |
| `build-linux` | Linux x64 安装包 |
| `build-linux-arm64` | Linux arm64 安装包 |

每个平台在打包前会准备并检查 FFmpeg、HEIF 和 whisper.cpp，并单独构建只含当前平台原生依赖的 Vision Pack；SigLIP2 模型不再进入安装包，而是使用固定 revision 从 R2 下载。流水线同时检查二进制架构、打包后资源、安装包格式、体积报告和平台产物契约。构建 job 只上传 workflow artifact，不直接创建 GitHub Release。

### 2. `publish-release` 汇总和门禁

汇总 job 会按以下顺序执行：

1. 下载五个平台的 workflow artifact。
2. 通过 `release:assemble-artifacts` 合并安装包和更新元数据。
3. 检查 macOS、Windows、Linux 安装包格式。
4. 合并并校验五个平台的 evidence 报告。
5. 检查 `v<package.json.version>` 与输入 tag 完全一致。
6. 检查 `latest*.yml` 的版本、`url` / `path` 引用和实际文件名。
7. 生成并校验 `release-manifest.json`，记录资产大小与 SHA-256。
8. 创建 GitHub Release 并上传正式资产。
9. 把五个平台的 Vision Pack 上传到 R2：版本 manifest 使用版本 / 平台 / 架构路径，内容归档使用 revision / 平台 / 架构路径；如果 revision 已存在则复用已有归档校验值。
10. 通过 GitHub API 回读 Release 资产，重新下载并校验大小、SHA-256 和 manifest 内容。
11. 将当前版安装包写入 R2 的 `aivplayer/releases/<version>/`，更新 `download-manifest.json`，并删除所有更早版本的安装包对象。
12. 保存不含凭据的远端校验报告作为 workflow artifact。

任何一个门禁失败，后续发布步骤都不应被视为成功。特别是“跳过了某个可选步骤”不能等同于“远端同步成功”。

### 3. GitHub Release 中应出现的资产

正式资产由 artifact policy 控制，主要包括：

- macOS：`.dmg`、`.zip`、`latest-mac.yml`；DMG / ZIP 使用 Developer ID Application 签名并由 GitHub Actions 公证；
- Windows：x64 / arm64 `.exe`、合并后的 `latest.yml`；
- Linux：x64 / arm64 `.AppImage`、`.deb`、`.snap`、`latest-linux.yml`、`latest-linux-arm64.yml`；x64 和 arm64 Snap 分别由独立的 electron-builder snapcraft target 构建，使用 core24 / strict 和 LXD 隔离，并作为 Release 资产发布；配置 `SNAP_CSC_LINK` 时同时上传到 Snap Store。
- 更新辅助文件：`.blockmap`；
- 发布审计清单：`release-manifest.json`。

平台 evidence 报告和合并 evidence 报告只作为 Actions artifact 保存，不应出现在 Release 下载资产中。

### 4. R2 视觉资源路径

- SigLIP2：`https://releases.quniv.cn/aivplayer/models/siglip2/<revision>/<file>`。
- Vision Pack 版本映射：`https://releases.quniv.cn/aivplayer/vision-pack/<version>/<platform>-<arch>/manifest.json`；内容归档：`https://releases.quniv.cn/aivplayer/vision-pack/<revision>/<platform>-<arch>/vision-pack.tar.gz`。
- Vision Pack 的 `<revision>` 由平台依赖内容计算，同一依赖内容只上传一份归档；版本 manifest 只负责指向对应 revision。
- 旧版 version/platform manifest 可能没有 `revision`；客户端会兼容读取 `<version>/<platform>/vision-pack.tar.gz`，新发布不得再生成这种清单。
- Vision Pack 下载前校验远程 manifest，下载后校验归档 SHA-256，并使用临时目录原子替换和 `active.json` 指针切换到用户数据目录。
- 发布工作流在上传 Vision Pack 后会通过公开域名回读 manifest，并重新计算归档 SHA-256；不能只看 `wrangler` 命令返回成功。
- Vision Pack 内容目前采用追加式保留策略，不在发布时自动删除历史 revision；这是为了保证旧版应用和历史版本 manifest 仍可恢复。未来清理时必须先枚举所有仍被支持版本 manifest 引用的 revision，再删除无引用内容，不能按版本目录直接删除内容归档。

### 5. 官网桌面下载路径

- 官网读取稳定清单：`https://releases.quniv.cn/aivplayer/releases/download-manifest.json`。
- 安装包路径按版本隔离，例如：`https://releases.quniv.cn/aivplayer/releases/0.6.0/<asset>`。
- R2 只保留清单中的最新一个正式版本；更早版本统一从 GitHub Releases 下载。
- 发布工作流使用 `scripts/publish-release-downloads.mjs`；首次启用时，在 `Sync AIVPlayer Downloads` workflow 手动填入已发布 tag（默认 `v0.6.0`），即可把现有版本补齐到 R2。
- 官网不会把浏览器暴露的 `MacIntel` 直接当成真实 x64 架构；当 macOS 架构信息不可用时，会从当前平台清单中选择可用安装包。若未来补充 x64 资产，重新生成 Release 清单后即可在手动选择器中出现该选项。

该同步脚本只使用 `CLOUDFLARE_API_TOKEN` 完成 Pages 发布、R2 对象上传、清单更新和旧对象清理，不需要额外的 R2 S3 Access Key / Secret。当前 Cloudflare R2 REST 上传接口的单对象上限是 300 MB；脚本会在网络上传前拒绝更大的安装包，当前 v0.6.0 / v0.5.6 发布资产必须保持在该限制内。Actions 账号级别权限配置为：`Pages Read`、`Pages Write`、`Workers R2 Storage Write`（控制台有时显示为 R2 Storage 的 Edit）以及 `User → Memberships → Read`（供 Wrangler 读取账号成员关系）。`CLOUDFLARE_ACCOUNT_ID` 继续放在 Actions Variables 中，不要写入仓库。

超过 300 MiB 的模型等大文件使用 `scripts/upload-r2-multipart.py`。脚本会把本地 SHA-256 写入断点状态和 R2 对象元数据；文件内容变化时不会复用旧分片，合并后还会校验远端大小和 SHA-256 元数据。旧的 v1 状态文件不应继续续传，使用 `--restart` 创建新的 Multipart Upload。

- 0.6.0 仍将 FFmpeg、HEIF 和 whisper.cpp 内置；后续如需继续瘦身，可单独评估它们的按需下载。

## 五、正式发布后的检查

在 GitHub Actions 页面确认：

- `build-macos`、`build-windows`、`build-windows-arm64`、`build-linux`、`build-linux-arm64` 全部为绿色；
- `publish-release` 为绿色；
- `Create GitHub Release` 已执行，而不是被 `verify_only` 跳过；
- `Verify GitHub remote assets` 已执行并通过；
- GitHub Releases 页面出现目标版本和预期安装包；
- Release 的 tag 指向本次版本提交；
- Windows / Linux 的 `latest*.yml` 存在，且引用的安装包在同一个 Release 中。

命令行查看最近运行：

    gh run list --workflow Release --limit 5
    gh run view <run-id>
    gh release view v0.6.0

最终下载验证至少抽查一个 macOS、一个 Windows 和一个 Linux 安装包；对大文件不要只看文件名，优先检查 GitHub 页面显示的大小和 SHA-256。

## 六、正式发布前预演：`verify_only`

GitHub Actions 的 `workflow_dispatch` 支持 `verify_only` 输入。使用方式：

1. 在 GitHub Actions 打开 `Release` workflow。
2. 选择包含目标版本号的分支或提交。
3. 填写 `tag`，例如 `v0.6.0`。
4. 将 `verify_only` 设置为 `true`。
5. 等待五个平台构建和汇总门禁完成。

该模式仍会真实构建并检查全部平台产物、evidence、版本和 manifest，但会跳过：

- 创建 GitHub Release；
- GitHub 远端资产回读。

它适合验证 CI 构建环境、原生运行时和产物命名，不会证明 Release API 上传本身成功。预演通过后，仍需要推送正式 tag 才会进行实际发布。

本地快速预演只需执行：

    npm run release:dry-run

## 七、失败处理规则

### 构建 job 失败

先看具体平台 job 的第一处失败，不要只看最后的 `publish-release`。如果是下载超时、Runner 临时故障或缓存问题，可以在同一个 workflow 中重跑失败 job；如果是代码、依赖或产物命名问题，应修复后创建新的提交并重新预演。

### 汇总门禁失败

常见原因包括：

- tag 与 `package.json` 版本不一致；
- `latest*.yml` 引用了不存在或命名不一致的安装包；
- 平台 evidence 缺失、重叠或哈希漂移；
- 安装包格式或二进制架构检查失败；
- 合并目录中的文件集合与 manifest 不一致。

这类失败不应通过删除检查或手动改 Release 资产来绕过。修复根因后，使用新的版本号和新的 tag 重新发布。

### Release 已创建但远端回读失败

先确认失败是网络临时错误还是资产大小 / 哈希真的不一致。不要立即覆盖同一版本的安装包；已发布版本按不可变版本处理。若资产确实错误，修复后递增版本并重新创建 Release。

### 页面没有出现新版本

按以下顺序检查：

1. tag 是否已经推送到 GitHub；
2. `Release` workflow 是否被触发；
3. 五个平台构建是否全部成功；
4. `publish-release` 是否被依赖 job 阻塞；
5. Release 是否被创建为 draft 或仍在处理中；
6. tag 是否指向了包含目标 `package.json` 版本的提交。

## 八、发布前检查清单

- [ ] `package.json` 和 `package-lock.json` 版本一致。
- [ ] 版本号符合“主版本.次版本.修订版本”格式。
- [ ] README、更新说明和 Pages 页面已按需同步。
- [ ] `npm run typecheck` 通过。
- [ ] `npm run release:dry-run` 通过。
- [ ] `npm run release:report-package-size -- --directory release` 已生成体积报告。
- [ ] `npm run flatpak:check` 通过；`flatpak/cn.quniv.aivplayer.metainfo.xml` 的 `<release version>` 与 `package.json` 版本一致（否则 Flatpak 静态检查会失败）。
- [ ] `npm test` 通过，宿主相关测试已在正确环境复核。
- [ ] `git diff --check` 通过。
- [ ] 没有敏感信息、签名文件或大体积安装包进入 Git 提交。
- [ ] commit message 符合项目格式。
- [ ] `npm run release:check-push -- --base-ref origin/main` 通过。
- [ ] 版本提交已经推送到 `main`。
- [ ] `v<version>` tag 指向正确提交并已推送。
- [ ] 五个平台构建和 `publish-release` 全部成功。
- [ ] macOS 安装包内部包含有效的 `Contents/Resources/app-update.yml`，自动更新配置门禁通过。
- [ ] macOS 打包资源中的 native runtime 权限门禁通过，没有只读 `.dylib` / sidecar。
- [ ] GitHub Release 资产、tag、更新元数据和远端回读校验均正常。
- [ ] R2 稳定下载清单只包含当前版本，所有旧版本对象已清理，历史版本链接指向 GitHub Releases。

## 九、相关文件和命令索引

| 用途 | 文件或命令 |
| --- | --- |
| 正式工作流 | `.github/workflows/release.yml` |
| 版本检查 | `scripts/check-release-version.mjs` / `npm run release:check-version` |
| 平台产物检查 | `scripts/check-platform-release-artifacts.mjs` / `npm run release:check-platform` |
| 安装包格式检查 | `scripts/check-release-package-formats.mjs` / `npm run release:check-formats` |
| evidence 检查 | `scripts/check-platform-evidence.mjs` / `npm run release:check-evidence` |
| 产物汇总 | `scripts/assemble-release-artifacts.mjs` / `npm run release:assemble-artifacts` |
| manifest 生成与校验 | `scripts/release-manifest.mjs` / `npm run release:create-manifest`、`npm run release:check-manifest` |
| 本地发布演练 | `scripts/release-dry-run.mjs` / `npm run release:dry-run` |
| Flatpak 静态检查 | `scripts/check-flatpak.mjs` / `npm run flatpak:check` |
| push 前审计 | `scripts/check-release-push-readiness.mjs` / `npm run release:check-push` |
| GitHub 远端校验 | `scripts/verify-remote-release.mjs` / `npm run release:verify-remote` |
| 官网下载同步 | `scripts/publish-release-downloads.mjs` / `npm run release:publish-downloads` |

如果修改了发布工作流、产物命名、平台构建矩阵或下载分发方式，必须同步更新本文档，并至少重新执行本地 dry-run、相关单测和 TypeScript 检查。
