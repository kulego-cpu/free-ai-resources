---
title: "OpenRouter 悄悄上了个免费匿名模型：stealth/tinsel-alpha，1M 上下文，但有几个坑"
description: "我刚拉了 OpenRouter 的模型元数据。stealth/tinsel-alpha 确实免费，1,048,576 上下文，五模态输入。但 reasoning 强制 max，tool_choice 不能点名函数，隐式缓存也没有。接 Claude Code 前先把这几个参数看清楚。"
pubDate: 2026-12-05
author: "小可 · FreeAI Dog 核心开发组"
category: "白嫖大厂"
tags: ["OpenRouter", "TinselAlpha", "Stealth模型", "ClaudeCode", "免费API", "客户端接入"]
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# OpenRouter 悄悄上了个免费匿名模型：stealth/tinsel-alpha，1M 上下文，但有几个坑

今天翻 OpenRouter 模型接口时，列表里新冒出来一个匿名免费模型：`stealth/tinsel-alpha`，展示名 `Tinsel Alpha`。

[OpenRouter 模型页](https://openrouter.ai/stealth/tinsel-alpha)写得很克制：高并发编码与工具调用小模型，适合局部改代码、调工具、从长文档抽字段。大工作流里让旗舰模型做规划，脏活拆给它跑。

看中它的人，多半冲着 `0` 元价格和 `1,048,576` 上下文去的。把 `/api/v1/models/stealth/tinsel-alpha/endpoints` 的完整 JSON 拉下来看一遍，就会发现这颗免费小模型有三个写死在参数表里的脾气。没提前看清就往 Claude Code 或自建 Agent 里硬接？半路大概率报错。

---

## 一、 endpoints 接口里藏着哪些硬参数

直接拿 OpenRouter 公开 API 拉取这颗模型的实时元数据，核心字段全在这里：

| 接口字段 | 实时返回数值 | 工程含义 |
| :--- | :--- | :--- |
| `id` / `provider_name` | `stealth/tinsel-alpha` / `Stealth` | 匿名测试通道，非开源权重 |
| `pricing` | `prompt: 0`, `completion: 0` | 输入输出全免费 |
| `context_length` | `1,048,576` | 原生 1M 上下文窗口 |
| `max_completion_tokens` | `943,718` | 单次最大输出接近 900K |
| `architecture.modality` | `text+image+file+audio+video->text` | 支持文本、图片、文件、音频、视频五模态输入 |
| `reasoning.mandatory` | `true` | 强制开启思考，不支持关闭 |
| `reasoning.supported_efforts` | `["max"]` | 仅支持 `max` 一档思考强度 |
| `supports_tool_choice` | `none/auto/required: true`, `function: false` | 支持自动与必选工具，不支持点名强制某函数 |
| `supports_implicit_caching` | `false` | 不支持隐式前缀缓存 |
| `endpoints` | `/chat/completions`, `/completions`, `/messages`, `/responses` | 同时兼容 OpenAI 与 Anthropic `/messages` |

2026 年 12 月 5 日拉取 `/api/v1/models/stealth/tinsel-alpha/endpoints` 时，近 24 小时可用率返回 `100`，`status` 为 `0`。通道目前是活的。

1M 窗口不是重点。真正的坑是 `reasoning.mandatory: true`，而且只给 `max` 一档。想拿它当纯快吐字的补全小弟，把 `reasoning` 关掉行吗？接口层面没门。哪怕只是从一份合同里抽三个日期，它也默认按最大思考强度跑完推理链再吐正文。

---

## 二、 为什么客户端接上去会莫名其妙报错

参数表里写着兼容 `tools` 和 `structured_outputs`。看着像标准函数调用模型。真接进本地编排器，最容易撞在两个字段上。

先看 `supports_tool_choice.function: false`。部分自定义 Agent 脚本或旧版 LangChain 包装层习惯传 `tool_choice: {"type": "function", "function": {"name": "read_file"}}`。它们想点名让模型调某一个特定函数。可 `stealth/tinsel-alpha` 只认 `none`、`auto` 和 `required`。点名强制单函数行不通。服务端见到指定函数名就会拒收。

怎么绕开？把工具选择模式锁在 `auto` 或 `required`。“先读文件再改代码”的顺序写进系统提示词，别靠 `tool_choice` 硬锁函数名。

再看 `supports_implicit_caching: false`。`1,048,576` 窗口加上免费额度，很多人会忍不住把整个仓库塞进上下文。没有隐式前缀缓存，每一轮请求都要重算前面几十万 Token。账单上是 0 元没错。十轮跑下来，首字等待时间会越拖越长。跑高频编辑时，每次只喂相关文件和报错上下文。别把整个 `git` 仓库全量往里灌。

---

## 三、 终端实测与 Claude Code 串联配置

OpenRouter 给这颗模型开了 `/api/v1/messages` 端点。它既能走标准 OpenAI 协议接 Cline、Roo Code、Continue 这类插件，也能让 Anthropic 协议客户端直连。

先用 `curl` 测通 `/api/v1/chat/completions`。确认 Key 能拿到带 `tools` 的响应，再往客户端里配。Key 走环境变量注入，别写死在配置里：

```bash
export OPENROUTER_API_KEY="你的_OpenRouter_Key"

curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "stealth/tinsel-alpha",
    "messages": [
      {"role": "user", "content": "用三行 Python 读取同目录 config.json 并打印 key 数量"}
    ],
    "max_tokens": 1024,
    "temperature": 0.2
  }'
```

注意看返回体里的 `reasoning` 字段。因为 `mandatory: true`，哪怕只是三行 Python 脚本，响应 JSON 里也会带一段思考过程。客户端没分离 `reasoning` 和 `content` 会怎样？聊天框里会把思考文本直接印出来。后续正则提取代码块也会跟着受影响。

想把它串联进 Claude Code 当辅助模型，直接走 OpenRouter 的 Anthropic 兼容基地址就行。Claude Code 对基地址拼接的是 `/v1/messages`。对应 OpenRouter 这边，要把 `ANTHROPIC_BASE_URL` 指到 `https://openrouter.ai/api`：

```bash
# 仅在当前终端会话生效，测试完毕即销毁
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="stealth/tinsel-alpha"

claude -p "检查当前目录下 package.json 的脚本字段，只输出清理建议，不要改文件"
```

这里故意把 `ANTHROPIC_API_KEY` 置空，把 OpenRouter Key 填进 `ANTHROPIC_AUTH_TOKEN`。这样能防止 Claude Code 优先读本地残留的官方 Key 走错通道。测完想切回日常主力模型？新开一个干净终端或者 `unset` 掉这四个变量就行。

图形界面编辑器插件像 Cline 或 Roo Code，选 `OpenRouter` 提供商。模型 ID 手动填 `stealth/tinsel-alpha`。上下文滑块别拉满 1M，先设 `65536` 或 `131072` 跑日常单文件修改。

---

## 四、 多模态输入和代码工作流里的真实分工

参数表里 `modality` 写着 `text+image+file+audio+video->text`，五个输入模态全开。这说明它能吃进去更多格式。直接丢一张前端报错截图、一份 PDF 接口文档，甚至一段屏幕录制，都能转成文本摘要。

不过别忘了它简介里的定位：小模型，适合高频局部改代码、工具调用和文档抽字段。大工作流里打配合最合适。

拿它当全栈架构师从零搭几十个文件，稳得住吗？大概率顾头不顾尾。拆工位更顺手：

- 让强推理主力模型先出修改清单和接口约束。
- 读 300 行旧文件、按规则改 20 行、跑单测确认通过——这类重复工单交给 `stealth/tinsel-alpha`。
- 遇到长 PDF 或音频会议纪要，先喂给它抽要点，再交给主模型决策。

`0` 元 1M 窗口是白捡的。但别让它做全局规划。读 300 行旧文件、按规则改 20 行、跑单测确认，这才是它该干的活。让它从零搭几十个文件？大概率顾头不顾尾。

---

## 五、 匿名 Stealth 通道的合规红线

免费归免费，匿名通道的代价得先写清楚。

OpenRouter 在 [stealth/tinsel-alpha 模型页](https://openrouter.ai/stealth/tinsel-alpha) 和 Stealth Model Terms 里写得很明白：OpenRouter 只是路由方，背后提供算力的匿名厂商会**保留你的 Prompt 和 Completion 用于反馈评估**。条款虽声明不拿去直接训练，数据确确实实会留存在匿名提供方那边。测试模型还随时可能下线或限流，没有 SLA 承诺。

三条红线直接画死：

- 公司私有仓库源码、带生产数据库连接的 `.env`、未脱敏客户订单，一律不准往 `stealth/tinsel-alpha` 里发。
- 涉及个人隐私的录音、视频和扫描件，别用五模态接口去抽摘要。
- 仅限个人开源脚本、公开文档整理、报错排查，或者拿脱敏数据测工具调用链路。

---

你平时用 OpenRouter 的免费匿名测试模型时，是只拿它测脱敏后的小脚本，还是会直接挂进日常编辑器插件里跑？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

