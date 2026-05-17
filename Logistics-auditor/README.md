# 1. Executive Summary

**Veridi Logistics is not failing nationwide; it is failing a specific corridor of states, and a specific subset of customers is doing the loudest complaining about it.** An audit of 96,470 delivered orders shows that **91.9% arrive on or before the promised date**, with packages arriving on average **~11 days earlier** than estimated. However, the **8.1% that fail are catastrophic**: "Super Late" orders (>5 days late) drag the customer's review score from 4.29 down to **1.78 out of 5**; a near-total collapse in sentiment. The pain is geographically concentrated in the **North and Northeast**, with Alagoas (AL) peaking at **23.9% late**, nearly **5× the national average of ~5.0%**. Late-delivery rate is moderately correlated with poor reviews (Pearson r = 0.27), confirming the CEO's hypothesis but also revealing that logistics explains only ~7% of review variance — the remaining 93% likely sits with product quality, returns handling, and seller communication. 

**Recommendation:** the estimated delivery date model should be regionally calibrated (currently the same buffer is applied nationwide), and intervention should focus on the top 5 states (AL, MA, PI, CE, SE) rather than across-the-board carrier changes.

## 2. Project Links

- **Notebook (Colab):** https://drive.google.com/file/d/1F_gaVeT9zLzm1_AIh7QLxeZwem9dVWF0/view?usp=sharing

- **GitHub Repo:** 
- **Dashboard (Looker Studio):** https://datastudio.google.com/reporting/d36b55bf-f99c-4781-9315-dcf4a1ec77fd

- **Presentation (PDF):** 


# 3. Technical Explanation
## 3.1. Data Cleaning and pre-processing.

## Data Cleaning & Pre-processing

The pipeline goes from 6 raw CSVs to a single analysis-ready master table of **96,470 delivered orders**. Key decisions:

**1. Schema construction.** Orders is the central fact table. Reviews were left-joined on `order_id`, Customers left-joined on `customer_id`. Left joins were used deliberately so no order is dropped just because the customer skipped the review survey.

**2. Type casting.** All five date fields (`order_purchase_timestamp`, `order_approved_at`, `order_delivered_carrier_date`, `order_delivered_customer_date`, `order_estimated_delivery_date`) were parsed to `datetime64[us]` up-front. Arithmetic on string dates is the most common silent-bug source in this dataset.

**3. Review deduplication — the silent killer.** The reviews table contains a 1-to-many relationship to orders (551 orders had multiple reviews). A naive join would have inflated the master table and double-counted late orders. Reviews were sorted by `review_creation_date` descending and `drop_duplicates(subset='order_id', keep='first')` was applied so that **only the most recent review per order** survives. Post-join row count (99,441) matches the original orders count exactly — sanity-checked.

**4. Status filtering.** Of 99,441 orders, 2,963 (3%) had a non-`delivered` status (`shipped`, `canceled`, `unavailable`, `invoiced`, `processing`, `created`, `approved`) and were excluded from delay calculations — you cannot compute a delivery delay for something that was never delivered. A further 8 delivered orders had null `order_delivered_customer_date` (data quality issue) and were dropped. Final analysis cohort: **96,470 rows**.

**5. Feature engineering.**
- `Days_Difference = order_estimated_delivery_date − order_delivered_customer_date` (positive = early, negative = late).
- `Delivery_Status`: classified into **On Time** (>=0), **Late** (-5 to -1), **Super Late** (<-5). The 5-day threshold was used because that's the brief's definition.
- `Is_Late`: binary flag combining Late + Super Late for grouped aggregations.
- `order_month`: monthly period extracted from `order_purchase_timestamp` for the trend analysis.

**6. Bonus — Portuguese to English translation.** `order_items` was joined to `products` on `product_id`, then to `translations` on `product_category_name`. Because each order can contain multiple items (different categories), this join intentionally produces one row per *order-item* pair (110,189 rows vs 96,470 orders). A `fillna()` fallback keeps the Portuguese name when no English translation exists, so no category is silently dropped. Categories with <100 items were filtered out before ranking to avoid noisy small-sample percentages.

