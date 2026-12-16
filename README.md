# Airouto

GPT / Claude API 中转服务，一个 API Key 接入 Claude Code、Codex、Cursor 等开发工具。

- 官网：https://airouto.com
- Telegram 频道：https://t.me/airouto
- 客服微信：watchmeice

> 价格与可用分组以站内模型广场实际显示为准；下表为 2026-12-16 站内数据，变动会在 Telegram 频道公告。

## 倍率（官方价 × 系数）

| 分组 | 倍率 |
|---|---|
| GPT 限时福利 | 0.091x |
| GPT PLUS 正价 | 0.234x |
| GPT PRO 正价 | 0.39x |
| GPT 企业特惠 | 0.52x |
| Claude Kiro 高缓 | 0.234x |
| Claude Kiro 正价 | 0.65x |
| Claude Max 满血 | 1.56x |
| Gemini Ultra | 0.78x |
| Grok Heavy 满血 | 0.325x |

## 充值

支付宝 / 微信支付，链动小铺下单自动发兑换码，站内兑换即时到账：

| 充值 | 到账额度 |
|---|---|
| ¥20 | $25 |
| ¥50 | $57 |
| ¥100 | $115 |
| ¥200 | $235 |
| ¥500 | $590 |

购买兑换码：https://wzyp.cn/shop/7BQ7V228
邀请返利：被邀请用户充值后，邀请人得 20% 返利到余额。

## 快速接入

1. 在 https://airouto.com/register 注册账号。
2. 购买兑换码并在站内「购买兑换」页兑换额度。
3. 按工具选择对应分组，创建 API Key。
4. Base URL 填 `https://airouto.com`（OpenAI 兼容接口为该域名 + `/v1/...`，Anthropic 兼容亦同域名）。各工具的详细配置见站内登录后的「5 分钟接入」文档。

OpenAI 兼容示例：

```bash
curl https://airouto.com/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "MODEL_NAME_FROM_CONSOLE", "messages": [{"role": "user", "content": "hello"}]}'
```

Anthropic 兼容示例：

```bash
curl https://airouto.com/v1/messages \
  -H "x-api-key: YOUR_API_KEY" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"model": "MODEL_NAME_FROM_CONSOLE", "max_tokens": 256, "messages": [{"role": "user", "content": "hello"}]}'
```

模型名以站内控制台所选分组实际提供的为准。

## 说明

- 本仓库仅为接入文档与公告镜像，不包含服务源码。
- 建议先小额充值测试延迟与扣费，确认符合需求后再加大额度。
- 问题反馈：客服微信 watchmeice，或 Telegram 频道 https://t.me/airouto 关联交流群。
