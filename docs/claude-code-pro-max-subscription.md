---
title: "Claude Code 要什么订阅？Pro、Max 能不能用，额度怎么算"
description: "按 2026 年 12 月可核对的说明：Claude Code 是终端和受支持编辑器里的编程工具。免费档不含，Pro、Max、Ultra 含在订阅里，并和网页版共用额度。订阅登录和 API Key 按量计费分开算。本页不标价。"
---

# Claude Code 要什么订阅？Pro、Max 能不能用，额度怎么算

Claude Code 不用另买一份会员。按 [帮助中心](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)、[安装文档](https://code.claude.com/docs/en/setup) 和 [定价页](https://claude.com/pricing) 在 2026 年 12 月可以核对的说法：个人档里的 Pro、Max、Ultra 都包含它，和网页、桌面、手机上的 Claude 是同一份订阅。免费档不包含。金额以定价页当时显示为准，可能调整，本页不标价。

## Claude Code 是什么

它是编程工具，在终端或受支持的编辑器里调用 Claude 的模型，用来处理较复杂的改代码任务，同时保留你对过程的查看和控制。帮助中心写明，Pro、Max、Ultra 用一份订阅同时覆盖网页、桌面、手机上的 Claude，以及终端里的 Claude Code。定价页把 Claude Code 标在这三档为可用，免费档为不可用。

同一份订阅也覆盖 VS Code、Cursor 及其他 VS Code 分支，以及 IntelliJ、PyCharm 等 JetBrains。编辑器里的用量计入同一份额度。安装文档还写明，Team、Enterprise 或 Console 账号也可以使用。本文只讨论个人档。

## 哪些套餐能用

- **Free**：免费的 claude.ai 计划不包含 Claude Code。
- **Pro**：包含 Claude Code，面向日常工作。每个 5 小时窗口的用量至少是免费档的 5 倍，并另有每周限额。可按月或按年。
- **Max**：每 5 小时和每周都是 Pro 的 5 倍用量，按月。定价页还列有高峰时的优先访问。
- **Ultra**：每周用量是 Pro 的 10 倍；已通过验证的账号没有 5 小时限额。按月。

三档是同一套 Claude Code，差别在额度。倍数和适合谁，见 [Claude Pro 和 Claude Max 怎么选](claude-pro-vs-max.md)。

## 订阅登录和 API Key 是两套账单

用 Pro、Max 或 Ultra 登录，消耗的是订阅里已包含的额度。改用 API Key，则按量另计，不从这份额度里扣。

系统里如果设置了环境变量 `ANTHROPIC_API_KEY`，Claude Code 会用这把密钥，而不是订阅（Pro、Max、Ultra，以及 Team、Enterprise），从而产生 API 费用。安装文档写明：设置了该变量，并且你同意使用这把密钥时，会跳过订阅登录。

已经用 Claude Console 的按量账号登着时，运行 `/login` 可以改回订阅。若要停在订阅额度内：用尽时拒绝改用 API 额度，等到重置再继续，并用 `/status` 查看剩余。也可以先执行 `claude auth logout`，再执行 `claude auth login`，只登录订阅账号，不要加入 Console 凭据。

自动加购是 Console 账单里的设置。只有已经选择使用 API 额度时，余额不足才会自动加购。

Max 和 Ultra 在定价页上另附每月 API 额度，用来在 Claude Platform 上开发。帮助中心写明：这笔每月额度不能用在 Claude Code 或 Claude 应用里，也不能当作用量积分。用量积分是另一项：付费档触及限额后，可以打开它，按 API 费率继续使用。

## 额度和网页版怎么共享、怎么查看

网页、桌面、手机、Claude Code 和 Claude Duet 从同一份额度里扣。对话长短、复杂度、模型和功能不同，消耗就不同，没有固定的消息条数。还可能另设每周、每月或按模型、按功能的限制。

Pro 和 Max 有 5 小时会话限额和每周限额。Ultra 有每周限额；已验证的 Ultra 账号没有 5 小时限额。Max 和 Ultra 对 Fable 另有每周限额。接近限额时会看到提醒。网页或应用打开 **设置 → 用量**。在 Claude Code 里用 `/status`。重置时间见 [用量用完了怎么办](claude-usage-limit.md)。

5 小时限额若在回复写到一半时达到，Claude Code 可能短暂把当前这一步做完，界面显示 “Usage limit reached · wrapping up”。这段用量计入每周限额，额度很小，只覆盖已经开始的回复，不能用来再发一条新消息。Pro 每个每周周期最多一次；Max 每次碰到 5 小时限额时可以用，仍受每周限额约束。没有 5 小时限额的已验证 Ultra 不适用。这项正在逐步开放。

用尽之后可以等到重置、打开用量积分，或改用 Console 的 API 额度做短时间很重的编码。

## 怎么安装和登录

先有可用的 Pro、Max 或 Ultra，没有的到 claude.ai/upgrade 升级。再按安装文档执行对应命令。

macOS、Linux、WSL：

```
curl -fsSL https://claude.ai/install.sh | bash
```

Windows PowerShell：

```
irm https://claude.ai/install.ps1 | iex
```

装完后新开终端，在项目目录运行 `claude`，按浏览器提示用同一套 Claude 账号登录。文档要求有网络，并位于其列出的支持地区。原生安装会在后台更新。看不到要用的账号时：执行 `/logout`，运行 `claude update`，完全退出终端后重开，再运行 `claude` 选择账号。

## 怎么选套餐

1. 只在网页里偶尔提问：免费档可以聊天，但不含 Claude Code。
2. 每周几次在自己的项目里改代码：先看 Pro。
3. 5 小时或每周限额经常在工作做完前用尽：再看 Max（Pro 的 5 倍）。仍然不够，再看 Ultra（每周 10 倍于 Pro；已验证账号没有 5 小时限额）。
4. 订阅额度明显不够、又要短时间重编码：可以改用 Console 按量 API，那是另一套账单。不想产生这笔费用，就拒绝 API 额度，并确认没有设置 `ANTHROPIC_API_KEY`。

能在 Anthropic 网站或应用商店用自己的支付方式开通时，直接在那里完成通常更省事。

## 常见问题

**免费档能用 Claude Code 吗？**  
不能。安装文档和定价页都写明免费计划不包含。个人要使用，需要 Pro、Max 或 Ultra。

**必须上 Max 才能用吗？**  
不用。Pro、Max、Ultra 都能用，是同一套工具。更高档提高的是共用额度。

**写代码会占用网页聊天的额度吗？**  
会。两边记在同一份额度里。网页看设置里的用量页，终端用 `/status`。

**设了 API Key 还会走订阅吗？**  
不会。`ANTHROPIC_API_KEY` 会使 Claude Code 按 API 计费。要走订阅，就不要同意使用这把密钥，并用订阅账号登录。

需要用人民币开通可以看 ZeroAi：[zeroai.si](https://zeroai.si/?utm_source=github_docs) （质保订阅，售后有人管）

## 相关文章

- [Claude Pro 和 Claude Max 怎么选？](claude-pro-vs-max.md)
- [Claude Pro 用量用完了怎么办？5 小时限额和每周上限说明](claude-usage-limit.md)
- [程序员选 Claude 还是 ChatGPT？](ai-for-programmers.md)
- [Claude Pro 人民币订阅值得开吗？](claude-pro-guide.md)
- [Claude Code 本地开发、稳定网络和手机远程审批](reclaude-claude-code-guide.md)
- [用 Cursor、Claude Code 写网站为什么总像默认模板？](vibui-ai-website-prompts.md)

重度使用 Claude Code 时，可以考虑具备独立 IPv4 的云桌面，或远程海外住宅网络上的真实 Mac 环境（源码留在本地），见 [reclaude.si](https://reclaude.si/?utm_source=github_docs)，站内说明见 [ReClaude 使用指南](reclaude-claude-code-guide.md)。用结构化提示词做落地页、动效和 AI 视频，见 [VibUI 提示词说明](vibui-ai-website-prompts.md) 和 [vibui.dev](https://vibui.dev/?utm_source=github_docs)。
