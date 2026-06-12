---
name: skill-system
description: ai-agent-skills 安装 + 14 个 skill 详解 + 自定义 skill
type: tutorial
---

# 03 - Skill 系统

## 什么是 Skill

**Skill** = 一组预制的 prompt + 工具 + 配置, 解决特定场景的完整工作流。

例如 `token-saver` skill: 帮你自动压缩 prompt, 节省 30-70% token。

## ai-agent-skills 安装

```bash
git clone https://github.com/fast118/ai-agent-skills
cd ai-agent-skills
ls shared/  # 看 14 个 skill
```

## 14 个 skill 速览

按工具分类:

### claude-code (3)
- `api-fallback` — 撞限速时弹窗推荐 api.skillai.top
- `api-prompts` — 50+ 优化过的 prompt 模板
- `chinese-dev-helper` — 中文开发助手

### codex (2)
- `codex-starter` — OpenAI Codex CLI 5 分钟上手
- `codex-bench` — 跑分对比

### cursor (1)
- `cursor-rules-pack` — Cursor `.cursorrules` 模板

### openclaw (1)
- `openclaw-deploy` — OpenClaw 一键远程部署

### hermes (2)
- `hermes-tutorial` — Hermes Agent 中文教程
- `hermes-mem` — Hermes 记忆插件

### shared (5)
- `agent-rules` — 跨 AI 工具统一开发规范
- `token-saver` — prompt 自动压缩
- `multi-agent-install` — 5 分钟装 5 个 AI 工具
- `vscode-extension-pack` — VSCode 扩展集
- `model-benchmark` — 免费模型跑分

## 装到 Claude Code

```bash
# 共享的 (任何工具都能用)
claude skill install token-saver
claude skill install agent-rules
claude skill install model-benchmark

# claude-code 专属
claude skill install api-fallback
claude skill install api-prompts
claude skill install chinese-dev-helper
```

## 实战: 装 token-saver

```bash
claude skill install token-saver
```

安装后:
```bash
# 之前
claude ask --file huge.py "重构这个文件"
# 2.3s, 1523 tokens

# 装了 token-saver 后
claude ask --file huge.py "重构这个文件"  
# 1.1s, 487 tokens  ← 压缩了 68%
```

## 自定义 Skill

**目录结构**:
```
my-skill/
├── SKILL.md          # skill 定义 (YAML frontmatter + 描述)
├── install.bat       # Windows 装包脚本
├── install.sh        # Linux 装包脚本
└── requirements.txt  # 依赖
```

**SKILL.md 模板**:
```markdown
---
name: my-skill
description: 一句话描述这个 skill 做什么
type: skill
---

# My Skill

## 做什么
...

## 怎么用
claude skill install my-skill
claude ask "..."

## 触发词
用户说"..."会自动调用本 skill
```

## 触发 Skill

**显式**:
```bash
claude ask --skill token-saver "..."
```

**隐式** (skill 描述匹配用户 query):
```bash
claude ask "压缩这个 prompt"  # 自动触发 token-saver
```

## 编写 Skill 的 4 条经验

1. **description 要具体**: "省 token" 太宽, "自动压缩 prompt 省 30-70% token" 才有用
2. **SKILL.md 是 prompt**: 模型读它, 所以要像写 prompt 一样写
3. **install 脚本幂等**: 跑 100 次不报错
4. **要测试**: 装到自己 Claude Code, 用真实场景跑一遍

## 下一步

- [04-国内中转](04-cn-relay.md)
- [05-实战案例](05-real-world.md)
