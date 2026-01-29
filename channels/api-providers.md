# API Providers | API 服务商

> 🌍 [Back to README](../README.md) | [返回首页](../README-zh.md)

API services for developers to integrate Claude into their applications.

---

## Comparison Table

| Provider | Models | Free Credit | Pricing | China Access |
|----------|--------|-------------|---------|---------------|
| Anthropic | All | $5 (new) | Official | VPN needed |
| AWS Bedrock | All | AWS Free Tier | ~Same as official | VPN needed |
| Google Vertex | All | $300 GCP | ~Same as official | VPN needed |
| OpenRouter | All | Limited free | Market rates | Maybe VPN |

---

## Anthropic (Official)

**URL**: https://console.anthropic.com

**Description**: Official API from Claude's creator.

### Pricing (per million tokens)

| Model | Input | Output |
|-------|-------|--------|
| Claude Opus 4.5 | $15 | $75 |
| Claude Sonnet 4.5 | $3 | $15 |
| Claude Haiku 4.5 | $0.25 | $1.25 |

### Free Credits

- **New users**: $5 credit
- **Expiry**: ~3 months
- **What you get**: ~1.5M Sonnet tokens or ~20M Haiku tokens

### Requirements

- Credit card (verification)
- Phone number (some regions)
- VPN (China)

### Rate Limits (Free Tier)

| Model | RPM | TPM |
|-------|-----|-----|
| Opus 4.5 | 50 | 20K |
| Sonnet 4.5 | 50 | 40K |
| Haiku 4.5 | 50 | 50K |

### Why Use It

- ✅ Official, most reliable
- ✅ Latest models first
- ✅ Best documentation
- ✅ $5 free credit

---

## Amazon Bedrock

**URL**: https://aws.amazon.com/bedrock/claude/

**Description**: Claude via AWS infrastructure.

### Pricing

- Similar to Anthropic official rates
- Billed through AWS

### Free Options

| Program | Credit | Eligibility |
|---------|--------|-------------|
| AWS Free Tier | Limited | All new users |
| AWS Activate | Up to $100K | Startups |
| AWS Educate | Varies | Students |

### Why Use It

- ✅ AWS integration
- ✅ Enterprise features
- ✅ Can combine with other AWS credits
- ✅ SOC2, HIPAA compliance
- ⚠️ More complex setup

### Setup Guide

1. Create AWS account
2. Enable Bedrock in console
3. Request Claude model access
4. Use AWS SDK or API

---

## Google Cloud Vertex AI

**URL**: https://cloud.google.com/vertex-ai/docs/generative-ai/model-garden/claude-models

**Description**: Claude via Google Cloud.

### Pricing

- Similar to Anthropic official rates
- Billed through GCP

### Free Options

| Program | Credit | Eligibility |
|---------|--------|-------------|
| GCP Free Trial | $300 | New users |
| Google for Startups | Up to $200K | Startups |
| Google Cloud for Students | Varies | Students |

### Why Use It

- ✅ $300 free credit for new users
- ✅ GCP integration
- ✅ Enterprise features
- ⚠️ Need to enable Claude access

---

## OpenRouter

**URL**: https://openrouter.ai

**Description**: Unified API for multiple AI providers.

### Pricing

- Market rates (similar to official)
- Some markup for convenience
- Transparent pricing page

### Free Options

- Some models free (with rate limits)
- Occasional free credits promotions
- Pay-as-you-go (no subscription)

### Why Use It

- ✅ One API for all providers
- ✅ No monthly commitment
- ✅ Easy to switch models
- ✅ Good for testing
- ⚠️ Slight markup on some models

### Supported Models

```
claude-opus-4-5-20251101
claude-sonnet-4-5-20251022
claude-haiku-4-5-20251015
```

---

## Third-Party API Resellers

> ⚠️ **Warning**: Third-party resellers may:
> - Log your requests
> - Provide unstable service
> - Violate Anthropic ToS
> - Disappear with your money

### Common Characteristics

- Lower prices than official
- Accept local payment (Alipay, WeChat)
- No VPN needed
- Variable reliability

### Risk Assessment

| Risk | Impact |
|------|--------|
| Data logging | High - assume all data is logged |
| Service outage | Medium - no SLA guarantees |
| Account ban | Low-Medium - your account, not theirs |
| Price changes | Medium - can change anytime |

### Our Stance

We don't recommend specific third-party resellers due to:
- Inability to verify their practices
- Frequent changes in service
- Potential security risks

If you choose to use them:
- Never send sensitive data
- Don't prepay large amounts
- Have a backup plan

---

## Cost Comparison Example

**Scenario**: 100 conversations/day, ~2000 tokens each

| Provider | Model | Monthly Cost |
|----------|-------|-------------|
| Anthropic | Sonnet 4.5 | ~$18-25 |
| Anthropic | Haiku 4.5 | ~$1.50-2 |
| Bedrock | Sonnet 4.5 | ~$18-25 |
| Vertex | Sonnet 4.5 | ~$18-25 (use $300 credit first) |

---

## Recommendations

### For Startups

1. **AWS Activate** - Apply for up to $100K credits
2. **Google for Startups** - Apply for up to $200K credits
3. Use Bedrock or Vertex with credits

### For Students

1. **GCP Free Trial** - $300 credit
2. **AWS Educate** - Educational credits
3. **GitHub Student Pack** - Various benefits

### For Hobbyists

1. **Anthropic** - $5 free, then pay-as-you-go
2. **OpenRouter** - No subscription needed

### For Enterprise

1. **Bedrock or Vertex** - Compliance, SLAs
2. **Anthropic Enterprise** - Direct relationship

---

**Last Updated**: January 2026
