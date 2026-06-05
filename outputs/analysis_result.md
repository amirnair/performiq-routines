# PerformIQ Unit Economics Analysis
**Hospital:** Demo Hospital | **Beds:** 50 | **Analysis Date:** 2026-06-05

---

## Stage 1 — Line-Item Computation

### A. Monthly Token Volumes (30-day basis)

| Stream | Cadence | Raw Volume | Monthly Factor | Monthly Tokens |
|--------|---------|-----------|----------------|----------------|
| Haiku Input | 25,000 / day | 25,000 | × 30 | **750,000** |
| Haiku Output | 7,000 / day | 7,000 | × 30 | **210,000** |
| Sonnet Input (weekly) | 15,000 / week | 15,000 | × 30 ÷ 7 = 4.286 | 64,286 |
| Sonnet Input (monthly) | — | 40,000 | × 1 | 40,000 |
| **Sonnet Input Total** | | | | **104,286** |
| Sonnet Output (weekly) | 5,000 / week | 5,000 | × 30 ÷ 7 | 21,429 |
| Sonnet Output (monthly) | — | 15,000 | × 1 | 15,000 |
| **Sonnet Output Total** | | | | **36,429** |

### B. Claude API — Effective Rates & Costs

**Discount logic:**

Cache discount applies to input tokens only; batch discount applies to all tokens. The two discounts stack (multiply).

- Blended input factor = (60% hits × 10% list price) + (40% misses × 100%) = **0.460**
- After 50% batch discount: 0.460 × 0.50 = **0.230** of list price
- Output factor = 1.00 × 0.50 = **0.500** of list price

| Token Stream | Volume (Mtok) | List Rate ($/Mtok) | Eff. Factor | Eff. Rate ($/Mtok) | Cost (USD) | Cost (INR @ ₹84) |
|---|---|---|---|---|---|---|
| Haiku Input | 0.750000 | $1.00 | 0.23 | $0.2300 | $0.1725 | ₹14.49 |
| Haiku Output | 0.210000 | $5.00 | 0.50 | $2.5000 | $0.5250 | ₹44.10 |
| Sonnet Input | 0.104286 | $3.00 | 0.23 | $0.6900 | $0.0720 | ₹6.04 |
| Sonnet Output | 0.036429 | $15.00 | 0.50 | $7.5000 | $0.2732 | ₹22.95 |
| **Total API** | | | | | **$1.0427** | **₹87.58** |

### C. Infrastructure Cost (Monthly)

| Item | Pool Cost/Month | Clients Sharing | Per-Client Cost |
|------|----------------|----------------|----------------|
| Shared Infrastructure | ₹3,763.00 | 10 | **₹376.30** |

### D. WhatsApp Messaging Cost (Monthly)

| Category | Rate | Volume | Monthly Cost |
|----------|------|--------|-------------|
| Utility Messages | ₹0.115 / msg | 5 msg/day × 30 days = 150 msgs | ₹17.25 |
| Marketing Messages | ₹0.86 / msg | 4 msgs/month | ₹3.44 |
| BSP Fee (pool ₹500 ÷ 10 clients) | — | — | ₹50.00 |
| **Total WhatsApp** | | | **₹70.69** |

### E. Labour Cost (Monthly)

| Hours | Rate (₹/h) | Monthly Cost |
|-------|-----------|-------------|
| 4 | ₹2,500 | **₹10,000.00** |

### F. Revenue & Payment Processing (Steady-State)

| Line Item | Amount |
|-----------|--------|
| Monthly Subscription (MRR) | ₹14,999.00 |
| Razorpay Processing Fee (2% of MRR) | –₹299.98 |
| **Net MRR** | **₹14,699.02** |
| Onboarding Fee (one-time, collected Month 1) | ₹30,000.00 |
| Razorpay on Onboarding (2%) | –₹600.00 |
| **Net Onboarding** | **₹29,400.00** |

### G. Monthly P&L — Steady-State (Month 2+)

