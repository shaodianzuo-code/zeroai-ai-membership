---
title: "Claude Pro 用量用完了怎么办？5 小时限额和每周上限说明"
description: "说明 Claude 付费档的 5 小时会话限额和每周限额如何计时、在设置的用量页哪里查看，以及额度用完后可以怎么处理。长度限制和用量限制不是一回事。没有固定消息条数。"
---

# Claude Pro 用量用完了怎么办？5 小时限额和每周上限说明

Claude 付费档提示用量到顶时，先分清是用量限制，还是单次对话的长度限制。用量限制管一段时间内总共能用多少；长度限制管一条对话能有多长。下面按 [Claude 帮助中心](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) 和 [定价页](https://claude.com/pricing) 目前可以核对的说法说明。限额和价格可能调整，以这两页当时显示为准。要不要开通 Pro，可以先看 [Claude Pro 人民币订阅](claude-pro-guide.md)。

## 5 小时限额从第一条消息起算

付费档有一道 5 小时会话限额。这段时间从你发出第一条消息开始，满 5 小时后限额完全重置。若在窗口结束前就用到上限，要等到这次重置之后才能继续。这次会话用了多少、还剩多久，写在 **设置 → 用量**（Settings > Usage）的当前会话里。

已通过验证的 Ultra 账号没有这道 5 小时限额。

## 每周限额按账号固定时间重置

每周限额覆盖各模型，每周重置一次。重置落在分配给这个账号的固定日期和时间，不随你哪天开始用、也不随订阅从哪天开始而改变。每个周期拿到的是完整的当周额度。下次重置时间同样在 **设置 → 用量** 查看。部分计划还会对 Fable 另设每周限额。

claude.ai、Claude Code 和 Claude Desktop 计入同一用量池。定价页也写明，网页、桌面、手机和 Claude Code 从同一份额度里扣。对话长短和复杂度、所用功能、所选模型，以及 effort 级别，都会改变消耗，所以没有固定的消息条数。帮助中心还写明，为了容量和公平访问，限额可能再调整，服务也不保证不中断。

## 长度限制不是额度用完

长度限制对应单次对话的上下文窗口，也就是这条对话一次能装下多少内容。窗口大小因模型而异，付费档较新的模型可以更大；回复也会占去其中一部分，所以一条对话写不到整个窗口的尽头。按模型的当前上限，以帮助中心的说明为准。

开启代码执行时，对话接近窗口上限，Claude 可能先整理较早的内容再继续。触发这种整理的长对话会多消耗用量。这时新开一条对话，比在原对话里继续更合适。也可以把长资料放进项目，只让当前问题用到相关部分。长度到了，不等于这 5 小时的用量也没了。

## 额度用完后可以怎么做

- 等到重置再用。5 小时限额在窗口结束时完全恢复；每周限额在账号自己的重置时间恢复满额。
- 事情没做完就新开对话，不要在已经很长的对话里一直追问。
- 按任务选模型和 effort。整理、改短句不必一直用最高模型和更高的 effort，更高的 effort 用得更多。
- 大文件和长资料先留和当前问题有关的部分，再贴进对话。
- Claude Code 和网页、桌面共用额度。写代码和聊天要一起算，避免两边同时把同一份额度用满。
- 若 5 小时或每周额度经常在工作做完前用尽，再比较 Max 和 Ultra。定价页写明：Max 在每 5 小时和每周都是 Pro 的 5 倍用量；Ultra 的每周用量是 Pro 的 10 倍，已验证账号没有 5 小时限额。升级后新档限额会马上生效。两档怎么取舍，见 [Claude Pro 和 Claude Max 怎么选](claude-pro-vs-max.md)。付费档也可以按帮助中心的说明打开用量积分，包含额度用完后继续使用，而不是直接停住。

能在 Anthropic 网站或应用商店用自己的支付方式开通时，直接走那里通常更省事。

## 常见问题

**5 小时是从开通当天开始算吗？**  
不是。从你发出第一条消息开始，5 小时后这次会话限额完全重置。

**每周重置时间会跟着我的使用习惯变吗？**  
不会。重置日和时间按账号固定，和开始使用的时间、订阅起始日无关。

**Claude Code 有单独额度吗？**  
没有。它和 claude.ai、Claude Desktop 共用同一用量池。

**提示这条对话太长，是不是会员额度没了？**  
不一定。那是单条对话的长度限制。用量看设置里的用量页。

**经常用完，除了等待还有办法吗？**  
可以等到重置，可以按帮助中心打开用量积分，也可以在 Pro 经常不够时再看 Max 或 Ultra。

需要用人民币开通可以看 ZeroAi：[zeroai.si](https://zeroai.si/?utm_source=github_docs) （质保订阅，售后有人管）

## 相关文章

- [Claude Pro 和 Claude Max 怎么选？](claude-pro-vs-max.md)
- [Claude Pro 人民币订阅值得开吗？](claude-pro-guide.md)
- [Claude Code 要什么订阅？Pro、Max 能不能用，额度怎么算](claude-code-pro-max-subscription.md)
- [ChatGPT、Claude、Grok 会员怎么取消自动续费？](cancel-ai-subscription-auto-renew.md)
- [Claude Code 本地开发、稳定网络和手机远程审批](reclaude-claude-code-guide.md)
- [用 Cursor、Claude Code 写网站为什么总像默认模板？](vibui-ai-website-prompts.md)

重度使用 Claude Code 时，可以考虑具备独立 IPv4 的云桌面，或远程海外住宅网络上的真实 Mac 环境（源码留在本地），见 [reclaude.si](https://reclaude.si/?utm_source=github_docs)，站内说明见 [ReClaude 使用指南](reclaude-claude-code-guide.md)。用结构化提示词做落地页、动效和 AI 视频，见 [VibUI 提示词说明](vibui-ai-website-prompts.md) 和 [vibui.dev](https://vibui.dev/?utm_source=github_docs)。
