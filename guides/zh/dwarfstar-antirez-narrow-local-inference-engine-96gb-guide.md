---
title: "antirez 的 DwarfStar 不是给廉价机的：它 96GB 起、只吃自家那份 GGUF，还得你认它是个 beta"
description: "Redis 作者 Salvatore Sanfilippo 把 ds4、对外叫 DwarfStar 的本地推理引擎挂上了 GitHub 趋势榜，口号是消费级硬件跑 DeepSeek V4 Flash、GLM 5.3、Qwen。我没实跑，但把 README 整篇、那张三机测速表、下载脚本和它的自我定位逐行抠了一遍，账很清楚：它刻意做窄，不接社区 GGUF，Metal 起步 64GB 跑小档、96GB 起才常驻大模型，作者自陈 beta、代码大量靠 AI 助手写成。它快是因为只伺候几个模型；它脆，也因为同一件事。"
author: "FreeAI Hub 站长"
pubDate: 2026-12-20
category: 架构剖析
tags: ["dwarfstar", "antirez", "ds4", "local-llm", "inference-engine"]
lang: zh
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/dwarfstar-antirez-narrow-local-inference-engine-96gb-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


## 我以为是又一个通用跑器，点开第一行就撞墙了

GitHub 趋势日榜刷到 `antirez/ds4`，我第一反应很俗：Redis 那位老哥又来造轮子了。antirez 是 Salvatore Sanfilippo 的网名。一个写内存数据库写了几十年的人下场做本地推理引擎，我默认它是 llama.cpp 那种什么权重都能塞的通用 runner。冲着平民硬件四个字点进去。

然后被 README 第一段的尾巴摁住了。原话是：代码自成一体、刻意做窄，不是通用 GGUF runner，你得用这个项目自己产出的 GGUF，那是项目的一部分。

我停下来重读了两遍。跟预设反着来。别人卷兼容性，谁吃的格式多谁赢。ds4，对外叫 DwarfStar，压根不打算吃百家饭。可它凭什么叫消费级？它只优化自己挑中的那几个。DeepSeek V4 Flash，含实验性视觉。V4.1 Flash 走 Metal，文本再上 CUDA。Mistral 5 Nano 和 Flash。GLM 5.2、5.3 和 5.3 Flash。V4 PRO。Qwen3.8 Flash Next。外加一个图快的 Qwen4-35B-A3B。作者说得很直白，模型支持是刻意机会主义的，追当前最好的开放权重，卡在你真买得起的尺寸上。新模型来了，旧的可能会被摘掉。

第一条判断先落这儿：这压根不是给手头 8GB 旧卡的玩家准备的。我那个廉价机救星的联想，错了。

<img src="https://img.freeaidog.com/images/blog/dwarfstar-antirez-narrow-local-inference-engine-96gb-guide.webp" alt="窄口径引擎账本与三机基线" />

## 消费级这三个字，它算的账是 96GB 起

我把硬件那一节单独抄下来算。DwarfStar 拿 Metal 当首要目标。跑 Qwen Flash Next 要 64GB 统一内存。跑 DeepSeek 和 GLM 得 96GB 甚至更多。内存不够才退一步上 SSD 流式。NVIDIA 这边主目标是 DGX Spark。但它顺手干了件别的后端不干的事：DeepSeek V4 Flash 能在 Ada Lovelace 这类卡上跑。README 给了笔账。八张 L40S 的 Flash 配置，十六个会话，合计生成大概 126 token 每秒。AMD 走 ROCm，对着 Strix Halo、Framework Desktop 这类机器。

这台"个人能拥有的机器"，说人话是什么？高配 MacBook。Mac Studio。DGX Spark。再不然，一抽屉 L40S。不是我桌上那张 4060。作者管这叫 hardware that people can actually own——能拥有，但不一定便宜。这层祛魅得说死。不然按平民硬件去读它，第一天就被 81 GiB 的下载和 96GB 的门槛劝退，还以为是自己机子的问题。

它的巧劲在内存换磁盘那层。看 Qwen4-35B-A3B 的 Q4 档。README 写整个 GGUF 62 GiB，其中 38 GiB 是 n-gram 表。这张表默认留在固态硬盘上，运行时按行现读。进内存的权重只有 22 到 23 GiB。三台开发机就是这么跑起来的。你想贪快加 `--ngrams-in-ram`？那它就在启动时再吞掉那 38 GiB，把整表读进主机内存。磁盘模式和内存模式在抽测位置上 logits 一致。这是它文档给的验证口径——换读法没改输出，只换了快慢。这笔拿固态硬盘换内存的账，在你机器上划得来吗？

那 DeepSeek V4 Flash 的 Q2 呢，约 81 GiB，断了重跑 `./download_model.sh ds4f-q2` 会续传。81 GiB 走普通宽带得跑一阵。磁盘加构建产物加 KV 缓存，我在心里给它留了一百多 GiB 空位才敢动手。这盘我还没真装上，只是照它的目录结构算了笔账。光看这个数字，谁还敢说它是给普通玩家准备的？

## 那张三机测速表，我是这么读的

README 里唯一一张带完整口径的数字表，是 Qwen4-35B-A3B 的 Q4。测试条件作者交代得很细，我原样搬过来。喂 8192 token 的意大利语小说《I promessi sposi》开头当前缀。贪心解码续写 96 个 token。磁盘缓存预热，加载时间不计。单位全是 token 每秒。

| 机器 | 读前缀 | 生成 | 生成开 `--mtp` |
| --- | ---: | ---: | ---: |
| M5 Max，40 GPU 核，Metal | 1,832 | 69.2 | 79.3 |
| DGX Spark，CUDA | 2,300 | 35.7 | 40.5 |
| Gorgon Halo，Radeon 8065S，ROCm | 1,445 | 25.5 | 30.1 |

