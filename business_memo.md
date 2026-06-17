# Business Memo

**TO:** Head of Growth & Customer Retention  
**FROM:** Data Analytics  
**DATE:** October 2025  
**RE:** What the data tells us before we spend a single rupee on retention campaigns

---

## The Headline Numbers

Before we discuss strategy, three numbers must be on the table:

- **Overall churn rate: 46.96%.** Nearly half the customer base made zero purchases in the 60 days following our September snapshot. This is not a marginal problem — it is a structural one.
- **Among customers who last ordered more than 180 days ago: 91.4% churned.** At that recency level, no campaign will recover the majority of them. The intervention window is much earlier.
- **57.75% of customers are not enrolled in the loyalty programme.** This is the largest single retention lever we are not pulling.

---

## 1. The Problem Is Concentrated in Two Behavioural Signals — Not Hundreds

The data is unusually clear. When we rank all variables by their association with churn, two dominate everything else:

**Recency** (days since last order):
- 0–30 days: **11.7% churn**
- 31–60 days: **30.4% churn**
- 61–90 days: **45.7% churn**
- 91–180 days: **78.7% churn**
- 180+ days: **91.4% churn**

**Frequency** (orders in the last 180 days):
- 0 orders: **91.4% churn**
- 1 order: **53.1% churn**
- 2 orders: **35.9% churn**
- 3 orders: **19.9% churn**
- 4+ orders: **10.5% churn**

The implication is direct: the company should define its retention intervention window as **day 30–60 after the last order**, not day 90–180. By day 90, 45.7% of those customers are already gone. By day 180, recovery is nearly impossible at scale.

---

## 2. App Dormancy Is a Leading Indicator — Not a Lagging One

Our web/app event data reveals that customers disengage from the platform *before* their order lapses, not after. Specifically:

- Customers with **zero sessions** in the last 30 days churn at **66.3%**
- Customers who **last visited 30+ days ago** churn at **88.4%**
- Customers who visited **within the last 3 days** churn at only **16.1%**

This means we have an early-warning window that is currently unused. A customer who has not opened the app in 15 days and has not ordered in 45 days is already at very high churn risk — but they have not yet officially "churned" by any current measure. The retention team should be notified at this point, not at 60 or 90 days of order silence.

**Recommendation before any campaign launch:** Configure a real-time alert that flags customers who meet both conditions (no session in 14d AND no order in 45d). Do not wait for the monthly reporting cycle.

---

## 3. The Loyalty Programme Gap Is a Revenue Problem Disguised as a CRM Problem

1,386 of our 2,400 customers — 57.75% — are not enrolled in the loyalty programme. This group churns at 48.3%, vs Platinum members at 37.1%. The 11-percentage-point gap represents roughly 150 customers who would be retained simply by enrolling them.

But the more important point is this: the programme exists, it clearly reduces churn, and yet the majority of customers have never joined. Before we invest in win-back campaigns for already-churned customers, we should answer: **why are new customers not being enrolled?** Is loyalty enrolment visible in the post-purchase flow? Is there an incentive to join at order 1?

The answer to this question is worth more than any discount campaign targeting lapsed customers.

---

## 4. Not All Acquisition Channels Are Equal — and We Are Treating Them as If They Are

Our two highest-volume acquisition channels have materially different churn profiles:

| Channel | Churn Rate |
|---|---|
| Google Search | 50.4% |
| Instagram | 49.9% |
| Influencer | 47.6% |
| Referral | 42.2% |
| **Organic** | **39.8%** |

Google Search and Instagram — almost certainly our highest-spend paid channels — churn at 10+ percentage points higher than Organic. Paid channel customers likely responded to a promotional offer. Once the offer expires, so does their engagement.

**What to investigate:** Is the post-acquisition journey channel-specific? Customers from Instagram need a different Day-1 experience than customers from Organic search. A single onboarding email sequence applied to all channels is almost certainly underserving some and over-serving others. The retention team cannot fix this — only the acquisition and CX teams can, but the analytics team must raise it.

---

## 5. Our Campaigns Are Not Differentiating — We Need to Know Why

The intervention history shows that customers who received `new_launch` campaigns churn at **51.0%** — higher than the overall average of 47.0%. `free_shipping` and `bundle_discount` campaigns show nearly identical churn rates to customers who received no campaign at all (46.3% vs 45.2%).

This does not necessarily mean campaigns don't work. It may mean:
- Campaigns are currently being sent to already-at-risk customers (selection bias — we are treating the sick, not preventing illness)
- We are measuring the wrong outcome (response rate ≠ retention rate)
- `new_launch` campaigns are attracting one-time buyers who respond to novelty, not recurring customers

**Before the next campaign is sent:** Define a holdout control group. Any campaign without a control group produces activity metrics, not effectiveness evidence. The current data cannot tell us whether campaigns are helping or hurting.

---

## What We Must Resolve Before Launching a Retention Programme

| Question | Why It Matters | Owner |
|---|---|---|
| Why are 57.75% of customers not in the loyalty programme? | Loyalty enrolment is the highest-leverage retention mechanism we already have | CX / Product |
| Is the 30–60 day post-order window being monitored in real time? | The current intervention window (90+ days) is too late for most customers | Engineering / CRM |
| Are campaigns targeted at high-risk customers or broad lists? | Without targeting, campaign spend cannot be justified | CRM / Analytics |
| Do we have control groups for any existing campaign? | Without controls, we cannot measure ROI | Analytics |
| Are the 7 high-value orders (>₹5,000) real transactions? | If genuine, these customers need a premium retention track | Finance / CS |

---

## Summary

The data is telling a consistent story: **customers disengage early, the warning signals are measurable, and the largest retention lever (loyalty enrolment) is not being used for 57.75% of the base.** The company does not need a more sophisticated campaign matrix before it has solved these foundational gaps.

*This memo is based on the full data audit in `eda_audit.ipynb`. All percentages reflect the 2,400-customer labelled cohort with snapshot date 2025-09-30.*