| Line Item | INR |
|-----------|----:|
| Gross MRR | ₹14,999.00 |
| Razorpay Fee (2%) | –₹299.98 |
| **Net Revenue** | **₹14,699.02** |
| Claude API (Haiku + Sonnet) | –₹87.58 |
| Infrastructure (pool ÷ 10) | –₹376.30 |
| WhatsApp (utility + marketing + BSP share) | –₹70.69 |
| Labour (4 h × ₹2,500/h) | –₹10,000.00 |
| **Total COGS** | **–₹10,534.57** |
| **Gross Profit** | **₹4,164.45** |
| **Gross Margin** | **28.3%** |

### H. Year 1 Economics

| Line Item | INR |
|-----------|----:|
| Subscription Revenue (12 × ₹14,999) | ₹179,988.00 |
| Onboarding Fee (one-time) | ₹30,000.00 |
| **Gross Revenue** | **₹209,988.00** |
| Razorpay on Subscriptions (12 × ₹299.98) | –₹3,599.76 |
| Razorpay on Onboarding | –₹600.00 |
| **Net Revenue** | **₹205,788.24** |
| Total COGS (12 months × ₹10,534.57) | –₹126,414.84 |
| **Year 1 Gross Profit** | **₹79,373.40** |
| **Year 1 Gross Margin** | **38.6%** |

### I. Per-Bed Unit Metrics (50 beds)

| Metric | Value |
|--------|------:|
| MRR per Bed | ₹299.98 |
| Monthly COGS per Bed | ₹210.69 |
| Monthly Gross Profit per Bed (steady-state) | ₹83.29 |
| Year 1 Gross Profit per Bed | ₹1,587.47 |

### J. COGS Composition

| Cost Category | Monthly (₹) | % of COGS |
|---------------|------------:|----------:|
| Labour | ₹10,000.00 | 94.9% |
| Infrastructure | ₹376.30 | 3.6% |
| Claude API | ₹87.58 | 0.8% |
| WhatsApp | ₹70.69 | 0.7% |
| **Total COGS** | **₹10,534.57** | **100%** |

---

## Stage 2 — Independent Verification

Each computation from Stage 1 is re-derived independently below.

### Check 1 — Token Volumes

```
Haiku input/month:          25,000 × 30               = 750,000  ✓
Haiku output/month:          7,000 × 30               = 210,000  ✓
Sonnet input (weekly→mo): 15,000 × 30 / 7            = 64,285.7 ≈ 64,286  ✓
Sonnet input total:        64,286 + 40,000            = 104,286  ✓
Sonnet output (weekly→mo):  5,000 × 30 / 7           = 21,428.6 ≈ 21,429  ✓
Sonnet output total:       21,429 + 15,000            = 36,429   ✓
```

### Check 2 — Effective Rate Derivation

```
Input blended factor:
  Cache-hit portion:   60% × 10% of list  = 0.060
  Cache-miss portion:  40% × 100% of list = 0.400
  Pre-batch blended:                       = 0.460
  After batch (×0.50):                     = 0.230  ✓

Output factor: 1.00 × 0.50 = 0.500  ✓

Effective rates:
  Haiku input:   $1.00 × 0.23 = $0.2300/Mtok  ✓
  Haiku output:  $5.00 × 0.50 = $2.5000/Mtok  ✓
  Sonnet input:  $3.00 × 0.23 = $0.6900/Mtok  ✓
  Sonnet output: $15.00 × 0.50 = $7.5000/Mtok ✓
```

### Check 3 — API Cost Arithmetic

```
Haiku input:   0.750000 × $0.2300 = $0.172500
Haiku output:  0.210000 × $2.5000 = $0.525000
               Haiku subtotal      = $0.697500

Sonnet input:  0.104286 × $0.6900 = $0.071957
Sonnet output: 0.036429 × $7.5000 = $0.273214
               Sonnet subtotal     = $0.345171

Total USD:  $0.697500 + $0.345171 = $1.042671
Total INR:  $1.042671 × 84       = ₹87.584 ≈ ₹87.58  ✓
```

### Check 4 — Infrastructure

```
₹3,763 ÷ 10 = ₹376.30  ✓
```

### Check 5 — WhatsApp

