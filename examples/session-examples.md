# 示例会话 —— Agent 如何使用本技能

> 演示三种典型场景的正确用法（含汇报格式）。这是给其他 Agent 的"模仿样本"。

## 场景 1：常规巡检

```
User: 看看 LangFuse 最近有没有问题

Agent:
  (加载 skill → 环境检查 → 执行)
  $ langfuse-radar scan --from 24h --json /tmp/radar.json --no-html --no-open --no-terminal

  最近 24h 扫描结果（128 trace）：
  [error] 护栏拦截 23 次
    证据: 5 条 (obs:…, obs:…) · 深链: http://localhost:3000/trace/xxx
    建议: 触发集中在 "output_guard"，多为 PII 泄漏模式，建议加固输出护栏规则
  [warning] 延迟突刺: llm_generate p95 4.2s vs 基线 1.1s
    证据: 12 条 · 深链: …
    建议: 慢调用集中在模型 deepseek-v4-flash，评估降级或加缓存
  需要我生成 HTML 报告吗？
```

## 场景 2：Prompt 调优（样本不足的正确姿势）

```
User: 新 prompt 版本比旧版好吗？

Agent:
  $ langfuse-radar scan --from 7d --json /tmp/radar.json ...

  chat.system 两个版本对比（7 天）：
    v3 (production): 412 trace · p95 1.2s · 失败率 1.2% · 成本 $3.1
    v4 (staging)   : 3 trace  · p95 0.9s · 失败率 0%   · 成本 $0.02
  ⚠️ v4 样本不足（3 < 5），不下优劣结论。
  建议: 继续用 staging label 跑几天，凑够样本再对比；想快速验证可在
        LangFuse UI 用 Experiments 对该数据集跑两版。
```

## 场景 3：事故定位（事实与推测分离）

```
User: 用户说下午回复很慢，查一下

Agent:
  $ langfuse-radar scan --from 6h --json /tmp/radar.json ...

  [warning] 延迟突刺: llm_generate p95 8.1s（14:30-15:00 集中）
    证据: 9 条 · 深链: …
  关联分析:
    - 事实: 慢调用全部命中模型 X，且 14:30 前正常
    - 事实: 14:30 有一次 prompt 版本更新（v2→v3）
    - 推测: 可能与 v3 输入膨胀有关（avg_input_tokens 从 2.1k→4.8k），
      建议核对 v3 是否加了长上下文指令；可先在 UI 把 label 指回 v2 验证
```

## 反例（不要这样做）

```
✗ 不先跑命令就下结论："LangFuse 应该没问题"
✗ 报结论不带证据："有个延迟问题"（缺深链/证据数）
✗ 把推断当事实："是 prompt v3 导致的"（无对照验证）
✗ 样本不足下结论："v4 明显更好"（只有 3 条）
✗ 把整份报告贴进公开渠道（trace 含 prompt/用户数据）
```
