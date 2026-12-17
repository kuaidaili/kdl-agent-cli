# 更新记录

## 0.1.1 - 2026-12-17

- Gateway HTTP 客户端默认携带 `User-Agent: kdl-agent/<version> (<os>/<arch>[; host=<agent>])`（支持可选 `KDL_AGENT_HOST`），配合 Agent Gateway `v0.1.31+` 准确标记官方 CLI 调用渠道。
- 配套 Skill 新增数据面接入代码编写前读取官网单文件全量接入规范 `https://www.kuaidaili.com/llms-full.txt` 的指引。
- 补齐 npm 包元数据（`homepage`、`bugs`、`keywords`）与 README 6 类代理产品说明、机器可读入口链接，并统一 Node.js 推荐版本说明。
- 稳定版 macOS 产物仍未签名/公证；保留五平台自动构建烟测、HTTPS/SHA256 校验与公司 npm Trusted Publishing（OIDC/provenance）校验。

## 文档维护 · 2026-09-16

- [docs] 同步正式环境已发布与公司 CLI 0.1.0 发行事实，修正安装准备状态和 Node.js/Skill 环境要求；历史 tag、附件与同版本验收记录不变。 (By: 张阔)

## 0.1.0 - 2026-09-16

- 公司 GitHub/npm 正式发行，latest 指向 0.1.0；五平台、实际 OIDC/provenance 与固定包一致性验证通过。
- 官网/会员中心与当前指南统一 www，安装固定 0.1.0；保留 beta 历史和已有迁移路径。
- 稳定版 macOS 暂未签名/公证；保留自动平台烟测、Windows 权限回归及 HTTPS/SHA256/来源校验，不宣称最低系统实测完成。
- 软件首发三项服务检查按已确认安排延期；正式服务随后已发布，业务与运行验收按实际记录跟进。

## 0.1.0-beta.5 - 2026-09-14

- GitHub 迁移至 `kuaidaili/kdl-agent-cli`，npm 使用公司用户账号的 `@kuaidaili/kdl-agent`，本轮不创建 npm Organization。
- 更新安装来源、Go module、更新检查与同版本 Skill；旧个人包仍需显式迁移，历史版本和附件保留。
- 安装向导发现旧 scope 全局包时停止，提示卸载旧包、重试公司向导及精确版本恢复命令；配置与 Skill 保留。

## 0.1.0-beta.4 - 2026-09-11

- auth status 展示三项敏感授权；旧 Gateway 未返回的授权显示未知，不推断为关闭。
- 并发首次安装等待安装锁并复用已安装程序；超时不删除其他进程的锁。
- 产品目录及订单中文名称依赖配套 Gateway/webhp；本版本不修改价格或自动付款。

## 0.1.0-beta.3 - 2026-09-10

- GitHub/npm 已公开，五平台与 Release→npm 自动串联通过；隔离环境验证 beta.2→beta.3 CLI/Skill 同步升级与匿名版本检查。

- 增加匿名新版检查、确认后同步升级 CLI/Skill 的 npm update 入口，保留登录配置和失败恢复。
- tag 流程经五平台验活和环境审批后自动公开 Release 并派发 npm；重复发布校验固定候选，冲突停止。

## 0.1.0-beta.2 - 2026-09-10

- GitHub Release 与 npm 已公开，五平台安装验证通过；首次实际 Trusted Publishing/OIDC 发行成功，registry 包与固定候选一致并提供 provenance。
- 新增代理 Basic 鉴权与白名单只读命令，明确订单 API 密钥和代理连接凭据的区别。
- 统一 Gateway 错误信封、字段级校验和 Retry-After 提示，补齐 HTTPS 连接指南与配套 Skill。
- 安装下载增加有限重试与半包清理，支持 KDL_AGENT_DOWNLOAD_TIMEOUT_MS；永久错误不重试，失败提供网络排查入口。
- 更新已公开的 beta 安装入口、发行证据、Trusted Publisher 配置与 latest 标签限制说明。

## 0.1.0-beta.1 - 2026-09-10

- GitHub Release 与 npm 已公开；五平台安装烟测、匿名 npm 精确版本/beta 向导与 Codex Skill 实装通过。
- npm 按平台下载安装器、SHA256 与版本校验、同版本 Skill 安装向导。
- 个人 npm 包 `@zerozhang-giza/kdl-agent`，终端命令保持 `kdl-agent`；升级、回退及卸载保留 `.kdl`。
- GoReleaser 候选、来源绑定检查、公开安装/API/Skill 文档与安装器回归。
- npm 打包允许清单同时验证文件缺失和意外夹带，包含同版本更新记录。
- 向导回归覆盖下载预检、固定版本、Skill 部分失败、升级失败恢复和登录/查询输出隔离。
- 查询与授权命令、家目录凭证、隐藏输入验证登录、网关隔离、状态检查和退出。
- 独立源码构建、五平台候选归档及 Go 测试。

公开源码与候选构建不代表正式业务上线或目标平台最低版本已验收。
