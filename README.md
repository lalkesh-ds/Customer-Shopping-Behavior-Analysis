# Customer Shopping Behavior Analysis

## Overview

This project digs into a retail transactions dataset of **3,900 purchases** spanning multiple product categories. The aim was to understand how customers shop — their spending habits, loyalty patterns, product preferences, and how subscriptions influence buying behavior — and to turn those patterns into concrete business recommendations.

The workflow moves through three stages: cleaning and preparing the data in Python, running targeted business queries in SQL, and finally visualizing everything in an interactive Power BI dashboard.

## Dataset at a Glance

- **Records:** 3,900 transactions
- **Fields:** 18 columns covering three broad areas:
  - **Customer info:** age, gender, location, subscription status
  - **Order details:** item purchased, category, purchase amount, season, size, color
  - **Behavioral signals:** discount usage, promo code usage, previous purchase count, purchase frequency, review rating, shipping method
- **Data quality note:** the `Review Rating` field had 37 missing entries that needed handling

## Part 1 — Cleaning & Preparing the Data (Python)

Before any analysis, the raw data needed some work:

- **Loaded** the dataset with `pandas` and ran `df.info()` / `.describe()` to get a feel for structure, types, and distribution.
- **Filled in missing review ratings** using the median rating within each product category, rather than a single global median — this keeps the imputed values realistic for each product type.
- **Standardized column names** into snake_case throughout, making the schema easier to reference in code and SQL.
- **Engineered two new features:**
  - `age_group` — bucketed raw ages into readable segments (Young Adult, Adult, Middle-aged, Senior)
  - `purchase_frequency_days` — converted the categorical purchase-frequency field into a usable numeric measure
- **Checked for redundancy** between `discount_applied` and `promo_code_used` — since they tracked essentially the same behavior, `promo_code_used` was dropped to avoid duplication.
- **Pushed the cleaned dataset into PostgreSQL** so the next phase of analysis could be done in SQL.

## Part 2 — Answering Business Questions (SQL)

With the data sitting in PostgreSQL, I ran a series of queries aimed at specific business questions:

### 1. Revenue split by gender
| Gender | Revenue |
|---|---|
| Male | $157,890 |
| Female | $75,191 |

Male customers account for roughly two-thirds of total revenue in this dataset.

### 2. Discount users who still spend above average
Identified 839 customers who used a discount code yet still spent more than the overall average purchase amount — a segment worth understanding, since they're clearly not price-sensitive in the way discount usage might suggest.

### 3. Top 5 highest-rated products
| Product | Avg. Rating |
|---|---|
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

### 4. Standard vs. Express shipping — spend comparison
| Shipping Type | Avg. Purchase Amount |
|---|---|
| Express | $60.48 |
| Standard | $58.46 |

Express shipping customers spend slightly more per order on average.

### 5. Subscribers vs. non-subscribers
| Subscribed | Customers | Avg. Spend | Total Revenue |
|---|---|---|---|
| Yes | 1,053 | $59.49 | $62,645 |
| No | 2,847 | $59.87 | $170,436 |

Interestingly, average spend per order is nearly identical between the two groups — subscribers aren't spending more per transaction, but non-subscribers make up the bulk of total revenue simply due to their larger numbers.

### 6. Products most reliant on discounting
| Product | % of Purchases Discounted |
|---|---|
| Hat | 50.00% |
| Sneakers | 49.66% |
| Coat | 49.07% |
| Sweater | 48.17% |
| Pants | 47.37% |

These items sell heavily on price incentives — worth watching from a margin perspective.

### 7. Customer segments by purchase history
| Segment | Customers |
|---|---|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

The customer base skews heavily loyal, which is a strong signal for retention-focused strategy.

### 8. Best-selling product per category
| Category | Top Product | Orders |
|---|---|---|
| Accessories | Jewelry | 171 |
| Clothing | Blouse | 171 |
| Footwear | Sandals | 160 |
| Outerwear | Jacket | 163 |

*(Full top-3 breakdown per category available in the notebook/queries.)*

### 9. Do frequent buyers subscribe more?
| Subscribed | Repeat Buyers (>5 purchases) |
|---|---|
| No | 2,518 |
| Yes | 958 |

Somewhat counterintuitively, the majority of repeat buyers are **not** subscribers — suggesting the subscription program isn't currently capturing the customers most likely to benefit from it.

### 10. Revenue by age group
| Age Group | Revenue |
|---|---|
| Young Adult | $62,143 |
| Middle-aged | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |

Revenue is fairly evenly distributed across age groups, with Young Adults contributing marginally more.

## Part 3 — Dashboard (Power BI)

All of the above was brought together into an interactive Power BI dashboard, with filters for subscription status, gender, category, and shipping type. Key headline metrics on the dashboard:

- **3.9K** customers
- **$59.76** average purchase amount
- **3.75** average review rating
- Revenue and sales breakdowns by category and age group
- Subscription split shown at **27% subscribed / 73% not subscribed**

## Key Takeaways & Recommendations

- **Grow the subscriber base** — since subscribers aren't yet the majority of repeat buyers, there's clear room to convert loyal non-subscribers into subscribers with targeted incentives.
- **Invest in loyalty programs** — with 3,116 customers already "Loyal," retention-focused perks could further lock in this segment and nudge "Returning" customers up a tier.
- **Rethink discount-heavy products** — items like hats, sneakers, and coats sell largely on discounts; worth testing whether margin can be protected without hurting volume.
- **Lean into top-rated products** — gloves, sandals, and boots have the strongest ratings and are natural candidates to feature in marketing.
- **Target by demographics and shipping preference** — with revenue fairly even across age groups, marketing spend could be directed toward the highest-value segments (Young Adults, Express-shipping users) for better ROI.

---

*Built with Python (pandas), PostgreSQL, and Power BI.*
