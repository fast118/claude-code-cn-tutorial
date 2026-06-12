---
name: basic-commands
description: 9 个命令覆盖 90% 编程场景 — ask / chat / models / config / stats / memory / skill
type: tutorial
---

# 01 - 基础命令

## 一图流

```
claude ask "问题"        # 单次提问
claude chat              # 多轮对话
claude models            # 列可用模型
claude config            # 配置管理
claude stats             # 用量统计
claude memory            # 持久化记忆
claude skill             # Skill 系统
claude version           # 版本
```

## ask — 单次提问

```bash
claude ask "用 Python 写个快速排序"
claude ask --file main.py "找出所有 bug"
claude ask --model claude-3-haiku "翻译 Hello 到 5 种语言"  # 便宜快速
```

## chat — 多轮对话

```bash
claude chat
```

支持命令: `quit` / `clear` / `switch` / `history`

## models — 看可用模型

```bash
claude models         # 当前 provider
claude models -v      # 全部 provider
```

## config — 配置管理

```bash
claude config list
claude config set-key anthropic sk-ant-xxx
claude config set-default anthropic
claude config enable openai
claude config disable gemini
claude config export backup.json
claude config import backup.json
claude config path
```

## stats — 用量统计

```bash
claude stats
```

输出按模型分组, 适合算账 / 找最贵请求。

## memory — 持久化记忆

```bash
claude memory set project "fast118 AI 工具生态"
claude memory set stack "Python + FastAPI + SQLite"
claude memory list
claude memory get project
claude memory delete coding_style
```

跨 session 保留。

## skill — 装 ai-agent-skills

```bash
claude skill list
claude skill install token-saver
claude skill show token-saver
claude skill remove token-saver
```

详见 [03-skill-system](03-skill-system.md)

## 性能对比

| Provider | 模型 | 响应 | 成本 |
|----------|------|------|------|
| Anthropic | claude-3-5-sonnet | 1.8s | $$$ |
| Anthropic | claude-3-haiku | 0.6s | $ |
| OpenAI | gpt-4o-mini | 0.9s | $ |
| api.skillai.top | deepseek-v4-flash | 1.2s | $ |

## 下一步

- [02-高级用法](02-advanced-usage.md)
- [03-Skill 系统](03-skill-system.md)
- [04-国内中转](04-cn-relay.md)
