# BidProof Agent 协作说明

本仓库**不需要**长期并行维护多个独立 Cursor Agent。当前阶段用 **1 个 Cloud/Local Agent + 仓库内三角色工作流** 即可。

## 何时需要「多 Agent」

| 场景 | 建议 |
|------|------|
| 日常改代码、跑测试、推 GitHub | **1 个 Agent** 足够 |
| T-005 等业务验收（缺真实企业输入） | **人工输入** + 1 个 Agent 记台账 |
| 大规模并行（CI 修复 + 前端 + 文档同时推进） | **短期开 2–3 个子任务**，完成后合并，不常驻 |

仓库内已有 **Planner → Executor → Reviewer** 控制面（见 `workflow/`），这是逻辑上的「多角色」，不必再拆成多个常驻 Bot。

## 按任务读取

恢复进度或选择下一项工作时查 `workflow/project-state.json`。产品范围及验收查 `workflow/master-brief.md`。推进里程碑查 `workflow/agent-operating-instructions.md`。
变更工作流状态或验收里程碑时运行 `uv run python -m app.workflow check`。

[历史进度](workflow/status-2026-09-28.md)仅供追溯，当前状态以项目台账及验收报告为准。T-005 需要真实输入，OCR 门禁未通过时保持 NEEDS_REVIEW。

## 标准命令

```bash
pip install -r requirements.txt   # 或 uv sync
uv run python -m app.workflow check
uv run python -m app.workflow next-action
uv run --group dev pytest -q
npm ci --prefix frontend && npm run build --prefix frontend   # 产物写入 static/，勿手改
npm ci --prefix landing && npm run build --prefix landing     # 首页产物写入 static/marketing/，勿手改
.scriptsstart-smoke.ps1                                      # 本机回环 SMTP + 应用，验证验证码链路（状态写 %TEMP%）
uv run python -m work.pilot_readiness --json
uv run python -m work.pilot_ledger --render-review
uv run python -m work.icp_ledger --render-review
```

## 环境约定

- 测试：`BIDPROOF_ENV=test`，`BIDPROOF_ALLOW_TRUSTED_HEADERS=1`（见 `tests/conftest.py`）
- 真实 upload PDF 不在 Git 中；完整回归：`.\scripts\sync-real-upload-fixtures.ps1`
- 公网试点：Render 免费 Web Service（`render.yaml`）；本机备用 `.\scripts\start-pilot.ps1`（Tunnel HTTP/2）
- 生产环境**不使用共享试用码**：`BIDPROOF_ENV=production` 下即使 `BIDPROOF_TRIAL_JOIN_CODE` 有值，也会被置空并打印 WARNING（2026-09-24 起；此前是直接拒绝启动，导致 Render 连续部署失败并让服务离线）。原因是 Render 只应用蓝本的新增与更新，不会删除已存在的服务变量。试用入口改为个人注册（`BIDPROOF_PERSONAL_SIGNUP=1`，独立工作区）或管理员邀请；在面板删掉该变量可消除告警，行为不变。
- 新增 gitignore 门禁（2026-09-23）：`work/uploads/*`、`work/backups/`、`work/restore-drill-*/uploads/`、`third_party/`、训练语料二进制、zip/tgz、覆盖率与日志均不入库
- 本地隔离区：`_cleanup-archive-2026-09-23/`（2026-09-23 清扫移出的过期文件，已被忽略，确认后可整体删除）
- 统一认证开关（2026-09-24）：`BIDPROOF_OTP_SECRET` 少于 32 字符、或供应商参数不全时，对应渠道在 `/api/auth/status` 里就是不可用，前端不渲染入口。邮箱走 `BIDPROOF_EMAIL_PROVIDER=resend` 或 `=smtp`；短信另有 `BIDPROOF_SMS_ALLOWED_PREFIXES` 国家码白名单；OAuth 需要成对的 `BIDPROOF_GOOGLE_*` / `BIDPROOF_GITHUB_*`。`BIDPROOF_SMTP_SECURITY=plain` 只在非生产环境且指向回环地址时被接受。
- 物料包原件：`BidProof-0924-minimal-auth.zip` 与解包目录 `_incoming-0924/` 只作来源留档，已加入 `.gitignore`，不要提交。

## 子任务分工（临时并行时）

| 角色 | 职责 | 典型产出 |
|------|------|----------|
| **Planner** | 读 state，定本轮目标与验证方式 | 任务列表、不重复已 verified 项 |
| **Executor** | 改代码、跑测试、更新台账 | PR/commit、pytest 绿 |
| **Reviewer** | 挑战证据链、fail-closed、不冒充业务验收 | 验收说明、state 更新 |

## 禁止

- 把测试/demo 任务写入 `pilot-ledger.csv` 或 `icp-outreach.csv`
- 提交 `work/restore-drill-*/uploads/` 等真实客户材料副本（历史中已发生过一次，勿再发生）
- 提交第三方克隆（`third_party/`）、训练语料二进制、交付 zip/tgz、覆盖率与日志
- 无页码引用判定 PASS
- 提交 `.env`、tunnel token、upload 大文件
- 在没有真实供应商密钥时宣称「验证码/短信/OAuth 已上线」
- 未验证就宣称「生产就绪」或「企业已验收」

## 云端 / 平板 Cursor

克隆 `https://github.com/ouyangzhuowu-afk/BidProof`，开 **Cloud Agent**，首条消息示例：

```
读 AGENTS.md 和 workflow/project-state.json，执行 next_best_action 的 fallback（T-005 台账与工程优化），跑 pytest 后 push。
```
