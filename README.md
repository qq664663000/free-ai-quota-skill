# Free AI Quota — 免费 AI 额度 Skill

一个帮 Agent 找「真免费、免绑卡」AI API 额度的 skill：大额免费 token、
每日重置额度、搜索/语音免费层，带实测额度、Base URL、重置时间和避坑提示，
以及免费额度轮换不卡死的配置方法。

An agent skill for finding genuinely free, no-credit-card AI API quotas —
large token grants for agent workloads, daily free tiers, search and speech
credits — with verified limits, base URLs, reset times, pitfalls, and a
rotation strategy that survives 429/402 errors.

## Install / 安装

```bash
npx skills add qq664663000/free-ai-quota-skill
```

## Live list / 实时清单

逐个实测核实的免费额度清单（筛选、重置倒计时、避坑）：
https://free-quota-radar.pages.dev/

## What's inside

- Heavy agent workloads: Dahl 100M tokens, MegaSeek 100M/day, SCNet 10M
- Light use & fallback: Routeway, OpenRouter `:free`, Kilo (no key),
  Cloudflare Workers AI, Google AI Studio, Groq
- Tools & speech: Ateve search/fetch, Deepgram, Speechmatics
- Free compute: Lightning AI CPU Studio
- Rotation rules: failover on 429/402, client timeouts, one heavy task at a time
- Pitfalls: card-required "free" tiers, real-name checks, region restrictions

Data verified December 2026; free tiers change — always re-check the
provider's pricing page. One account per provider; respect provider terms.

商务合作 / Business: 664663000@qq.com

## License

MIT

## Pro 版与更多 Skill

实战手册 Pro 版（Agent 轮换池配置、排障表、每日检查清单）及 AI短剧脚本分镜、薅羊毛线报、小红书文案等 Skill，在支付宝 SkillPay 货架订阅：https://skillpay.alipay.com/public/shelly-skills