**7. Missing review scores.** 646 delivered orders had no review at all. These are kept in the master table (so volume metrics stay accurate) but are naturally excluded from review-score aggregations because pandas `.mean()` ignores NaN.


## 3.2.  Candidate's Choice — Monthly Delivery Trend Analysis

A static snapshot tells you *what* is broken; a trend tells you *whether it's getting worse*. The monthly trend chart plots Late % and Avg Review Score on a dual axis from Oct-2016 to Aug-2018, with months under 50 orders filtered out to remove ramp-up noise. This is the chart that converts "we have a problem" into "we have a problem and here is when it spiked". 

# 4. The folder Structure
```
.
├── README.md                          # This file
├── logistics.ipynb                    # Full analysis notebook
├── logistics.html                     # HTML export of notebook (for GitHub rendering)
├── looker_studio_logistics_export.csv # Cleaned dataset feeding the dashboard
└── .gitignore                         # Excludes raw CSVs from commit
```

**To reproduce:** download the [Olist dataset from Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), place the CSVs in the same folder as `logistics.ipynb`, and run all cells. All paths are relative.


## ================================================

# Project Brief: The "Last Mile" Logistics Auditor

**Client:** Veridi Logistics (Global E-Commerce Aggregator)
**Deliverable:** Public Dashboard, Code Notebook & Insight Presentation


## 1. Business Context

**Veridi Logistics** manages shipping for thousands of online sellers. Recently, the CEO has noticed a spike in negative customer reviews. She has a "gut feeling" that the problem isn't just that packages are late, but that the estimated delivery dates provided to customers are wildly inaccurate (i.e., we are over-promising and under-delivering).

She needs you to audit the delivery data to find the root cause. She specifically wants to know: **"Are we failing specific regions, or is this a nationwide problem?"**

Your job is to build a "Delivery Performance" audit tool that connects the dots between **Logistics Data** (when a package arrived) and **Customer Sentiment** (how they rated the experience).

## 2. The Data

You will use the **Olist E-Commerce Dataset**, a real commercial dataset from a Brazilian marketplace. This is a relational database dump, meaning the data is split across multiple CSV files.

