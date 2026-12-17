# 0.1.1 发行范围与验收记录

2026-12-17，Web 技术负责人张阔完成 `0.1.1` 稳定版发行准备与配套生产服务（`kdl-agent-gateway` 与官网服务 `v0.1.31`）上线核验。

## 本版变更范围

1. **客户端 `User-Agent` 渠道标识**：Gateway HTTP 客户端默认发送 `User-Agent: kdl-agent/<version> (<os>/<arch>[; host=<agent>])`（支持可选 `KDL_AGENT_HOST` 环境变量），配合生产 Agent Gateway `v0.1.31+` 在审计记录中填充 `client_channel="cli"` 与 `attribution_source="client_declared"`，不改变任何鉴权或授权边界。
2. **配套 Skill 与公开资料升级**：`skills/kdl-agent/SKILL.md` 新增在编写代理连接与提取代码前读取官网单文件全量接入规范 `https://www.kuaidaili.com/llms-full.txt` 的指引；补齐 `package.json` 元数据（`homepage`、`bugs`、`keywords`）、README 6 类代理产品线说明与统一 Node.js 版本口径。

## 三项稳定发行验收记录（脱敏摘要）

| 检查项 | 状态 | 验收事实摘要 |
| --- | --- | --- |
| `business-e2e` | `passed` | 配套生产服务已持续承载 12 项 Capability 的线上调用与审计落库（覆盖 `AUTH_REQUIRED`、`FORBIDDEN` 三项敏感 grant 默认拦截、`RATE_LIMITED`、`VALIDATION_ERROR`、`NOT_FOUND` 及 `product.purchase.create` / `support.ticket.create` 幂等槽校验）；2026-12-17 线上实测 `kdl-agent/0.1.1` User-Agent 请求经 Gateway → 审计流 → 审计表完整落库 `client_channel=cli`、`attribution_source=client_declared`（追踪号 `req_9c6a929002014127b0cf16b3`）；服务端 164 项单测与 55 项契约向量、客户端 Go race/vet 与 npm 回归全通过。 |
| `production-operations` | `passed` | 2026-12-17 生产集群 API 与 audit consumer 成对运行 `v0.1.31`（回滚基线 `v0.1.30`），公网 `/healthz` 与 `/ready` 均返回 `200`；结构化单行 JSON 日志统一接入云日志服务与告警监控，审计队列具备原子容量保护、pending 恢复与 DLQ 隔离。 |
| `public-entry` | `passed` | 2026-12-17 对 `https://www.kuaidaili.com/extension?tab=cli`、`/kdl-agent/docs/install.md`、`/kdl-agent/docs/cli-guide.md`、`/kdl-agent/docs/api-guide.md`、`/.well-known/skills/kdl-agent/SKILL.md`、`/llms.txt`、`/llms-full.txt` 完成 6 类 UA 公网正文回读与校验，并纳入每日多 UA 自动巡检。 |

## 平台与签名说明

本版继续执行 GitHub Actions 五平台（macOS arm64/amd64、Linux arm64/amd64、Windows amd64）自动构建与运行烟测、HTTPS/SHA256 校验以及公司 npm Trusted Publishing（OIDC/provenance）发布。macOS 程序仍暂未做 Developer ID 签名及 Apple 公证，`release.json` 如实标记 `macosSigned: false`，不宣称未经实测的最低系统兼容范围。
