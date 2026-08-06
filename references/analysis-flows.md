# 分析工作流详解（Agent 决策树）

> 配合 SKILL.md 使用。每个流程给：入口 → 命令 → 分支判断 → 输出。

## A. 常规巡检（最常用）

```
入口: "看看 LangFuse 有没有问题" / "检查下最近有没有异常"

命令: langfuse-radar scan --from 24h --json /tmp/radar.json --no-html --no-open --no-terminal

分诊:
  ├─ 有 error 级 → 逐条展开:证据数 + 深链 + 建议;按错误码聚合汇报
  ├─ 只有 warning → 按类汇总:延迟/成本/质量各一句,说明影响面
  └─ 干净 (退出码 0 且无 Finding) → 一句话"24h 内无异常",附 trace 总数
之后: 问用户要不要 HTML 报告 (默认 --no-open 已避免弹浏览器)
```

## B. 成本排查

```
入口: "成本为什么涨" / "这个月花费不对"

命令: langfuse-radar scan --from 7d --json /tmp/radar.json --no-html --no-open --no-terminal

分支:
  ├─ cost_spike 命中 → 看 totals 里成本分模型/分天
  │    ├─ 流量涨 (trace 数同步涨) → 正常增长,报趋势
  │    └─ 单价涨 (trace 数不变) → 查模型路由 / 长输入 / 无缓存
  ├─ 无 cost_spike → 用 JSON totals 按模型对比成本占比,找最大项
  └─ 提示: 短路径 (skill 直执行) 是否被绕过 → 查 cache/short-path 相关
输出: 影响面 (金额/占比) + 定位 + 建议 (缓存/降级/路由)
```

## C. Prompt 调优

```
入口: "哪个 prompt 版本好" / "production 该切哪个版本"

命令: langfuse-radar scan --from 7d --json ...（对比表在 JSON 的 prompts 段）

读表: 每 name×version → trace 数 / p50·p95 / token / 成本 / 失败率
判断:
  ├─ 任一侧样本 < min_sample(5) → 「样本不足,不下结论」只列数字
  ├─ 一侧失败率明显高 → 建议不切,给证据
  ├─ 一侧 token/成本显著低且质量没差 → 建议切换
  └─ 数据接近 → 「没有显著差异」,建议继续 A/B
执行建议: 切 label 是 LangFuse UI 操作 (production label 指向目标 version),
          工具只读不代劳;Agent 给出确切操作步骤即可
```

## D. 发布前检查（CI 门禁）

```
入口: 用户要求 gate,或 CI 里调用
命令: langfuse-radar scan --from 24h --fail-on error --no-html --no-open --no-terminal
退出码: 0=放行 / 1=有 error 级问题
输出: 非 0 时把 error Finding (rule_id+证据数+建议) 贴进 PR/报告;
      0 时一句话"健康检查通过"
注意: CI 里一定 --no-open;--no-terminal 可省但输出会被日志吃,建议保留 JSON
```

## E. 事故定位

```
入口: "用户报错/很慢/空回复"
命令: langfuse-radar scan --from 6h --json ...（时间窗按事故范围调）

定位链:
  1. 错误类 Finding → error_code 聚合 → 深链看具体 trace
  2. 延迟类 Finding → 慢节点 name → 关联模型/输入大小
  3. 关联: 错误 × 时间桶 (部署窗口?) / 错误 × prompt 版本 (最近换版?)
  4. 深链核对原始 input/output → 找共同特征 (特定输入? 特定模型?)
输出: 结论 (或缩小范围后的假设,标注「推测」) + 证据深链 + 下一步建议
```

## 通用原则

- **先 JSON 后 HTML**:Agent 分析用 `--json` 结构化;HTML 是给人看的产物
- **证据先行**:汇报任何结论前,先有深链/证据数;宁可缩小范围不说死
- **事实与推测分离**:数字是事实,归因是推测;推测必须标注
- **不做工具之外的修改**:切换 label、改配置等写操作留给用户
