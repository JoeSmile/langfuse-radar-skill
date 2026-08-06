---
name: langfuse-radar
description: 分析 LangFuse 实例的 trace 异常（错误 / 延迟突刺 / 成本突刺 / 空响应与截断 / 护栏触发 / 数据健康）与 prompt 版本优劣，输出带证据与建议的报告。当用户要求「检查 LangFuse / 排查 LLM 异常 / 成本为什么涨 / 延迟变慢 / 哪个 prompt 版本更好 / 发布前检查 / 定位线上事故」时使用。
---

# langfuse-radar — LangFuse 异常分析技能

用规则引擎扫描任意 LangFuse 实例，找出"有问题"的 trace，给出建议与
可点击的深链。工具本体是独立 CLI（langfuse-radar 仓库），本技能提供
Agent 端的完整分析工作流：怎么跑、怎么解读、怎么汇报。

## 何时使用（触发条件）

- 用户要求检查 LangFuse 里的异常 / 故障 / 问题 trace
- 成本突增、延迟变慢、空响应、护栏拦截的排查
- prompt 版本对比（哪个版本更好 / 该不该切 production）
- 发布 / 变更前的健康检查，或事故后的复盘

## 环境准备（第一步必做）

1. 确认工具存在，否则安装：

```bash
pip install langfuse-radar      # 或 uv tool install langfuse-radar
langfuse-radar --help           # 验证可用
```

2. 确认 LangFuse 实例连接（env 三件套）：

```bash
export LANGFUSE_PUBLIC_KEY=pk-lf-...
export LANGFUSE_SECRET_KEY=sk-lf-...
export LANGFUSE_HOST=http://localhost:3000   # 官方 docker 默认 3000；Cloud 用 https://cloud.langfuse.com
```

3. 无法确定实例 → 问用户：本地自托管还是 Cloud？端口多少？（常见坑：
   自托管 compose 常映射 3001/3000 之外的端口）

## 核心命令

```bash
langfuse-radar scan --from 24h                                # 巡检
langfuse-radar scan --from 7d --json /tmp/radar.json --no-html --no-open --no-terminal   # 结构化解读（Agent 首选）
langfuse-radar scan --from 24h --html report.html              # 给人看的报告
```

- `--from`：`24h` / `7d` / ISO8601；`--limit` 默认 1000（`0`=不限）
- `--fail-on error|warning|never`：退出码控制（error→1 / warning→2 / never→0）
- `--no-html` / `--no-open`：CI 或 Agent 模式关闭报告副作用
- `--rules path`：覆盖默认阈值

## 分析框架（拿到 Findings 之后怎么想）

### 严重度分诊

| 严重度 | 含义 | Agent 动作 |
|--------|------|-----------|
| `error` | 系统性问题（错误 / 护栏拦截） | 逐条核实 → 优先汇报 → 给建议 |
| `warning` | 质量 / 性能退化（延迟、成本、空响应） | 按类汇总 → 说明影响面 |
| `info` | 观察项 | 一句话带过 |

### 六类异常解读（含默认建议）

1. **错误** `error` — level=ERROR / error_code / finish_reason=error
   → 按错误码聚合：401→key 失效；429→限流；超时→模型或超时配置
2. **延迟突刺** `warning` — 同 name p95 超基线×2 或 >10s
   → 定位慢节点；建议缓存 / 降级 / 模型路由
3. **成本突刺** `warning` — 日成本超前 7 天日均×2；单 trace 超 $1
   → 短路径复用、缓存策略、模型降级
4. **质量** `warning` — 空响应 / 截断(finish_reason=length) / fallback 命中；
   **输入漂移默认关**（易误报，v0.2 LLM-judge 再开）
   → 空响应查模型/温度；截断查 max_tokens；fallback 查上游
5. **护栏触发** `error` — type=guardrail 或 name 匹配 guard* 或 markers 命中
   （OR 条件，不假设 type 存在）→ 汇总触发模式，建议规则加固
6. **数据健康** `warning` — 空窗 / trace 数骤降<50% / 采样标记突变
   → 查部署 / 采样配置 / 告警链路

### 关联分析（比单条发现更值钱）

- **错误 × 时间桶**：错误是否集中在某时段 → 部署窗口？
- **错误 × prompt 版本**：换版后错误率是否上升 → 建议回滚 label
- **延迟 × 模型**：是否某模型整体变慢 → 换模型 / 降级
- **成本 × 流量**：成本涨是流量涨还是单价涨 → 前者正常，后者查路由

## 汇报规范（给用户看的输出格式）

按严重度排序，error 逐条、warning 按类汇总：

```
[error] 护栏拦截 23 次 (最近 24h)
  证据: 5 条 trace (obs:xxx 等) · 深链: {host}/trace/xxx
  建议: 汇总触发模式，加固输入/输出护栏规则

[warning] 延迟突刺: llm_generate p95 4.2s vs 基线 1.1s
  证据: 12 条 · 深链: ...
  建议: 定位慢节点，评估缓存/降级/模型路由
```

- 每条发现必须带：证据数 / 深链 / 建议
- 结论要区分「事实」与「推测」；样本不足（prompt 对比 <5 条）明确说
  「样本不足，不下结论」，只列数字
- 给开发者：证据 + 深链 + 修复方向；给管理者：影响面 + 成本 + 一句话结论

## 典型工作流

### A. 常规巡检
用户："看看 LangFuse 有没有问题"
Agent：scan --from 24h --json → 按严重度分诊 → 汇报 top 问题 → 问是否要 HTML 报告

### B. 成本排查
用户："最近成本为什么涨"
Agent：scan --from 7d → 聚焦 cost_spike + 按模型/时间聚合 → 区分流量 vs 单价
→ 建议（短路径复用 / 缓存 / 模型降级）

### C. Prompt 调优
用户："哪个 prompt 版本更好"
Agent：scan --from 7d → 读 prompt 对比表 → 按 trace 数/延迟/token/失败率列事实
→ 样本不足则明示 → 建议：把赢家 label 指向 production（LangFuse UI 操作）

### D. 发布前检查（CI 门禁）
Agent：scan --from 24h --fail-on error → 退出码 0 才放行；非 0 则把
error 级 Finding 贴进 PR 评论

### E. 事故定位
用户："用户报错说回复很慢"
Agent：scan --from 6h → 延迟/错误 Finding → 深链核对 → 关联时间桶与
prompt/模型变更 → 给结论或缩小范围

## 安全与数据（红线）

- 本工具只读，不修改 LangFuse 数据（不做删改操作）
- trace 含真实 prompt / 用户输入：HTML 报告可能含敏感内容，
  **不要把报告全文贴进公开渠道**；汇报时只引证据 ID 与摘要
- 拿到的 keys 只用于连接，不回显、不写入任何文件/仓库

## Pitfalls

- 端口连错（默认 3000，自托管常映射别的）→ 报 project not found 或空数据
- scores v0.1 不拉：别期待评分数据，别在报告里声称有评分
- 输入漂移默认关：别拿它当结论，误报率高
- 样本不足（<5 条）不下 prompt 优劣结论
- 大时间窗不调 --limit 会被 1000 截断 → 报告注明截断
- 非 TTY 不自动开浏览器：CI 里加 --no-open

## 验证（每次用前确认工具健康）

```bash
langfuse-radar --help && langfuse-radar scan --from 1h --no-html --no-open
# 期望：正常输出（空数据也 OK），不报连接错误
```

## 维护

- 规则集与工具本体：`langfuse-radar` 仓库（Apache-2.0）
- 本技能版本号跟随工具；工具行为变更时更新本文件的命令与解读表
