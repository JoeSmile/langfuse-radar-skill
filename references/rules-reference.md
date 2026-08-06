# 规则参考（rule_id ↔ 检测逻辑 ↔ YAML 键）

> 与 langfuse-radar 内置默认规则一致;`--rules path` 可覆盖。

## 六类规则速查

| rule_id | 类别 | severity 默认 | 关键 YAML 键 | 检测逻辑 |
|---------|------|--------------|--------------|----------|
| `error_any` | 错误 | error | — | observation level=ERROR / trace error_code 非空 / finish_reason=error |
| `latency_spike` | 延迟 | warning | `latency_factor`(2.0) `latency_ms`(10000) | 同 name p95 超基线中位数×factor 或超绝对阈值;基线缺失只用绝对阈值 |
| `cost_spike` | 成本 | warning | `cost_factor`(2.0) `trace_cost_max`(1.0) | 日成本超前 7 天日均×factor;单 trace 超 trace_cost_max |
| `empty_output` | 质量 | warning | — | generation output 为空 |
| `truncated_output` | 质量 | warning | — | finish_reason=length |
| `fallback_hit` | 质量 | warning | `fallback_markers` | output/metadata 命中 fallback 特征 |
| `drift` | 质量 | warning | `enabled: false` | 输入 hash 聚类 + 输出差异;默认关,易误报 |
| `guardrail_trigger` | 护栏 | error | `observation_types` `name_patterns` `markers` | OR 条件:type 命中 或 name 命中 或 markers 命中 |
| `data_health` | 健康 | warning | `volume_drop_ratio`(0.5) | 空窗 / trace 数骤降 / 采样标记突变 |

## 默认内置 YAML（rules.yaml 形状）

```yaml
baseline_days: 7
min_sample: 5          # prompt 对比「样本不足」阈值
rules:
  error_any:
    enabled: true
    severity: error
    suggestion: "按错误码聚合处理；401→key 失效，429→限流，超时→模型或超时配置"
  latency_spike:
    enabled: true
    severity: warning
    latency_factor: 2.0
    latency_ms: 10000
  cost_spike:
    enabled: true
    severity: warning
    cost_factor: 2.0
    trace_cost_max: 1.0
  empty_output:
    enabled: true
    severity: warning
  truncated_output:
    enabled: true
    severity: warning
  fallback_hit:
    enabled: true
    severity: warning
  drift:
    enabled: false      # 启发式易误报;v0.2 LLM-judge 再开
    severity: warning
  guardrail_trigger:
    enabled: true
    severity: error
    observation_types: ["guardrail"]
    name_patterns: ["guard", "input_guard", "output_guard"]   # 不假设 type 存在
    markers: ["blocked", "rejected"]
  data_health:
    enabled: true
    severity: warning
    volume_drop_ratio: 0.5
```

## Finding 结构（JSON 里长这样）

```json
{
  "rule_id": "latency_spike",
  "severity": "warning",
  "title": "延迟突刺: llm_generate",
  "evidence": ["trace:abc123", "obs:def456"],
  "suggestion": "定位慢节点;建议缓存/降级/模型路由",
  "trace_links": ["http://localhost:3000/trace/abc123"]
}
```

- evidence 带前缀 `trace:` / `obs:`;cap 20 条
- 聚合键 `(rule_id, signature)`:同 signature 合并,报告不爆炸
- 深链拼接规则:`{LANGFUSE_HOST}/trace/{traceId}`

## Prompt 对比（JSON `prompts` 段）

每 name×version 一行:`trace_count / p50 / p95 / avg_input_tokens /
avg_output_tokens / total_cost / failure_count`
样本 < `min_sample` 时 `insufficient_sample: true` —— 不下优劣结论。