这张表我盯着看了很久。看点不在哪个数大。三行分别代表苹果、英伟达、AMD 三条后端。一个自称做窄的引擎，把三条平台线都维护到能出对照数字，这才是它真正的工程量——比 69.2 那个数本身，我更在意这份厚度。

`--mtp` 是投机解码。README 单独交代它吃文本的运气：换一段 Redis 源码里 1024 token 的 C 代码当提示，Mac 从 71 冲到 105，Spark 从 36 到 50，Gorgon 从 26 到 38。同一台机器，散文和 C 代码，加速幅度就不一样。作者没把它包装成稳定的翻倍按钮，反而说清楚它取决于文本。我觉得这句比表里任何数都实在。换了你，敢把波动能这么大的一件事写进首页吗？

## 做窄是它的速度来源，也是它的枷锁

把"不是通用 GGUF runner"当缺陷，是我第一眼的反应。想通是反过来的。它只伺候几个模型的几条固定路径。所以模型加载、prompt 渲染、工具调用、KV 状态、HTTP 服务、那个原生编码 agent，能当成一个整体一起建、一起测。专用换通用，一笔经典交换。llama.cpp 赢在宽度。DwarfStar 押的是少而精的极致压榨。可押窄，押输了怎么办？

可枷锁也是实的。别的来源的 GGUF，大概率张量布局、元数据字段或量化组合对不上，加载阶段直接报错。想绕只有一条路：回 `./download_model.sh` 下项目那份。它把权重托管在自己的 Hugging Face 仓库，等于把你能跑什么和我为你转了什么，锁死在一处。对一个只想 `./ds4 -p "用一段话解释 Redis streams"` 一把梭的人，这体验顺。对想丢自己攒的量化档进去试的人，这条路是封的。可这道锁，不正是它敢叫窄的代价吗？

它也没藏。Status 一节写着软件变化极快、按 beta 对待，每次发版跑一轮大 QA 但回归和抖动肯定还会有。这话你得信。挂生产之前，先接受你是在给一个还在高速改的引擎当测试员。这么个东西，你真敢直接端进自己的日常流里跑长任务？我反正会先观望两轮 release。

## AI 写的代码，它开门就自己招了

最想聊的是那段 AI full disclosure。作者原话拆开是这样。这软件在 AI 编程助手的强力协助下开发。人负责想法、测试和调试。他把话摆明面上，因为这确实塑造了项目怎么被建起来。最后还顶一句：你不接受 AI 写的代码，这软件不是给你的。

这句"不是给你的"，比任何免责声明都硬。人格分裂还在致谢里。它一边大量借 AI 写，一边给 Georgi Gerganov 的 llama.cpp 和 GGML 深深鞠一躬。`ds4.c` 根本没链 GGML。但作者明说，没有 llama.cpp 趟出来的那条路、那套 kernel 和 GGUF 生态，这项目不存在。它甚至按 MIT 保留了一部分量化布局和 CPU 点积逻辑，copyright 留在 LICENSE 里。

还有一层我读了半天才品出来。Salvatore 在 How to use 那节直接讲，既然有 AI 编程助手，你就该拿它当接口去探、去改这个项目。比如让它针对你这块硬件把速度调到最高，同时跑一遍完整 QA。这种"我把半成品递给你，你自己拿 agent 补完"的姿态，是真诚还是懒？我倾向于前者。项目刻意只做几种主流场景的参考实现，不追求覆盖所有配置。翻译过来：我给你的是一份能跑的模板，不是终点产品。剩下的你自己拿 agent 去接。这套软件即半成品脚手架的分发观，比引擎本身更能说明这人怎么看 AI 时代怎么发东西。

至于我——我拿它当素材读，不拿它当结论抄。它自陈 beta、自陈 AI 辅助、自陈做窄，这三句诚实话，反倒让它比一堆把话说得又满又顺的项目可信得多。

## 那它适合谁，谁现在别碰

把边界划死。

适合谁？手里有 96GB 或 128GB 统一内存 Mac、想把代码和长文本全留本机不出门的人。有 DGX Spark，或者八张 L40S 能拼的人。还有真想看一份只服务少数模型的专用推理实现长什么样的引擎开发者。这份代码的取舍密度，比它跑多快更值得读。

别碰谁？指望 8 到 16GB 消费级显卡跑大模型的，它压根不是为你优化，Metal 起步就卡 64GB。想随便丢个社区量化 GGUF 进去试的，加载阶段就拦你。受不了跑一半作者改了接口的，beta 写得明明白白。

最后一条最容易踩。它量化很凶。DeepSeek V4 Flash 和 GLM 5.2 是扛得住激进的 routed-expert 量化才被选进来的。Q2 那档压的主要是路由专家，门控和上投影走 IQ2_XXS，下投影 Q2_K，其余留高精度。它自带的 `ds4-eval` 只是内部集成回归，官方原话这不是榜单成绩。你那份任务掉多少质量，只有拿自己的活跑一遍 `./ds4 -m ... --perplexity-file 你的文件 -n 1000` 才知道。这个困惑度工具读你代码前 32 个 token 当上下文，给后面每个真实 token 打分。`ppl` 越低，说明模型越觉得你代码好预测。我还没在这台机器上量过这个数，但它是留给你的、唯一不掺水的质量自查口子。

想快，它给你几条真命令。想稳，它先让你认一句：这是个还在长、只认自家 GGUF、且明说了用 AI 写出来的东西。这三句你能点头，才轮到 clone。可你手边的盘、你那台内存刚够的机器，真的接得住这份"半成品"吗？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/dwarfstar-antirez-narrow-local-inference-engine-96gb-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

