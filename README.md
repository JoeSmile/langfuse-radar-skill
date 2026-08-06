# langfuse-radar-skill 🛰️

**给 AI Agent 的 LangFuse 异常分析技能** —— 让任何 Agent（Claude Code / Cursor /
Codex / Hermes / 自研）都能替你巡检 LangFuse：找出异常 trace、定位成本与延迟
突刺、对比 prompt 版本优劣，并给出带证据深链的结论。

> 工具本体：独立的 [langfuse-radar](https://github.com/) CLI（Apache-2.0）。
> 本仓库是它的 **Agent 使用层**：触发条件、命令、解读决策树、汇报规范、坑。

## 它能做什么

- 六类异常雷达：错误 / 延迟突刺 / 成本突刺 / 空响应·截断·fallback / 护栏触发 / 数据健康
- Prompt 版本优劣对比（样本不足时不下结论，只列事实）
- 每条发现带：证据 + LangFuse UI 深链 + 可执行建议
- 五个开箱工作流：常规巡检 / 成本排查 / Prompt 调优 / 发布前门禁 / 事故定位

## 安装（按你的 Agent 选一种）

**Hermes**
```bash
# 复制到技能目录
cp -r SKILL.md references /path/to/skills/langfuse-radar/
```

**Claude Code / Codex（MCP/技能目录）**
```bash
# 把 SKILL.md 放入技能目录;或让 Agent 读取本仓库后按 SKILL.md 执行
```

**Cursor（项目规则）**
```bash
# 将 SKILL.md 内容导入 .cursor/rules/langfuse-radar.mdc
```

**任何 Agent**：直接把 `SKILL.md` 作为上下文喂给它，即可按手册执行。

## 前置依赖

```bash
pip install langfuse-radar     # 工具 CLI
export LANGFUSE_PUBLIC_KEY=pk-lf-...
export LANGFUSE_SECRET_KEY=sk-lf-...
export LANGFUSE_HOST=http://localhost:3000   # 官方默认 3000
```

## 文档结构

```
SKILL.md                      # 主技能：触发条件/命令/解读/汇报规范/坑（Agent 先读这个）
references/analysis-flows.md  # 五个工作流的决策树详解
references/rules-reference.md # 六类规则 ↔ YAML 键 ↔ Finding JSON 结构
```

## 设计原则

- **Agent 优先**：SKILL.md 是执行手册不是 README——精确到命令、分支、输出格式
- **只读红线**：分析工具不修改 LangFuse 数据；切换 label 等写操作留给用户
- **证据先行**：任何结论带深链；事实与推测分离；样本不足不下结论
- **实例无关**：不写死任何部署路径，全靠环境变量连接

## License

Apache-2.0
