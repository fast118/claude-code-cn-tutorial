---
name: advanced-usage
description: context 压缩 / 流式 / 多模态 / shell 集成 / Pipeline
type: tutorial
---

# 02 - 高级用法

## Context 压缩

长 session 历史 token 会爆。**压缩 prompt** 是核心技能:

```bash
# 用 shared/token-saver skill 自动压缩
claude skill install token-saver
claude ask --file huge.log "找出 500 错误"  # 自动压缩
```

**手动压缩**:
- 删历史里无关的 message
- 用 system prompt 替代重复指令
- 用 tool_calls 结果只取关键字段

## 流式输出

```python
import openai
client = openai.OpenAI()
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "写个快排"}],
    stream=True,
)
for chunk in response:
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

## 多模态 (vision)

```python
import base64
from pathlib import Path

img_b64 = base64.b64encode(Path("screenshot.png").read_bytes()).decode()

response = client.chat.completions.create(
    model="gpt-4o",  # 或 claude-3-5-sonnet (支持 vision)
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "图里有什么 bug?"},
            {"type": "image_url", "image_url": {
                "url": f"data:image/png;base64,{img_b64}"
            }},
        ],
    }],
)
```

**注意**: deepseek-v4-flash / 多数开源模型**不支持**多模态。

## Shell 集成

```bash
# 批量翻译
for f in docs/*.md; do
  claude ask "把 $f 翻译成英文,保留代码" > "en_${f}"
done

# Git commit message 自动生成
claude ask --file diff.txt "写个 commit message, 50 字以内"
```

## Pipeline 模式

**Step 1**: 写大纲
```bash
claude ask "给一份 Python 教程大纲" > outline.md
```

**Step 2**: 逐章扩写
```bash
for chapter in $(grep "^##" outline.md); do
  claude ask "展开 '$chapter', 500 字, 给代码示例" > "${chapter}.md"
done
```

**Step 3**: 拼装
```bash
cat outline.md */chapter*.md > final.md
```

## Tool calls (Function calling)

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "查某地天气",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string"}
            },
        },
    },
}]

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{"role": "user", "content": "北京天气"}],
    tools=tools,
)
# 模型返回 tool_calls, 你执行, 再回传 result
```

## 下一步

- [03-Skill 系统](03-skill-system.md)
- [05-实战案例](05-real-world.md)
