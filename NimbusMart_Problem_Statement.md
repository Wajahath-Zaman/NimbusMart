# Project Brief: NimbusMart Sales Decline Investigation

## The Scenario

You're a freelance/contract Data Analyst. You just received this email:

> **From:** Priya Nair, CEO, NimbusMart
> **Subject:** Need help understanding our sales drop — can you look into this?
>
> Hi,
>
> NimbusMart is a 2-year-old online retailer selling across Electronics, Home & Kitchen,
> Fashion, Beauty, Sports & Outdoors, and Books & Media. We grew steadily through 2024
> and into early 2025 — but starting around Q3 2025, revenue has clearly softened, and
> even our Nov-Dec 2025 holiday season came in below last year's, which has never
> happened before.
>
> We've tried throwing more discounts at the problem, but it doesn't seem to be working —
> margins are getting worse without a real sales recovery. My leadership team has a few
> theories (competitor activity in some regions, slower delivery, ad spend not converting
> like it used to, product quality issues) but no one has actually looked at the data.
>
> Attached is our raw order-level transaction data for the last 2 years (~100,000 orders).
> Can you dig in and tell us:
> 1. What's actually driving the decline — is it fewer customers, fewer orders per
>    customer, lower basket size, or something else?
> 2. Which regions, categories, channels, or marketing sources are underperforming, and
>    is that difference statistically real or just noise?
> 3. Are we losing our best customers, or is this a broad-based problem?
> 4. What would you recommend we do about it — and how big could that fix be?
>
> We need this to go beyond "here's a dashboard" — we want to know the *why* and the
> *so what*.
>
> Thanks,
> Priya

**File:** `nimbusmart_sales_data.csv` (~100,000 order-line rows, Jan 2024 – Dec 2025)

---

## Data Dictionary

| Column | Description |
|---|---|
| `order_id` | Unique order identifier |
| `order_date` | Date of purchase (YYYY-MM-DD) |
| `customer_id` | Unique customer identifier |
| `customer_signup_date` | When the customer first registered |
| `customer_region` | North / South / East / West / Central |
| `customer_gender` | Male / Female / Other |
| `customer_age` | Customer age |
| `marketing_source` | Acquisition channel: Organic Search, Paid Ads, Referral, Email, Social Media |
| `loyalty_tier` | Internal behavioral tier: Low / Medium / High (proxy for purchase frequency propensity) |
| `product_id` | SKU identifier |
| `category` | Electronics, Home & Kitchen, Fashion, Beauty, Sports & Outdoors, Books & Media |
| `subcategory` | Sub-category within the category |
| `unit_price` | Price per unit ($) |
| `quantity` | Units purchased in this order line |
| `discount_pct` | Discount applied (%) |
| `total_amount` | Final amount paid ($), after discount |
| `channel` | Website / Mobile App / Marketplace |
| `payment_method` | Payment method used |
| `delivery_days` | Days taken to deliver |
| `return_flag` | 1 if the order was returned, else 0 |
| `customer_rating` | Post-purchase rating (1–5) |

*(Note: I did not tell you where the problem lives. Some patterns are subtle and some regions/categories/segments are red herrings — that's intentional, and it's exactly what makes this a realistic exercise rather than a lookup exercise.)*

---

## Deliverables Roadmap (mapped to the skills you want to showcase)

### 1. Guesstimate / Scoping (do this FIRST, before touching data)
Before opening the file, write out a one-page guesstimate:
- Ballpark NimbusMart's annual revenue, average order value, and customer base size using only the CEO's email and reasonable assumptions (this is the classic "estimate market/company size" interview drill).
- State your assumptions explicitly, then compare against what the data actually shows once you compute it. This "estimate vs. reality" gap-check is a great section for your write-up.

### 2. SQL (load the CSV into a local database — Postgres/MySQL/SQLite all fine)
Write queries to answer things like:
- Monthly revenue, order count, and AOV trend for 2024 vs 2025 (YoY by month)
- Revenue and order share by region, category, and channel, split pre/post-Q3-2025
- Top 10% of customers by revenue — what % of total revenue do they represent (Pareto check)
- Cohort-style query: of customers who signed up in each month, what % placed a repeat order within 90 days
- Return rate and average rating by category and by delivery_days bucket

### 3. Python (pandas/numpy/scipy/statsmodels/seaborn)
- **EDA**: trend decomposition, seasonality check, region/category/channel breakdowns
- **RFM Segmentation**: compute Recency, Frequency, Monetary per customer, score into segments (Champions, At Risk, Hibernating, etc.), and check whether "At Risk"/"Lost" segments grew disproportionately in H2 2025
- **Hypothesis Testing** — this dataset is built so these actually have real (not fake) answers:
  - H1: Average order value in the decline period (H2 2025) is significantly lower than H1 2025/2024 → two-sample t-test
  - H2: Delivery days differ significantly by region (specifically test West vs. others) → ANOVA or t-test
  - H3: Return rate differs significantly by category → chi-square test of independence
  - H4: Customers acquired via Paid Ads have a significantly different AOV than other channels in the decline period → t-test
  - H5: Discount % increase in H2 2025 did NOT significantly increase order volume proportionally → correlation / regression check (does more discount actually buy more orders, or just erode margin?)
- **Churn framing**: define an "active" customer (ordered in trailing 90 days) and chart active customer count over time

### 4. Excel
- Build a pivot-table-driven summary workbook: Monthly revenue/AOV/order count, Region x Category heatmap, RFM segment counts, Top 20 customers table
- Use this for a "quick exec skim" version vs. the deeper Python/SQL work

### 5. Tableau (or Power BI if you prefer)
Build a 1-page executive dashboard with:
- Revenue trend (2024 vs 2025 overlay by month) with the decline period highlighted
- Region x Category performance grid
- RFM segment distribution and how it's shifted
- Channel/marketing source performance comparison
- Make it filterable by region/category/date range

### 6. The "So What" (this is what makes it a portfolio piece, not a school assignment)
Write a 1-page executive summary (as if emailing Priya back) that:
- States the 2-3 root causes you found, backed by the specific stat test that supports each
- Quantifies the size of each problem in dollars (e.g., "the West region delivery slowdown correlates with a $X drop in repeat orders")
- Gives 3 concrete, prioritized recommendations with expected impact
- Notes what you couldn't conclude from this data alone (be honest about limitations — this is what separates junior from senior analysts)

---

## Why this project works for interviews
It forces you to connect every technical skill to a business answer instead of doing them in isolation — which is the #1 gap between "I know SQL/Python/Tableau" and "I can solve a business problem." When someone asks "walk me through a project," you'll have a real narrative: guesstimate → data validation → root-cause analysis → statistically-backed findings → dollar-quantified recommendation.
