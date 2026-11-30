# Growth Framework Overview
### The full story — no code required

---

## The situation

NowStream spent Q2 optimizing media. The team was disciplined: they ran geo-experiments, reallocated budget toward lower-CAC channels, improved creative performance. By the end of the quarter, the numbers looked good.

**CAC down 22%. New subscriber volume up 18%.**

Then the CFO asked the question no one had an answer for:

> *"If acquisition improved, why did the active base stop growing?"*

---

## The diagnosis (Chapter 00)

The answer was in the math that the acquisition dashboard wasn't showing.

NowStream was acquiring approximately 42,000 new subscribers per month. But it was also churning approximately 47,000. The net result: a base that shrank by 5,000 subscribers every month, regardless of how well the media team performed.

Optimizing acquisition without fixing churn is the equivalent of bailing water from a leaking boat with increasing efficiency. The boat still sinks. It just sinks more slowly.

**The real problem was not acquisition. It was that the platform had no retention system.**

---

## Understanding who the users are (Chapter 01)

Before building any intervention, the team needed to understand the structure of the subscriber base. Behavioral segmentation revealed three distinct groups:

**Champions (18% of base):** High engagement, low churn risk, long tenure. They watch live content regularly, return multiple times per week, and have never contacted support with a cancellation intent. Their LTV is 4.2x the platform average.

**At-Risk (31% of base):** Moderate engagement that is declining. They were active in their first 30 days but their session frequency has been dropping since D45. They are the most important segment — large enough to matter, early enough to save.

**Lost (51% of base):** Low engagement, high churn probability. Most of them never activated in the first place. Retention interventions on this group have near-zero ROI.

**The implication:** 51% of the subscriber base was already unreachable by retention. The intervention budget needed to focus entirely on the At-Risk segment — 31% of the base, with a realistic recovery window.

---

## Finding the activation moment (Chapter 02)

The team investigated what separated subscribers who stayed from subscribers who left in the first 60 days.

The finding was precise: **subscribers who watched 3 or more content items in their first 7 days retained at 74% through day 60. Subscribers who watched fewer than 3 items retained at 31%.**

This was the activation threshold: D7, 3 content items watched.

A subscriber who crossed this threshold was 2.4x more likely to still be active at D60. The implication for product and CRM was immediate — any intervention that moves a new subscriber from 2 content items to 3 in the first week has a measurable impact on 60-day retention.

---

## Predicting who is about to leave — and why (Chapter 03)

With the activation threshold defined, the team built a churn forecasting model incorporating behavioral features: session frequency trend, days since last login, content diversity, live vs. on-demand ratio, and support contact history.

The model identified **41,000 subscribers in the high-risk zone** for churning within 30 days.

More importantly, it identified the dominant cause: **subscribers in the At-Risk segment who had not watched any live content between D10 and D14 were churning at 2.8x the rate of those who had.** Live content was acting as a retention anchor that the platform had not been actively promoting to new subscribers.

This became the basis for the retention intervention tested in Chapter 07.

---

## Were we acquiring the right users? (Chapter 04)

With the retention picture clear, the team returned to acquisition — but now with a different question. Not *"which channel has the lowest CAC?"* but *"which channel acquires subscribers who actually activate and stay?"*

Incrementality testing using geo-lift methodology revealed a significant gap between reported ROAS and true incremental ROAS (iROAS):

- **Channel A (social video):** Reported ROAS 3.1x → iROAS 2.7x. Genuinely incremental.
- **Channel B (display retargeting):** Reported ROAS 4.8x → iROAS 0.6x. Almost entirely capturing users who would have converted organically.
- **Channel C (connected TV):** Reported ROAS 2.2x → iROAS 3.4x. Undervalued by last-touch attribution; actually driving new audiences.
- **Channel D (search brand):** Reported ROAS 6.1x → iROAS 0.4x. Bidding on the brand's own name — capturing intent, not creating it.
- **Channel E (influencer):** Reported ROAS 1.9x → iROAS 2.1x. Genuinely incremental, slight underperformance vs. social video.

