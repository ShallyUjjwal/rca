# Why are Swiggy's repeat orders declining in Bengaluru?

**My PM case study · practice project**

I worked through this as a practice problem: what I asked first, what the numbers pointed to, and what I would do about it.

| | |
|---|---|
| **Company** | Swiggy |
| **Problem** | 18% decline in monthly repeat orders |
| **Period** | Last two months (case prompt) |
| **Method** | Segmentation, delivery funnel, root cause tree |

> **About the data:** the numbers are illustrative, not taken from Swiggy. They are only set up to run the analysis.

---

## Contents

1. [The short version](#the-short-version)
2. [What I was asked](#what-i-was-asked)
3. [Where I looked](#where-i-looked)
4. [Who dropped the most](#who-dropped-the-most)
5. [What changed in operations](#what-changed-in-operations)
6. [Do bad experiences line up with fewer orders?](#do-bad-experiences-line-up-with-fewer-orders)
7. [Mapping the possible causes](#mapping-the-possible-causes)
8. [Digging into delivery](#digging-into-delivery)
9. [What I think is going on](#what-i-think-is-going-on)
10. [What I'd do about it](#what-id-do-about-it)
11. [How I'd test it](#how-id-test-it)
12. [What I took from this](#what-i-took-from-this)
13. [Where I landed](#where-i-landed)

---

## The short version

The brief was that repeat orders in Bengaluru dropped 18% in two months. I looked at customers, delivery, pricing, restaurants, the app and outside factors. In the case data, delivery kept coming up, so that is where I spent most of my time.

| Active delivery partners | Average delivery time | Partner assignment time |
|---|---|---|
| 10,000 → 8,000 (−20%) | 32 → 41 min (+28%) | 3 → 11 min (+8 min) |

Complaints about late delivery and delivery charges went up too. My best guess is that there aren't enough delivery partners and orders take too long to get assigned, with higher delivery fees making it worse. It's a guess. I'd need real order, customer and partner data to say more.

## What I was asked

Monthly repeat orders in Bengaluru are down 18% over two months. That matters because people who keep coming back are where most of the long-term value is.

Before anything else I had to pin down what "repeat order" means. I took it as a customer placing another order after an earlier one, not someone tapping the reorder button. With real data I'd also check what the 18% is measured against, over what window, and whether it's a drop in order count or in rate.

The goal: work out what's behind the drop and suggest fixes we can measure.

## Where I looked

| Area | What I checked |
|---|---|
| Customer behaviour | Frequency, churn, changing preferences |
| **Delivery experience** (my focus) | Partner availability, assignment, delivery time |
| Pricing | Delivery and platform fees, discounts |
| Restaurant experience | Quality, cancellations, missing items |
| Product experience | App performance, checkout, tracking |
| External factors | Competition, weather, economy |

## Who dropped the most

My first question was who is actually ordering less.

Repeat-order decline by customer segment:

```
New customers       █░░░░░░░░░░░░░░░░░░░   5%
Existing customers  ██████████████░░░░░░  25%
High-frequency      ██████████████████░░  32%
```

Regulars are hurting most, and new customers barely moved. So I don't think this is an acquisition problem. Something got worse for people who already order a lot. Next I'd compare cohorts by delivery experience and fees, and check whether those customers are ordering less or have gone quiet altogether. I'd also make sure high-frequency customers aren't counted twice inside the existing group.

## What changed in operations

| Metric | Earlier | Current | Change |
|---|---|---|---|
| Active delivery partners | 10,000 | 8,000 | −20% |
| Average delivery time | 32 min | 41 min | +28% |
| Restaurant cancellation rate | 4% | 7% | +3 pts |
| Customer complaint rate | 5% | 11% | more than doubled |
| Delivery charge | ₹20 | ₹35 | +75% |

Change in complaints vs the previous period:

```
Late delivery          ████████████████████░░  +35%
Food quality           ███████░░░░░░░░░░░░░░░  +12%
High delivery charges  ██████████████████████  +40%
Missing items          ████░░░░░░░░░░░░░░░░░░   +8%
```

Late delivery and delivery charges both jumped. That tells me where to dig, but it doesn't prove either is the cause.

## Do bad experiences line up with fewer orders?

Repeat-order decline by experience group:

```
Delay only           ██████████████████░░░░░░  30%
Higher charges only  ███████░░░░░░░░░░░░░░░░░  12%
Both                 ███████████████████████░  45%
Neither              ███░░░░░░░░░░░░░░░░░░░░░   5%
```

People who got both delays and higher charges dropped the most. Delays on their own hurt more than higher charges on their own. I'm careful here, because this is only a pattern. Where people live, when they order and how often they ordered before could explain part of it.

## Mapping the possible causes

```mermaid
flowchart TD
    P["18% decline in repeat orders"]
    P --> C["Customer behaviour<br/>reduced frequency, churn, competitor switching"]
    P --> D["Delivery experience (my focus)<br/>fewer partners, longer assignment, longer pickups, late deliveries"]
    P --> PR["Pricing and value<br/>higher delivery charges, platform fees, fewer discounts, surge"]
    P --> R["Restaurant experience<br/>quality, cancellations, missing items"]
    P --> A["Product experience<br/>app performance, checkout failures, tracking"]
    P --> E["External factors<br/>competitor offers, weather, economy"]
```

These are possible explanations, not confirmed ones. I have no data yet on competitors, weather, the app or restaurants.

## Digging into delivery

Minutes spent at each delivery stage:

| Stage | Earlier | Current | Change |
|---|---|---|---|
| Order acceptance | 2 | 2 | 0 |
| Restaurant preparation | 12 | 13 | +1 |
| **Partner assignment** | **3** | **11** | **+8** |
| Pickup travel | 5 | 6 | +1 |
| Delivery to customer | 10 | 9 | −1 |
| **Total** | **32** | **41** | **+9** |

Delivery time went up by 9 minutes in total, and 8 of those minutes come from partner assignment. Restaurant prep, pickup travel and the final delivery barely changed.

| Assignment metric | Earlier | Current |
|---|---|---|
| Assignment acceptance | 90% | 65% |
| Average assignment attempts | 1.2 | 2.8 |
| System processing time | 20 sec | 22 sec |

The system itself isn't slower (20 vs 22 seconds). So I suspect partners are turning orders down, rather than a software problem.

### Why would partners say no?

```
Long pickup distance      ███████████████████████████████████  35%
Low expected earnings     ████████████████████████████░░░░░░░  28%
Unfavourable destination  ██████████████████░░░░░░░░░░░░░░░░░  18%
Partner unavailable       ████████████░░░░░░░░░░░░░░░░░░░░░░░  12%
Other                     ███████░░░░░░░░░░░░░░░░░░░░░░░░░░░░   7%
```

| Partner economics | Earlier | Current |
|---|---|---|
| Average pickup distance | 2 km | 5 km |
| Earnings per order | ₹45 | ₹42 |
| Fuel cost per order | ₹8 | ₹13 |
| **Earnings after fuel** | **₹37** | **₹29 (−21.6%)** |

*Simplified: excludes incentives, waiting time and other partner costs.*

## What I think is going on

My working theory, which I haven't proven:

```mermaid
flowchart TD
    A["Fewer active partners<br/>10,000 → 8,000"]
    B["Longer pickups, less attractive earnings<br/>2 km → 5 km; ₹37 → ₹29 after fuel"]
    C["More rejections and retries<br/>acceptance 90% → 65%"]
    D["Longer assignment<br/>3 → 11 min"]
    E["Slower delivery, more complaints<br/>32 → 41 min"]
    F["Fewer repeat orders<br/>strongest among regular customers"]
    A --> B --> C --> D --> E --> F
```

| Hypothesis | Status |
|---|---|
| Partner availability fell | Supported by the case data |
| Assignment is the bottleneck | Strong operational signal |
| Delays are linked to fewer repeat orders | Strong association |
| Pickup distance and earnings drive rejections | Plausible |
| Higher charges contribute | Plausible |
| Restaurant experience contributes | Needs investigation |
| Competitors are taking customers | Not established, no data |

Every step in that chain is an assumption until I can check it against order-level and partner-level data.

## What I'd do about it

Each idea below targets a specific link in the chain, so I can tell afterwards which one actually moved the numbers.

| Idea | What exactly changes | Link it targets |
|---|---|---|
| Nearest-partner matching | Cap pickup distance at about 3 km and offer the order to the closest available partners first | Long pickups, retries |
| Distance-based pay | Add a pickup-distance bonus once a pickup passes 3 km, so long trips stop being a loss | Low earnings after fuel |
| Peak-hour incentives | Pay a bonus for being online in zones and hours where supply is short | Fewer active partners |
| Order batching | Let one partner pick up two nearby orders from the same area | Partner efficiency, earnings |
| Honest delay messages | Show a realistic ETA and a delay notice before the customer gets anxious | Complaints |
| Clearer fees | Show the full fee breakdown before checkout | Charge complaints |
| Cancellation watch | Flag restaurants with repeated cancellations and fix or deprioritise them | Cancellations |

### What I'd do first

My own judgement of impact and effort, to be checked with engineering and operations.

| Idea | Impact | Effort | Priority |
|---|---|---|---|
| **Nearest-partner matching** | High | Medium | **Start now** |
| **Distance-based pay** | High | Medium | **Start now** |
| Peak-hour incentives | High | Medium | Next |
| Honest delay messages | Medium | Low | Quick win |
| Clearer fees | Medium | Low | Quick win |
| Cancellation watch | Medium | Medium | Next |
| Order batching | Medium | High | Later |

### Separating delays from delivery fees

Higher fees and slower delivery arrived at the same time, so I can't yet say which one is costing orders. To separate them I'd compare customers in zones where fees rose but delivery stayed fast with customers where delivery slowed but fees stayed flat. If I could, I'd also run a small fee test in a few zones with normal delivery times and see whether repeat orders move.

## How I'd test it

I wouldn't roll anything out citywide first. I'd run a six-week pilot in a few Bengaluru zones and compare them with similar zones left alone: baseline in week 1, design in week 2, run it in weeks 3 and 4, analyse in week 5, then decide in week 6 whether to expand, adjust or stop.

| Metric | Illustrative baseline | Proposed target |
|---|---|---|
| Assignment acceptance | 65% | 85% |
| Assignment time | 11 min | 5 min |
| On-time delivery | 70% | 90% |
| Complaint rate | 11% | 6% |
| Repeat-order index | 68 | 85 |

I'd also watch partner earnings after costs, cancellations and delivery cost per order, so that fixing the customer side doesn't quietly break the economics. These targets are my own pilot goals, not Swiggy benchmarks, and an index of 85 isn't a promise of winning back the full 18%.

## What I took from this

The segment split changed the whole direction: because regulars fell far more than new customers, I stopped thinking about acquisition. Breaking delivery time into stages mattered even more. Without it, "delivery is slow" would have sent me after the wrong fix.

The part I'm least sure about is how much the fees matter compared with the delays. I'd want that settled with real data before spending on a solution.

## Where I landed

I think the main culprits are too few delivery partners and slow assignment, with higher delivery fees and restaurant cancellations possibly adding to it.

But the figures are illustrative, so this isn't a confirmed diagnosis. To confirm it I'd want real customer, order and partner data, conversations with delivery partners, and the pilot above.

---

*A practice case study using illustrative figures, not Swiggy's actual data.*
