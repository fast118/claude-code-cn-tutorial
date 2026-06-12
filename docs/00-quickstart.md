---
name: quickstart
description: 5 分钟装好 Claude Code + 跑通第一个 AI 命令
type: tutorial
---

# 00 - 快速开始

## 前置

- Python 3.10+
- 一个 API key (Anthropic / OpenAI / 国内中转)

## 安装

```bash
pip install claude-code
# 或用国内镜像
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple claude-code
```

## 配 key

```bash
export ANTHROPIC_API_KEY=sk-ant-你的key
# Windows: $env:ANTHROPIC_API_KEY="sk-ant-你的key"
```

或写到 `~/.claude/config.json`:

```json
{
  "providers": {"anthropic": {"api_key": "sk-ant-你的key"}},
  "default_provider": "anthropic"
}
```

## 第一个命令

```bash
claude "用 Python 写个 hello world"
```

## FAQ

**Q: 报 anthropic.APIConnectionError**
A: 配代理或用国内中转(见第 04 章):
```bash
export HTTP_PROXY=http://127.0.0.1:7890
export HTTPS_PROXY=http://127.0.0.1:7890
```

**Q: 报 Invalid API key**
A: `echo $ANTHROPIC_API_KEY` 看是否完整

**Q: Windows 找不到 claude 命令**
A: 加 Scripts 到 PATH (见 codex-pp README 同样处理)

## 下一步

- [01 - 基础命令](01-basic-commands.md)
- [04 - 国内中转](04-cn-relay.md)