**The acquisition budget was significantly misallocated.** Two of the five channels were consuming 38% of the budget while generating less than 8% of incremental subscribers.

---

## Reallocating the budget (Chapter 05)

With true iROAS per channel established, the Media Mix Model quantified the saturation curves — the point at which additional investment in each channel stops generating proportional returns.

Channel A and Channel C were both below saturation. Channel B and Channel D were well past it.

The budget reallocation scenario — shifting 30% of spend from Channel B and Channel D toward Channel A and Channel C — projected an annual LTV recovery of **R$2.1M**, driven by acquiring subscribers with higher activation rates and longer tenures.

---

## Was the pricing right? (Chapter 06)

The segmentation from Chapter 01 enabled a pricing analysis that the blended average had been hiding.

Willingness-to-pay modeling by segment showed that **Champions were price-inelastic up to a 25% price increase.** They were not subscribing because of price — they were subscribing because of content. A price increase would not move their churn curve.

The At-Risk segment showed moderate price sensitivity, but their churn was driven by engagement, not price. Discounting them would reduce revenue without meaningfully improving retention.

**The current pricing was leaving an estimated R$4.8M annually uncaptured** from the Champions segment alone — subscribers who would have paid more and stayed regardless.

---

## Testing the retention intervention (Chapter 07)

The churn model's finding — that absence of live content in D10–D14 was the strongest predictor of At-Risk churn — led to a specific intervention hypothesis:

> *"A personalized push notification at D10, suggesting a live channel aligned with the subscriber's content history, will reduce 30-day churn in the At-Risk segment by at least 10%."*

The test was pre-registered: primary metric (30-day churn rate), minimum detectable effect (10%), statistical power (80%), significance threshold (p < 0.05), and guardrail metric (D30 content consumption — it should not decrease).

**Result:** 17% reduction in 30-day churn in the treatment group (p = 0.03). Guardrail metric improved slightly. The intervention passed all three gates: primary metric exceeded threshold, guardrail was not compromised, result was statistically significant.

Decision: **Scale.**

---

## From signal to decision (Chapter 08)

The retention intervention test was one of four active experiments running simultaneously. The decision protocol defined three outcomes for each:

| Experiment | Primary metric result | Decision |
|---|---|---|
| Live content push at D10 | +17% retention (p=0.03) | **Scale** — full rollout within 2 weeks |
| Onboarding sequence redesign | +4% activation (p=0.21) | **Iterate** — effect direction positive but underpowered; retest with longer window |
| Win-back campaign for Lost segment | -1% reactivation (p=0.67) | **Kill** — no signal, budget reallocated |
| Annual plan upsell for Champions | +11% conversion (p=0.04) | **Scale** — consistent with pricing analysis |

The protocol eliminated the two most common failure modes in experimentation: calling winners too early and keeping losing experiments alive indefinitely.

---

## Did the model predict what happened? (Chapter 09)

Ninety days after the retention intervention rolled out, the team compared model predictions to observed outcomes.

The churn model had predicted **38,000 churns** in the 90-day window post-intervention. The actual number was **41,000** — 8% higher than predicted.

The delta was traceable. A new acquisition cohort from Channel E (influencer) entered the base during the period with a price sensitivity profile the model had not seen before — younger demographic, higher churn at first billing cycle. The model had been trained on historical cohorts that did not include this segment.

**The calibration loop produced three outputs:**
1. The churn model was retrained with the new cohort data
2. Channel E was flagged for cohort-specific monitoring going forward
3. The 8% prediction gap became the new baseline tolerance for model drift alerts

This is what closing the loop looks like: not a perfect model, but a model that gets more accurate every cycle.

---

## The core lesson

> Acquisition efficiency is a necessary but not sufficient condition for base growth.
>
> The frameworks that matter most are the ones that extend the life of a subscriber after they sign up. Acquisition optimization, in isolation, only makes the treadmill faster.
>
> A complete growth framework connects diagnosis, segmentation, activation, retention, acquisition quality, budget allocation, pricing, experimentation, decision-making, and calibration into a single loop. Remove any one element and the loop breaks.

---

*For the technical implementation of each chapter, see the corresponding notebooks in the repository.*
