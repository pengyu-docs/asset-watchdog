# asset-watchdog · GHI-1 (pengyu-docs) · 24h 资产巡回探活 BOT（GitHub Actions 免费承载）

> 红线：本仓库只做**探活/报告**，不含任何 BOT 业务逻辑；不部署到自有服务器（X-06）。
> 无明文凭证：全部目标地址为非敏感探活端点；敏感项一律走 GitHub Secrets。

## 巡回目标

| # | 目标 | 地址 | 健康判据 |
|---|------|------|----------|
| 1 | TK 网关（主面板） | http://43.135.143.17:18480/api/healthz | HTTP 200 且 body 含 "ok" |
| 2 | Magpie 引擎面板 | http://43.135.143.17:18430/ | HTTP 401（鉴权保护正常响应=服务在役） |
| 3 | Agent2API 引擎面板 | http://43.135.143.17:18465/ | HTTP 30x/401（跳登录页=在役） |
| 4 | US 节点面板 | http://43.135.143.17:2087/ | HTTP < 500（404=3x-ui 在役） |
| 5 | HK 聚合节点面板 | https://100jd.okdbo.com/ | HTTP < 500 |
| 6 | CN 节点 Reality 端口 | 106.54.218.57:39001 | TCP 三次握手成功 |

## 触发

- `cron: 0 */6 * * *`（每 6 小时，UTC 0/6/12/18 点）+ `workflow_dispatch`（手动）
- 预计单次 1–2 分钟，每月 4 次/日 × 30 日 × ~2min ≈ **240 min/月**（Free 2000 min/月，占比 12%）

## 产出

- 每次 run 上传 artifact `watchdog-report`（保留 30 天），内含 `summary.json` + `summary.md`
- run 本身输出 JSON 摘要到 Actions log

## 维护

- repo: github.com/pengyu-docs/asset-watchdog（Public）
- 身份：GHI-1 pengyu-docs（PAT 无 scope 仅 public 读；写操作走 web 会话）
- 文档：D:/谷歌邮箱使用/账号资产/GitHub_算力资产_20261129.md（Actions BOT 段）