- **Source:** [Kaggle - Olist Brazilian E-Commerce Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Key Files to Use:**
  - `olist_orders_dataset.csv` (The central table)
  - `olist_order_reviews_dataset.csv` (Sentiment)
  - `olist_customers_dataset.csv` (Location)
  - `olist_products_dataset.csv` (Categories)

## 3. Tooling Requirements

You have the flexibility to choose your development environment:

- **Option A (Recommended):** Use a cloud-hosted notebook like **Google Colab**, or **Deepnote**, etc.
- **Option B:** Use a local **Jupyter Notebook** or **VS Code**.
  - _Condition:_ If you choose this, you must ensure your code is reproducible. Do not reference local file paths (e.g., `C:/Downloads/...`). Assume the dataset is in the same folder as your notebook.
- **Dashboarding:** The final output must be a **publicly accessible link** (e.g., Tableau Public, Google Looker Studio, Streamlit Cloud, or PowerBI Web, etc.).

---

## 4. User Stories & Acceptance Criteria

### Story 1: The Schema Builder

**As a** Data Engineer,
**I want** to join the Orders, Reviews, and Customers tables into a single master dataset,
**So that** I can analyze a customer's location and their review score in the same row.

- **Acceptance Criteria:**
  - Load the raw CSVs into your notebook.
  - Perform the correct joins (e.g., join Reviews to Orders on `order_id`, join Customers to Orders on `customer_id`).
  - **Check:** Ensure you don't accidentally duplicate rows (a common error with 1-to-many joins).

### Story 2: The "Real" Delay Calculator

**As a** Logistics Manager,
**I want** to know the difference between the "Estimated Delivery Date" and the "Actual Delivery Date,"
**So that** I can see how often we are lying to customers.

- **Acceptance Criteria:**
  - Create a new calculated column: `Days_Difference` = `order_estimated_delivery_date` - `order_delivered_customer_date`.
  - Classify orders into statuses: "On Time", "Late", and "Super Late" (> 5 days late).
  - Handle missing values: Some orders were never delivered (`order_status` = 'canceled' or 'unavailable'). These should be excluded or flagged separately.

### Story 3: The Geographic Heatmap

**As a** Regional Director,
**I want** to see which specific States (`customer_state`) have the highest percentage of late deliveries,
**So that** I can focus my repair efforts on the worst regions.

- **Acceptance Criteria:**
  - Calculate the % of late orders per State.
  - Visualize this on a map or a bar chart.
  - **Insight:** Identify if "Remote" states (far from the distribution center) are disproportionately affected.

### Story 4: The Sentiment Correlation

**As a** Customer Success Lead,
**I want** to see if late deliveries actually cause bad reviews,
**So that** I can prove to the CEO that logistics is the problem.

- **Acceptance Criteria:**
  - Create a visualization comparing "Delivery Delay (Days)" vs "Average Review Score (1-5)".
  - Show the average review score for "On Time" orders vs. "Late" orders.

---

## 5. Bonus User Story: The "Translation" Challenge

**As a** Global Analyst,
**I want** to see product categories in **English**, not Portuguese,
**So that** I can understand if "Furniture" is harder to ship than "Electronics".

- **Acceptance Criteria:**
  - The `product_category_name` is in Portuguese (e.g., `cama_mesa_banho`).
  - Use the `product_category_name_translation.csv` file included in the dataset (or create your own mapping) to translate these into English for your final dashboard.

---

## 6. The "Candidate's Choice" Challenge

**As a** Creative Problem Solver,
**I want** to include one extra feature or analysis that adds specific business value,
**So that** I can demonstrate my ability to think beyond the basic requirements.

- **Instructions:**
  - Add one more metric, chart, or drill-down.
  - **Requirement:** You must justify _why_ this feature matters to the business in your README.

---

## 7. Submission Guidelines

Please edit this `README.md` file in your forked repository to include the following three sections at the top:

### A. The Executive Summary

- A 3-5 sentence summary of your findings.

### B. Project Links

- **Link to Notebook:** (e.g., Google Colab, etc.). _Ensure sharing permissions are set to "Anyone with the link can view"._
- **Link to Dashboard:** (e.g., Tableau Public, etc.).
- **Link to Presentation:** A link to a short slide deck (PDF/PPT) AND (Optional) a 2-minute video walkthrough (YouTube) explaining your results.

### C. Technical Explanation

- Briefly explain how you handled the "Data Cleaning".
- Explain your "Candidate's Choice" addition.

**Important Note on Code Submission:**

- Upload your `.ipynb` notebook file to the repo.
- **Crucial:** Also upload an **HTML or PDF export** of your notebook so we can see your charts even if GitHub fails to render the notebook code.
- Once you are ready, please fill out the [Official Submission Form Here](https://forms.cloud.microsoft/e/CeQN2mCyUr) with your links

---

## 🛑 CRITICAL: Pre-Submission Checklist

**Before you submit your form, you MUST complete this checklist.**

> ⚠️ **WARNING:** If you miss any of these items, your submission will be flagged as "Incomplete" and you will **NOT** be invited to an interview.
>
> **We do not accept "permission error" excuses. Test your links in Incognito Mode.**

### 1. Repository & Code Checks

- [ ] **My GitHub Repo is Public.** (Open the link in a Private/Incognito window to verify).
- [ ] **I have uploaded the `.ipynb` notebook file.**
- [ ] **I have ALSO uploaded an HTML or PDF export** of the notebook.
- [ ] **I have NOT uploaded the massive raw dataset.** (Use `.gitignore` or just don't commit the CSV).
- [ ] **My code uses Relative Paths.**

### 2. Deliverable Checks

- [ ] **My Dashboard link is publicly accessible.** (No login required).
- [ ] **My Presentation link is publicly accessible.** (Permissions set to "Anyone with the link can view").
- [ ] **I have updated this `README.md` file** with my Executive Summary and technical notes.

### 3. Completeness

- [ ] I have completed **User Stories 1-4**.
- [ ] I have completed the **"Candidate's Choice"** challenge and explained it in the README.

**✅ Only when you have checked every box above, proceed to the submission form.**

---
