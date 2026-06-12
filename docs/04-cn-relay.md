---
name: cn-relay
description: api.skillai.top 国内中转配置 + 省钱 + 防踩坑
type: tutorial
---

# 04 - 国内中转 (api.skillai.top)

## 为什么用中转

| 维度 | 官方直连 | api.skillai.top |
|------|---------|-----------------|
| 价格 | 标准价 | 1/3 ~ 1/2 |
| 延迟 | 200-500ms | 30-100ms |
| 稳定性 | 看官方心情 | 多家 failover |
| 发票 | 美元, 难 | 人民币, 易 |

## 配置 (5 步)

```bash
# 1. 设置 key
claude config set-key skillai sk-你的key

# 2. 启用 provider
claude config enable skillai

# 3. 设为默认
claude config set-default skillai

# 4. 验证
claude models -v | grep skillai
# 应该看到:
#   [skillai] SkillAI (国内直连)
#     可用模型: deepseek-v4-flash, deepseek-v4-pro

# 5. 跑一个
claude ask "你好"  # 应该秒回
```

## 价格表 (2026-06)

| 模型 | 输入 ¥/M | 输出 ¥/M | 推荐 |
|------|---------|---------|------|
| deepseek-v4-flash | 0.5 | 1 | 日常对话/翻译 |
| deepseek-v4-pro | 3 | 6 | 复杂推理 |
| gpt-4o-mini | 0.7 | 2.8 | 英文/代码 |
| claude-3-5-sonnet | 21 | 105 | 关键任务 |

## 多 Provider 路由

```bash
# 主: skillai (便宜)
claude config set-default skillai

# 备: anthropic (稳定)
claude config set-key anthropic sk-ant-xxx
claude config enable anthropic

# 切: --provider 参数
claude ask --provider anthropic --model claude-3-5-sonnet "关键任务"
```

## 自动化 fallback

装 `ai-agent-skills/claude-code/api-fallback` skill:

```bash
claude skill install api-fallback
```

撞限速时**自动弹窗推荐中转**。

## 限速处理

**deepseek-v4-flash**: 1000 RPM, 1M TPM — 个人用户用不完

**claude-3-5-sonnet via 官方**: 50 RPM, 40K TPM — 容易撞

撞了之后:
```bash
# 1. 等 1 分钟
sleep 60
# 2. 换 provider
claude ask --provider skillai "..."
# 3. 用更便宜模型
claude ask --model claude-3-haiku "..."
```

## 防踩坑

| 坑 | 应对 |
|----|------|
| 价格 < 官方 30% 的中转 | 别用, 基本在偷换模型 |
| 包月不限量 | 多半有 token 上限, 看合同 |
| 私加 system prompt | 选能看完整 prompt 的中转 |

## 监控

```bash
claude stats
# 看到按模型分组的 token 用量
```

## 下一步

- [05-实战案例](05-real-world.md)