```
Utility:   5 msg/day × 30 days = 150 msgs; 150 × ₹0.115 = ₹17.250
Marketing: 4 × ₹0.86           = ₹3.440
BSP share: ₹500 ÷ 10           = ₹50.000
Total:     17.250 + 3.440 + 50.000 = ₹70.690  ✓
```

### Check 6 — Labour

```
4 h × ₹2,500/h = ₹10,000.00  ✓
```

### Check 7 — Revenue & Razorpay

```
Razorpay on MRR:  ₹14,999 × 0.02 = ₹299.98
Net MRR:          ₹14,999 − ₹299.98 = ₹14,699.02  ✓
```

### Check 8 — COGS & Gross Profit

```
COGS = ₹87.58 + ₹376.30 + ₹70.69 + ₹10,000.00
     = ₹10,534.57  ✓

Gross Profit = ₹14,699.02 − ₹10,534.57 = ₹4,164.45  ✓
Gross Margin = ₹4,164.45 ÷ ₹14,699.02  = 28.33%     ✓
```

### Check 9 — Year 1

```
Revenue:       ₹14,999 × 12 = ₹179,988; + ₹30,000 = ₹209,988  ✓
Razorpay:      ₹179,988 × 0.02 + ₹30,000 × 0.02
             = ₹3,599.76 + ₹600.00 = ₹4,199.76  ✓
Net Revenue:   ₹209,988 − ₹4,199.76 = ₹205,788.24  ✓
COGS (12 mo):  ₹10,534.57 × 12 = ₹126,414.84  ✓
Year 1 GP:     ₹205,788.24 − ₹126,414.84 = ₹79,373.40  ✓
Year 1 GM:     ₹79,373.40 ÷ ₹205,788.24  = 38.57%      ✓
```

### Check 10 — Per-Bed Metrics

```
MRR/bed:      ₹14,999 ÷ 50 = ₹299.98  ✓
COGS/bed:     ₹10,534.57 ÷ 50 = ₹210.69  ✓
GP/bed:       ₹4,164.45 ÷ 50 = ₹83.29  ✓
Y1 GP/bed:    ₹79,373.40 ÷ 50 = ₹1,587.47  ✓
```

### Stage 2 Result: ✅ ALL 10 CHECKS PASS

No arithmetic errors detected. Stage 3 proceeds.

**Non-arithmetic flags for management:**

1. **Haiku input rate ($1.00/Mtok)** is above typical market pricing for Claude Haiku; confirm this reflects contractual or custom-tier pricing.
2. **Labour dominates COGS at 94.9%** — it is the primary lever for margin improvement, not the technology stack.
3. **Batch + cache discounts assumed to stack multiplicatively** — verify with API billing team that both apply simultaneously.
4. **LTV and CAC omitted** — no churn rate or acquisition cost provided in `hospital_assumptions.json`.

---

## Stage 3 — CFO Executive Summary

> *Stage 2 passed all 10 verification checks. Proceeding to client-ready summary.*

---

Demo Hospital generates ₹14,999/month in subscription revenue plus a one-time ₹30,000 onboarding fee. After Razorpay's 2% processing fee, steady-state net MRR is ₹14,699.

Monthly COGS totals ₹10,535, delivering gross profit of ₹4,164 at a **28.3% gross margin**. Labour — four support hours at ₹2,500/h — constitutes 94.9% of COGS and is the sole material cost driver. AI inference (Haiku + Sonnet combined) costs just ₹88/month, achieved via a 60% prompt-cache hit rate and 50% batch discount. Infrastructure and WhatsApp together contribute ₹447.

Including onboarding revenue, **Year 1 gross profit reaches ₹79,373** on ₹205,788 net revenue — a **38.6% blended margin**. At 50 beds, unit economics yield ₹300 MRR per bed and ₹83 gross profit per bed monthly.

**Primary margin lever:** Reducing labour from 4h to 2h/month through workflow automation adds ₹5,000 to gross profit and lifts steady-state margin from 28% to **62%**. The entire technology stack — API, infrastructure, and messaging — costs just ₹535/month and scales efficiently as client count grows.
