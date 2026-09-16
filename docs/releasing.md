# 发行维护

当前 GitHub 为 `kuaidaili/kdl-agent-cli`，npm 使用公司用户 `kuaidaili` 的 `@kuaidaili/kdl-agent`，本轮不创建 npm Organization。当前正式版 `0.1.0` 已公开；个人包与历史附件保留，迁移步骤见[安装指南](./install.md#从个人包迁移)。

## 0.1.0 正式发行结果（2026-09-16）

- [GitHub Release](https://github.com/kuaidaili/kdl-agent-cli/releases/tag/v0.1.0) 与 [npm 精确版本](https://www.npmjs.com/package/@kuaidaili/kdl-agent/v/0.1.0) 已公开，源码 `580b8311923c04d724f4ef35fbf37622cbe0bccd`；latest=0.1.0，beta 保留 beta.5。
- [候选/五平台/Release](https://github.com/kuaidaili/kdl-agent-cli/actions/runs/35049526212) 通过；[公司 Trusted Publishing](https://github.com/kuaidaili/kdl-agent-cli/actions/runs/35050241296) 完成真实 OIDC 发布并提供 provenance。首次执行因 registry 可见性延迟而超时，包被 npm 接受后回读确认，不重发或覆盖候选；同候选重跑已成功，只校验既有版本。
- 公开 npm 包 22,346 字节、12 个允许文件，SHA256 `377d114438e6ad601794424e1769762e1b19a43a406b1067ff1cf1d04567835b`。匿名 registry 下载与 Release 逐字节一致，integrity 匹配；provenance 的公司仓库、tag、workflow、commit 与包哈希全部一致。
- 隔离 prefix 安装固定公开包及 registry 精确版本成功（当前机器直连 GitHub 下载超时，使用已有 HTTPS_PROXY 完成），`--version` 为 0.1.0 与上述 commit；本地 npm 41 项、Python 4 项发行回归通过。未创建或读取业务凭证。
- macOS 暂未签名；三项服务验收按[首发决定](./release-0.1.0.md)保留待完成。正式环境随后已由发布负责人确认上线，但完整服务运行验收不能由软件发行推断。


## 2026-09-16 首发准备历史

官网及公开正文的 stg3 链接已切换 www，官网安装固定公司 `@0.1.0`；npm 40 项回归通过。2026-09-16 已确认先发行 CLI 0.1.0，三项检查保留为服务上线验收；同版本记录使用 `deferred-to-service-rollout`，不伪造 passed。该例外仅限 0.1.0 且必须包含审核人、日期、决定证据及具体缺项；后续版本仍要求通过。见[首发记录](./release-0.1.0.md)。

## 稳定发行准备验收（2026-09-14 历史记录）

- 包版本、锁文件、当前安装说明、API 资源链接与配套 Skill 已统一为 `0.1.0`，尚未创建稳定 tag、Release 或 npm 版本。既有 beta.5 产物保留。
- 当前门禁仅保留 `business-e2e`、`production-operations`、`public-entry`；须有真实证据后生成同版本验收记录。客户端人工平台、最低系统与 Apple 签名公证门已取消；macOS 暂未签名，保留自动烟测、Windows 权限回归和 HTTPS/SHA256/来源校验。
- 调整门禁后的 [CI](https://github.com/kuaidaili/kdl-agent-cli/actions/runs/34825090319) 三系统测试与构建通过；版本同步后的验证另按当前工作区执行，不复用旧候选作为最终发行包。
- 0.1.0 版本同步后 npm 40 项回归通过；beta 用例固定独立版本，稳定版 latest/provenance 回归通过。
- 最终固定候选、公司 Trusted Publisher 实际 OIDC 发布及 provenance、匿名安装/升级仍待完成。官网及文档 stg3 链接留到发布前最后切换。

## 公司 beta.5 发行记录（历史）

- 2026-09-14 已公开 [GitHub Release](https://github.com/kuaidaili/kdl-agent-cli/releases/tag/v0.1.0-beta.5) 和 [npm 包](https://www.npmjs.com/package/@kuaidaili/kdl-agent/v/0.1.0-beta.5)，源码 `aa10cdb3dc4c1bee6901d3ad28fd9f0eb1d83d4a`；[候选、五平台与 Release](https://github.com/kuaidaili/kdl-agent-cli/actions/runs/34815938364)全部通过。
- 35 项 npm 回归、Go race/vet 通过；15 个附件校验通过，npm 包 21,767 字节，SHA256 `914f721549ec97148217a7e848e0f19cad149c723249c8dbf0aebc03ce39c74b`，匿名 registry 下载与 Release 及 registry integrity 一致。
- 旧个人 beta.4 CLI/Skill 实装、旧包冲突保护、失败后恢复旧版和匿名 npx 迁移公司 beta.5 通过；同版本重试及公司包 `update check` 的 `up_to_date` 通过。公司 Skill 与同 tag 一致，保留配置且未创建凭证文件。
- 首发使用公司账号手工发布，无 OIDC provenance；Trusted Publisher 已绑定并回读确认，限定公司仓库 `publish-npm.yml` / `npm-production`。新绑定实际 OIDC 发行待下一需要发布的版本验证，不重发 beta.5。
- [npm 流水线](https://github.com/kuaidaili/kdl-agent-cli/actions/runs/34816218128)审批后校验既有精确版本内容一致并跳过重复发布，不移动 dist-tag；该成功结果不作为公司 OIDC 实发证据。
- 公司包 `beta` 与首次建包自动附加的 `latest` 均指向 beta.5；只推荐精确 beta 或 `@beta`。旧个人包保留，迁移弃用提示尚未设置；稳定验收与官网部署分别跟进。

旧日期章节仅记录当时状态；其中“待发行/OIDC 待验证/latest=beta.5”已被 0.1.0 正式发行结果取代，不作为当前操作指令。

## 公司发行身份

- GitHub 为 `kuaidaili/kdl-agent-cli`，公司 npm 包为 `@kuaidaili/kdl-agent`；公司包已创建，不重复首次手工发布。
- `v*` tag 保护及 `github-release`、`npm-production` 环境审批继续保留，维护者按仓库权限审批。
- Trusted Publisher 绑定公司仓库、`publish-npm.yml`、`npm-production`，0.1.0 已完成实际 OIDC/provenance 发行；后续发布复用绑定并逐版验证。
- 稳定版发布 latest，beta 使用 beta；官网当前固定 0.1.0。历史个人包保留，迁移弃用提示尚未设置；公司版安装及旧版恢复路径已经验证。

## 首次 beta 发布记录

beta.3 已发行：源码 `75934e505a6355bbe71b3db998c3026f6f8ff318`，[候选、五平台与 Release](https://github.com/gizaZerozhang/kdl-agent-cli/actions/runs/34465026715)全部通过，自动派发 [npm Trusted Publishing](https://github.com/gizaZerozhang/kdl-agent-cli/actions/runs/34465592589) 成功。包 SHA256：`8618dc172bdf4877da6dbc3aaed7a140e7152747271fa8430964e382837bf63c`，registry integrity 匹配并提供 provenance；beta 指向 beta.3，latest 保留 beta.1。本机隔离环境按原样 npx 完成 beta.2→beta.3 CLI/Skill 同步升级，匿名版本检查通过，无凭证落盘。`npm exec --package=...` 替代写法会干扰嵌套 skills 调用，不属于已验证入口。

beta.2 发行记录：`v0.1.0-beta.2`，源码 `b96a7061450d8b4c6899c52442307ac0ba9fdb89`。[候选与五平台验证](https://github.com/gizaZerozhang/kdl-agent-cli/actions/runs/34460103213) 全部通过；[npm Trusted Publishing](https://github.com/gizaZerozhang/kdl-agent-cli/actions/runs/34460767167) 已实际完成 OIDC/provenance 发布。固定 npm 包 SHA256 为 `149e3bf2bcc98a414582baf18b0494a2786f11ecd2f541ffb645f5b999420822`，registry 下载包与 Release 一致。`beta` 指向 beta.2，`latest` 仍为 beta.1；继续使用精确 beta 或 beta 标签。

以下为 beta.1 首发时的历史记录；后续 OIDC 验证已由上述 beta.2 发行完成。

2026-09-10 已公开 [v0.1.0-beta.1](https://github.com/gizaZerozhang/kdl-agent-cli/releases/tag/v0.1.0-beta.1) 与 [npm 0.1.0-beta.1](https://www.npmjs.com/package/@zerozhang-giza/kdl-agent/v/0.1.0-beta.1)，源码 commit 为 `a50bc08164a9ab11a8f9d8b5435eb3553fcdeed8`。发布包 SHA256 为 `eac0576e2ef9c1cdc2c76d95f48152a82e8a8b28aea2364b992509c9ddafc9f6`，registry 下载包与 Release 固定候选一致。公开 tag 和附件不可覆盖。

[发行 CI](https://github.com/gizaZerozhang/kdl-agent-cli/actions/runs/34433571096) 的候选、五平台安装和 Draft 共 7 项通过；21 项 npm 回归、Go test/vet、匿名 npx 精确版本与 beta 向导、Codex Skill 实装、同版本跳过、跨目录执行、卸载保留配置/Skill、禁用生命周期脚本后首次运行补装通过。最低系统、Windows ACL 和真实业务仍待专项验收。

首次发布由账号启用 2FA 后手工完成，不含 OIDC provenance；beta.2 已验证 Trusted Publishing，不重复发布现有版本。

首次指定 `--tag beta` 后，registry 同时添加了 `latest`；完成认证后的官方 `npm dist-tag rm` 返回 HTTP 400，回读确认未删除。npm CLI [同类报告 #8490](https://github.com/npm/cli/issues/8490)记录了相同行为。当时文档只提供精确 beta 或 `@beta` 入口，latest 不作为稳定就绪证据；待稳定版本验收后再移动该标签，不虚构版本或撤销现有发布。

## 维护者检查

```bash
npm ci --ignore-scripts
npm test
go test -race ./...
go vet ./...
```

公开构建只在本独立仓库创建 tag，不向内部 Gateway 仓库推送版本。package.json、tag、CLI、Skill 与文档版本必须一致；beta 使用 beta 标签，稳定版使用 latest。

## 固定候选

发行要求干净源码。使用 GoReleaser 生成原生包、补齐配套资料后，再创建小型 npm 安装包；校验清单嵌入 npm 包，不能在 npm 发布后重新构建替换原生包。

```bash
python3 scripts/release-assets.py preflight
goreleaser release --clean --skip=publish
python3 scripts/release-assets.py collect dist dist/candidate
npm run release:prepare -- dist/candidate dist/npm
```

工具链固定 Go 1.23.6、GoReleaser 2.18.1、Node 22.14+；可信发布使用 npm 11.5.2。`v*` tag 触发 `release.yml`：先经 `github-release` 审批，测试、构建、嵌入 BUILD.json、固定 npm tgz、五平台运行验活，再审批公开固定 Release，自动派发同 tag 的 npm 工作流。beta 在 Linux 构建；稳定候选同样在 Linux 构建，不依赖 Apple 账号；后续版本业务、生产运行和入口验收缺项时停止；0.1.0 首发例外见上文。beta.3 的个人包已完成 OIDC 验证；公司绑定已在 0.1.0 完成实际发行与 provenance 验证。

审批前检查 npm 候选 pack-report.json 的允许文件范围、各平台运行结果。工作流自动运行 `verify-release.cjs`，重试时核验已有 Release 附件，不覆盖候选；npm 发布失败时重试 `publish-npm.yml` 并指定同一 tag。

npm Trusted Publisher 的公司绑定目标：GitHub owner `kuaidaili`、repository `kdl-agent-cli`、workflow `publish-npm.yml`、environment `npm-production`。首次建包后配置并回读确认；环境审批后通过 OIDC/provenance 发布固定候选并验证 registry integrity，同版本一致时跳过，不移动 dist-tag，冲突时停止。发布后仍需隔离目录安装验收和 provenance 验证。

日常操作：更新 package.json/锁文件与配套资料，测试通过后提交干净 commit，再按渠道创建并推送新的 `vX.Y.Z` 或 `vX.Y.Z-beta.N` tag。已发行版本不可重用。工作流完成后同步官网精确版本和文档，官网部署独立执行。

## 稳定版门

2026-09-14 发布决定：取消客户端人工平台/最低系统专项验收、Windows ACL 人工验收，以及 macOS Developer ID 签名、公证的发行前置要求。无需为本次发布开通 Apple 账号或协调测试机器；既有五平台构建、自动运行烟测、权限和安装器回归继续执行。

本次稳定版 macOS 程序未签名/公证，系统可能阻止运行；不宣称签名完成或最低系统兼容已实测。不改变 macOS 系统安全设置。npm 的 SHA256、HTTPS、固定来源与版本校验继续启用，`release.json` 如实记录 `macosSigned: false`。

签名验证工具保留供后续接入使用，当前工作流不注入 Apple Secrets、不调用签名服务。若候选声明已签名，仍必须校验其双架构签名记录、来源 commit 与归档哈希，禁止伪造签名状态。

### 同版本稳定验收记录

完成验收后提交 `release/stable-acceptance.json`，包含 `schema_version: 1`、实际 `version`、`reviewer`，以及 `checks` 数组。每项为 `id`、`status: passed`、可访问的 HTTPS `evidence` 索引；不放凭证、业务响应和内部部署参数。必须逐项覆盖：

- `business-e2e`、`production-operations`、`public-entry`：同版本业务/授权回归、运行与回滚、正式安装入口及 Skill。

未完成时不创建虚假的 passed 文件；检查器只校验记录完整性，环境审批人必须核对证据与当前 tag，不能把手工状态当作实测。后续 `public-entry` 检查使用已上线的 www 入口，更新资料后再核对线上正文与目标版本。验收记录随稳定 Release 附件及校验清单交付。

稳定版本为 `X.Y.Z`，发布 `latest` 并取消 GitHub prerelease；预发行 `X.Y.Z-beta.N` 发布 `beta`。版本不匹配、稳定门缺项、签名状态不实或重复版本内容冲突时拒绝；同版本一致时跳过且不移动标签。发行门实现不能替代每次发行的实际结果与 provenance 验证。

保护 `v*` tag 禁止更新和删除；配置 `github-release`、`npm-production` 环境审批及最小权限。流水线不会覆盖已存在 Release，失败时下载既有候选核对来源，不自动重建替换公开附件。GitHub 已公开但 npm 失败时，只补发原 tgz；npm 同版本已存在时先核对 registry 的 integrity，不重复发布。回退 npm dist-tag，提示问题版本弃用，不能把弃用等同于禁止精确安装。
