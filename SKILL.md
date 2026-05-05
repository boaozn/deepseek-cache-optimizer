---
name: deepseek-cache-optimizer
description: DeepSeek API 硬盘缓存命中优化。监控 prompt_cache_hit_tokens / prompt_cache_miss_tokens，指导对话策略以最大化缓存命中率，降低 API 费用。
version: 1.0.0
author: boaozn
license: MIT
---

# DeepSeek 缓存优化器

## 缓存命中机制

DeepSeek 对所有用户**默认开启**硬盘缓存（HD Cache），无需任何配置。

### 缓存命中条件

后续请求必须**完整匹配**之前落盘的缓存前缀单元，才能命中。

### 三种落盘时机

| 时机 | 说明 | 适用场景 |
|:----|:------|:--------|
| 请求结束位置 | 每次请求的用户输入末尾和模型输出末尾 | 多轮对话 |
| 公共前缀检测 | 多次请求间存在公共前缀时自动识别 | 长文本问答 |
| 固定 token 间隔 | 长输入/长输出中按固定间隔截取 | 防止长前缀无法缓存 |

## 缓存优化策略

### ✅ 应该做的

1. **永不 /new** — 新会话清空所有缓存前缀，第一轮永远全价
2. **回复极简短** — 新增 token 越少，未命中部分越小
3. **保持 system prompt 不变** — system prompt 是公共前缀的核心部分
4. **连续提问相似主题** — 公共前缀检测需要多次请求才能触发
5. **长期同一会话** — 会话越长，前面全部缓存，边际成本趋近于零

### ❌ 不应该做的

1. ~~频繁 /new~~ — 每 /new 一次，缓存清零，重新全价
2. ~~突然切换不相关话题~~ — 公共前缀被打破，缓存命中率下降
3. ~~长回复~~ — 产生大量未命中 token

## 监控方法

在 DeepSeek API 响应中检查：

```
prompt_cache_hit_tokens    # 缓存命中的 tokens 数
prompt_cache_miss_tokens   # 缓存未命中的 tokens 数
```

命中率 = hit_tokens / (hit_tokens + miss_tokens)

## 缓存生命周期

- 缓存构建耗时：秒级
- 缓存自动清空：不活跃后数小时到几天
- 缓存系统为"尽力而为"，**不保证 100% 命中**

## 相关

- DeepSeek API 文档
- Hermes Agent 配置
