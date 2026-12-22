---
title: "用 Codex 写代码要开 ChatGPT Plus 还是 Pro？"
description: "写代码时 ChatGPT Plus 和 Pro 的差别在 Codex 额度、5 小时窗口和速度模式，不在谁保证代码正确。Pro 分 Pro 100、Pro 200、Pro 500。2026 年 12 月起对话与 Codex 可能共用额度。本页不标价。"
---

# 用 Codex 写代码要开 ChatGPT Plus 还是 Pro？

偶尔写脚本、每周几次比较集中的编码，先看 Plus。你经常在几小时内把 Codex 或对话额度用完，或需要更高档才提供的速度模式，再比较 Pro 的三档：Pro 100、Pro 200、Pro 500。免费档也有有限的 Codex，不一定先付费。具体模型名称变得很快，以 [ChatGPT 定价页](https://chatgpt.com/pricing/) 为准。本页不标价。各档在写作、图像上的差别见 [Go、Plus、Pro 怎么选](chatgpt-go-plus-pro-difference.md)。

## Plus 和 Pro 在编程上差在哪

Codex 是 ChatGPT 付费计划里的编程工具，可以在网页使用；官方说明里还有命令行、编辑器扩展和 iOS 等入口，以该页当时的列表为准。它和 ChatGPT Work 共用一份包含额度。用了多少，不按固定消息条数计算，而取决于模型、上下文、推理、工具和是否走云端任务。云端任务通常比本地消息更费额度。

按 OpenAI 帮助中心在 2026 年 12 月的说明：

- **Plus** 有一个 5 小时窗口，另外还可能有每周上限。两个都存在时，两边都还有剩余才能继续。窗口内能做多少，随模型和任务变化。帮助中心给出的条数范围只是估计，不能当成定额。
- **Pro 100、Pro 200、Pro 500** 目前在 Work 和 Codex 中没有 5 小时上限，但仍然有包含额度，用完要等恢复，或在账户允许时购买额度。Pro 200 的包含用量高于 Pro 100，Pro 500 是三档里最高的。帮助中心没有公布一个相对 Plus 的固定倍数，比较时以你账号里的用量页为准。
- **速度模式因档而异。** 帮助中心写明：Pro 100 不包含 Ultrafast；Pro 200 的 Ultrafast 只用于 Codex 里的 GPT-6.2 Sol；Pro 500 包含 Ultrafast。购买额度不能给 Pro 100 加上 Ultrafast，也不能让 Pro 200 的 Ultrafast 用到更多模型。
- 更快的速度模式会更快消耗已包含额度，倍率随模型变化。帮助中心和 Codex 定价页都写明：GPT-6 Astra 与 GPT-6.1 Sol 的 Ultrafast，按 Standard 的 8 倍消耗包含额度。其他模型不要套这一个数字，以定价页的速度表为准。这是额度消耗，不是速度承诺。

API 密钥单独计费，不走上面这份包含额度。

## 2026 年 12 月起，对话和 Codex 可能共用额度

官方帮助写明：从 2026 年 12 月起，Plus、Pro 和 Business 的用量改为按 token 计算，并在 ChatGPT 与 Codex 之间共享，用来把 Work 的代理能力放进 ChatGPT。即时聊天不从这份额度里扣。更复杂的模型和更长的任务更费额度。

帮助中心同时说，这次调整正在铺开，一部分账号可能更早看到，多数人预计不会比现在更频繁地等待重置。你的账号是否已经切换，只看「设置 → 用量」里的剩余额度和恢复时间。不要用别人的截图判断自己还剩多少。

额度用完可以等待恢复、升级套餐，或为符合条件的功能购买额度。Codex、Work 以及官方列出的部分办公插件可以使用额度；不是每一个对话模型都能用购买的额度加量。支持人员不能把用完的额度清零。用量到顶也不等于订阅结束。

## 怎么决定升不升

1. 免费档的有限 Codex 够你看懂报错、改小段代码，就先别开通。
2. 每周几次、每次目标比较明确的编码，先用 Plus。官方对这一档编程用量的定位，就是支撑一周里若干次比较集中的会话。
3. Plus 的 5 小时窗口或每周上限经常在任务中途挡住你，再看 Pro。先比较 Pro 100 的额度够不够，不够再看 Pro 200、Pro 500。
4. 你需要 Ultrafast，按上面三档的差别选，不要默认每一档 Pro 都有。
5. 共享额度已经在你的账号上生效时，大量长对话会占用本来可以写代码的额度。把无关聊天留在即时模式，或另开短会话。

生成的代码要自己读、自己跑测试，尤其是权限、支付和数据迁移。不要把密钥贴进对话。会员不改变这一点。若你的仓库主要在 Claude Code 里改，档位按 Claude 的用量来选，见 [Claude Pro 和 Max 怎么选](claude-pro-vs-max.md)，以及 [程序员选 Claude 还是 ChatGPT](ai-for-programmers.md)。

能在官网用自己的支付方式开通，就在官网开通。只使用你自己的账号。本页不代表 OpenAI。

## 常见问题

**只会写脚本，要不要直接开 Pro？**  
不用。先看免费档和 Plus。Pro 是为了更高用量和部分速度模式，不是写代码的入门档。

**Plus 的 Codex 和 Pro 的 Codex 是两个软件吗？**  
不是。都是同一套 Codex，差别在额度、有没有 5 小时窗口，以及 Ultrafast 能用在哪些模型上。

**对话用多了，写代码会受影响吗？**  
在你的账号已经切换到 2026 年 12 月的共享额度之后，会。即时聊天不计。以「设置 → 用量」为准。

**Pro 100、Pro 200、Pro 500 怎么选？**  
三档都没有当前帮助中心所说的 5 小时上限，包含用量一档比一档高。只有需要 Ultrafast 的覆盖范围时，再按模型差别往上看。

**代码跑不通，换 Pro 就会好吗？**  
不会。换档增加的是额度和速度模式，不保证生成结果正确。

相关页面：[ChatGPT Plus 和 Pro 怎么选？2026 年额度和适用人群对比](chatgpt-plus-pro-quota-2026.md)，[Go、Plus、Pro 区别](chatgpt-go-plus-pro-difference.md)，[Claude Pro 和 Max](claude-pro-vs-max.md)。

需要用人民币开通可以看 ZeroAi：[zeroai.si](https://zeroai.si/?utm_source=github_docs) （质保订阅，售后有人管）

## 相关文章

- [ChatGPT Plus 和 Pro 怎么选？2026 年额度和适用人群对比](chatgpt-plus-pro-quota-2026.md)
- [程序员选 Claude 还是 ChatGPT？](ai-for-programmers.md)
- [ChatGPT Go、Plus、Pro 有什么区别？个人套餐怎么选](chatgpt-go-plus-pro-difference.md)
- [Claude Code 要什么订阅？Pro、Max 能不能用，额度怎么算](claude-code-pro-max-subscription.md)
- [用 Cursor、Claude Code 写网站为什么总像默认模板？](vibui-ai-website-prompts.md)
- [Claude Code 本地开发、稳定网络和手机远程审批](reclaude-claude-code-guide.md)

用 Codex 做网站页面时，结构化提示词见 [VibUI 提示词说明](vibui-ai-website-prompts.md) 和 [vibui.dev](https://vibui.dev/?utm_source=github_docs)。若你同时使用 Claude Code，本地接入和手机审批见 [ReClaude 使用指南](reclaude-claude-code-guide.md) 和 [reclaude.si](https://reclaude.si/?utm_source=github_docs)。
