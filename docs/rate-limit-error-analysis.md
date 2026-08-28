# Claude API Rate Limit Error — Analysis & Solutions

## The Error

```
429 rate_limit_error
"This request would exceed your organization's rate limit of 10,000 input tokens per minute"
```

- **Organisation:** `74b370dd-d7d0-4ff0-ac65-ce483e177886`
- **Model:** `claude-sonnet-4-20250514`
- **Current limit:** 10,000 input tokens per minute
- **Trigger:** Bulk documentation creation in flows (e.g. "Manual - Update owner or Power Mails")

## Why This Is Happening

The bulk documentation feature sends multiple flow descriptions to the Claude API in rapid succession. Each flow's prompt likely contains several thousand input tokens (system prompt + flow metadata + steps). When processing flows back-to-back, the cumulative input tokens exceed 10,000 per minute — a very low limit that corresponds to the **free or lowest-tier API plan**.

For context, 10,000 input tokens is roughly 7,500 words — a single detailed flow prompt could consume a large portion of that.

---

## Solutions

### 1. Upgrade the API Subscription (Recommended)

The 10k tokens/min limit indicates a **Build tier (Tier 1)** plan. Higher tiers provide significantly more throughput:

| Tier | Input Tokens/min | How to Get |
|------|----------------:|------------|
| **Tier 1 (current)** | 10,000 | Default on sign-up |
| **Tier 2** | 40,000 | Spend $40+ on API credits |
| **Tier 3** | 80,000 | Spend $200+ on API credits |
| **Tier 4** | 400,000 | Spend $1,000+ on API credits |
| **Scale** | Custom | Contact sales at https://claude.com/contact-sales |

**Action:** Top up the API credit balance at https://console.anthropic.com/settings/billing to automatically unlock a higher tier. Even a modest top-up to Tier 2 would quadruple throughput.

### 2. Switch to a Cheaper/Smaller Model

Using a less token-expensive model means each request costs fewer tokens and rate limits are often higher:

| Model | Input Cost | Notes |
|-------|-----------|-------|
| `claude-sonnet-4-20250514` (current) | $3 / 1M tokens | Good quality, moderate cost |
| `claude-haiku-4-5-20251001` | $0.80 / 1M tokens | Much faster, cheaper, higher rate limits. Quality is lower but likely sufficient for documentation generation |

**Trade-off:** Haiku is ~4x cheaper and typically has higher rate limits per tier, but produces slightly less polished output. For structured documentation generation, this is usually acceptable.

### 3. Add Rate Limiting / Throttling in Code

Add a delay between API calls to stay under the tokens-per-minute ceiling:

- Calculate approximate tokens per request (e.g. ~3,000 input tokens per flow)
- Space requests so total tokens stay under the limit (e.g. max 3 requests/min at 3k tokens each)
- Use exponential backoff when a 429 is received

This doesn't require any subscription changes but **significantly slows down** bulk operations.

### 4. Add Request Queuing with Retry Logic

Instead of failing on 429, queue requests and retry with backoff:

- On 429, read the `retry-after` header and wait that duration
- Process the queue sequentially with built-in delays
- Show progress to the user so they know it's still working

This is complementary to any other solution — good practice regardless.

### 5. Reduce Token Usage per Request

- Trim the system prompt to only essential instructions
- Send less flow metadata (only what's needed for documentation)
- Use shorter field names or compress the input format

This buys marginal headroom but doesn't solve the fundamental throughput issue for large bulk operations.

### 6. Batch Processing with Token Budgeting

Split flows into batches that fit within the rate limit window:

- Process N flows, pause for 60 seconds, process the next N
- Show a progress indicator to the user

---

## Recommended Approach

**Short term:** Upgrade to at least **Tier 2** by adding API credits ($40+). This alone quadruples the rate limit to 40k tokens/min.

**Medium term:** Add retry logic with exponential backoff so 429 errors are handled gracefully regardless of tier.

**If cost is a concern:** Switch to `claude-haiku-4-5-20251001` for documentation generation — it's cheaper, faster, and has higher rate limits.
