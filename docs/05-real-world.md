---
name: real-world
description: 6 个生产环境实战案例 — 翻译 / review / 重构 / 调试 / 文档 / 测试
type: tutorial
---

# 05 - 实战案例

## 案例 1: 批量翻译文档

**场景**: 100 个中文 .md 翻译成英文, 保留代码块

```bash
for f in docs/zh/*.md; do
  name=$(basename "$f" .md)
  claude ask --file "$f" "翻译成英文, 保留代码块不变, 保持 Markdown 格式" > "docs/en/${name}.md"
done
```

**耗时**: 100 文件 ≈ 30 min (deepseek-v4-flash)

## 案例 2: 代码 review

**场景**: PR 改动了 500 行, 想找问题

```bash
# 1. 生成 diff
git diff main..feature > pr.diff

# 2. 让 AI review
claude ask --file pr.diff "按以下维度 review:
1. 逻辑错误
2. 性能问题
3. 安全漏洞
4. 代码风格 (PEP8 / ESLint)
5. 测试覆盖
输出: 严重程度 + 行号 + 修复建议" > review.md
```

**实战输出** (节选):
```markdown
## 严重
- main.py:142 SQL 注入风险 → 用 parameterized query
- api.py:78 同步阻塞调用 → 改 async

## 中等
- utils.py:33 重复代码 → 抽公共函数

## 建议
- 添加 docstring
```

## 案例 3: 重构老代码

**场景**: 一个 2000 行的 legacy.py 想拆成模块

```bash
claude ask --file legacy.py "分析这个文件的职责, 建议如何拆分成多个模块, 给出拆分方案" > split_plan.md
# 看 split_plan.md, 确认后:
claude ask --file legacy.py "按 split_plan.md 的方案, 重构整个文件" > refactored.py
# 跑测试
pytest tests/
```

## 案例 4: Debug 错误

**场景**: 生产环境报错, 看不懂堆栈

```bash
# 把堆栈贴给 AI
claude ask "我的 Flask 报这个错:
\`\`\`
Traceback (most recent call last):
  File '/app/api.py', line 78, in handle_request
    result = db.execute(query)
  File '/usr/lib/python3.12/site-packages/sqlalchemy/engine/base.py', line 1380, in execute
    ...
sqlalchemy.exc.OperationalError: (pymysql.err.OperationalError) (2003, \"Can't connect to MySQL server on 'db'\")
\`\`\`
环境: Docker Compose, 3 个服务 web/worker/db
帮我定位" --provider skillai
```

**AI 输出**:
```
最可能: db 服务没起来 或 端口没暴露
1. docker compose ps 看 db 状态
2. docker compose logs db
3. 检查 web 容器能不能解析 'db' hostname
```

## 案例 5: 自动文档

**场景**: 200 个函数, 0 个 docstring

```bash
# 用 shared/api-prompts skill
claude skill install api-prompts

for f in src/*.py; do
  claude ask --file "$f" "为每个函数加 Google 风格 docstring, 不要改其他代码" > "${f}.tmp"
  mv "${f}.tmp" "$f"
done
```

## 案例 6: 单元测试

**场景**: 业务代码 0 测试覆盖, 想加 pytest

```bash
# 1. 列文件, 让 AI 生成测试
for f in src/*.py; do
  test_name="test_$(basename "$f" .py).py"
  claude ask --file "$f" "为这个文件生成完整 pytest 测试, 覆盖:
  - 正常路径
  - 边界条件
  - 异常处理
  - Mock 外部依赖" > "tests/${test_name}"
done

# 2. 跑
pytest tests/ -v
```

**覆盖率**:
```bash
pip install coverage
pytest --cov=src tests/
```

## 实战经验

| 经验 | 说明 |
|------|------|
| **小步快跑** | 一次改 50 行, 别一次让 AI 改 500 行 |
| **先 review 再合并** | AI 写的不一定对, 必看 |
| **保存好 prompt** | 好的 prompt 模板存 snippets |
| **配 hook** | 关键项目用 pre-commit hook 跑 AI review |
| **成本控制** | 日常用 deepseek-v4-flash (¥0.5/M), 关键用 claude-3-5-sonnet |

## 下一步

完结! 回到 [README](../README.md) 看其他章节。
