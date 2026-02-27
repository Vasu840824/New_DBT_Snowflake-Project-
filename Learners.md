# New_DBT_Snowflake-Project-
New Project For Learners 

Learners:
learner_id INT PRIMARY KEY
learner_name VARCHAR(100) NOT NULL
country VARCHAR(100) NOT NULL

courses:
course_id INT PRIMARY KEY

course_name VARCHAR(100) NOT NULL

billing_currency VARCHAR

enrollments:

enrollment_id INT PRIMARY KEY

learner_id INT NOT NULL

course_id INT NOT NULL

fee FLOAT NOT NULL

currency VARCHAR(10) NOT NULL

enrollment_date DATE NOT NULL

instructors:

instructor_id INT PRIMARY KEY

instructor_name VARCHAR(100) NOT NULL

country VARCHAR(100) NOT NULL

teaching_contracts:

contract_id INT PRIMARY KEY

course_id INT NOT NULL

instructor_id INT NOT NULL

payout_amount FLOAT NOT NULL

currency VARCHAR(10) NOT NULL

contract_date DATE NOT NULL

currency_master:

currency VARCHAR(10) PRIMARY KEY

currency_name VARCHAR(100) NOT NULL

fx_rates:

currency VARCHAR(10)

fx_date DATE

rate_to_usd FLOAT NOT NULL

PRIMARY KEY (currency, fx_date)
we have 7 tables ,needed possible questions with Answers

Great 👍 This is a very good schema for SQL, Data Engineering, Snowflake, and Analytics interview practice.

You have 7 tables:

learners

courses

enrollments

instructors

teaching_contracts

currency_master

fx_rates

Below are 25 strong interview-style questions with answers (basic → advanced → analytical → data engineering style).

🔹 BASIC SQL QUESTIONS
1️⃣ List all learners with their enrolled course names.
SELECT l.learner_id,
       l.learner_name,
       c.course_name
FROM enrollments e
JOIN learners l 
  ON e.learner_id = l.learner_id
JOIN courses c 
  ON e.course_id = c.course_id;
2️⃣ Find total number of enrollments per course.
SELECT c.course_id,
       c.course_name,
       COUNT(e.enrollment_id) AS total_enrollments
FROM courses c
LEFT JOIN enrollments e
  ON c.course_id = e.course_id
GROUP BY c.course_id, c.course_name;
3️⃣ Find total revenue per course (original currency).
SELECT course_id,
       currency,
       SUM(fee) AS total_revenue
FROM enrollments
GROUP BY course_id, currency;
4️⃣ Find instructors teaching more than one course.
SELECT instructor_id,
       COUNT(DISTINCT course_id) AS total_courses
FROM teaching_contracts
GROUP BY instructor_id
HAVING COUNT(DISTINCT course_id) > 1;
5️⃣ List learners who never enrolled in any course.
SELECT l.*
FROM learners l
LEFT JOIN enrollments e
  ON l.learner_id = e.learner_id
WHERE e.enrollment_id IS NULL;
🔹 INTERMEDIATE QUESTIONS
6️⃣ Convert enrollment fees into USD using fx_rates.
SELECT e.enrollment_id,
       e.fee,
       e.currency,
       f.rate_to_usd,
       e.fee * f.rate_to_usd AS fee_in_usd
FROM enrollments e
JOIN fx_rates f
  ON e.currency = f.currency
 AND e.enrollment_date = f.fx_date;
7️⃣ Total revenue per course in USD.
SELECT e.course_id,
       SUM(e.fee * f.rate_to_usd) AS total_revenue_usd
FROM enrollments e
JOIN fx_rates f
  ON e.currency = f.currency
 AND e.enrollment_date = f.fx_date
GROUP BY e.course_id;
8️⃣ Find top 3 highest revenue generating courses (USD).
SELECT course_id,
       SUM(fee * rate_to_usd) AS total_revenue_usd
FROM enrollments e
JOIN fx_rates f
  ON e.currency = f.currency
 AND e.enrollment_date = f.fx_date
GROUP BY course_id
ORDER BY total_revenue_usd DESC
LIMIT 3;
9️⃣ Find instructor payout per course in USD.
SELECT t.course_id,
       SUM(t.payout_amount * f.rate_to_usd) AS payout_usd
FROM teaching_contracts t
JOIN fx_rates f
  ON t.currency = f.currency
 AND t.contract_date = f.fx_date
GROUP BY t.course_id;
🔟 Profit per course (Revenue – Instructor payout in USD)
WITH revenue AS (
    SELECT course_id,
           SUM(fee * rate_to_usd) AS total_revenue
    FROM enrollments e
    JOIN fx_rates f
      ON e.currency = f.currency
     AND e.enrollment_date = f.fx_date
    GROUP BY course_id
),
payout AS (
    SELECT course_id,
           SUM(payout_amount * rate_to_usd) AS total_payout
    FROM teaching_contracts t
    JOIN fx_rates f
      ON t.currency = f.currency
     AND t.contract_date = f.fx_date
    GROUP BY course_id
)
SELECT r.course_id,
       r.total_revenue - COALESCE(p.total_payout,0) AS profit
FROM revenue r
LEFT JOIN payout p
  ON r.course_id = p.course_id;
🔹 ADVANCED SQL QUESTIONS
1️⃣1️⃣ Monthly revenue trend in USD.
SELECT DATE_TRUNC('month', enrollment_date) AS month,
       SUM(fee * rate_to_usd) AS revenue_usd
FROM enrollments e
JOIN fx_rates f
  ON e.currency = f.currency
 AND e.enrollment_date = f.fx_date
GROUP BY month
ORDER BY month;
1️⃣2️⃣ Rank courses by revenue.
SELECT course_id,
       SUM(fee * rate_to_usd) AS revenue_usd,
       RANK() OVER (ORDER BY SUM(fee * rate_to_usd) DESC) AS rank_no
FROM enrollments e
JOIN fx_rates f
  ON e.currency = f.currency
 AND e.enrollment_date = f.fx_date
GROUP BY course_id;
1️⃣3️⃣ Running total revenue per course.
SELECT course_id,
       enrollment_date,
       SUM(fee) OVER (
           PARTITION BY course_id
           ORDER BY enrollment_date
       ) AS running_total
FROM enrollments;
1️⃣4️⃣ Find learners enrolled in multiple countries’ courses.
SELECT learner_id
FROM enrollments e
JOIN courses c
  ON e.course_id = c.course_id
GROUP BY learner_id
HAVING COUNT(DISTINCT c.billing_currency) > 1;
1️⃣5️⃣ Find most profitable instructor.
SELECT instructor_id,
       SUM(payout_amount * rate_to_usd) AS total_payout_usd
FROM teaching_contracts t
JOIN fx_rates f
  ON t.currency = f.currency
 AND t.contract_date = f.fx_date
GROUP BY instructor_id
ORDER BY total_payout_usd DESC
LIMIT 1;

🔹 DATA ENGINEERING STYLE QUESTIONS
1️⃣6️⃣ Design a Star Schema for this model.

Fact Tables:

Fact_Enrollments

Fact_Instructor_Payouts

Dimension Tables:

Dim_Learner

Dim_Course

Dim_Instructor

Dim_Currency

Dim_Date

1️⃣7️⃣ How would you handle missing FX rates?

Answer:

Use last available rate (LAG)

Create daily snapshot table

Maintain SCD Type 2 for fx rates

Use default fallback rate with audit flag

1️⃣8️⃣ How would you optimize enrollments table in Snowflake?

Answer:

Cluster by (course_id, enrollment_date)

Use micro-partition pruning

Use auto-suspend warehouses

Use materialized views for revenue summary

1️⃣9️⃣ How to build incremental DBT model for revenue?

Use:

{{ config(materialized='incremental') }}

SELECT *
FROM enrollments
{% if is_incremental() %}
WHERE enrollment_date > (SELECT MAX(enrollment_date) FROM {{ this }})
{% endif %}
2️⃣0️⃣ Detect duplicate enrollments.
SELECT learner_id,
       course_id,
       enrollment_date,
       COUNT(*)
FROM enrollments
GROUP BY learner_id, course_id, enrollment_date
HAVING COUNT(*) > 1;
🔹 SCENARIO-BASED QUESTIONS
2️⃣1️⃣ What happens if FX rate missing for that day?

Use last available rate:

SELECT e.*,
       LAST_VALUE(rate_to_usd IGNORE NULLS)
       OVER (PARTITION BY currency ORDER BY fx_date)
FROM fx_rates;
2️⃣2️⃣ Find churn rate (learners who enrolled only once).
SELECT COUNT(*) 
FROM (
   SELECT learner_id
   FROM enrollments
   GROUP BY learner_id
   HAVING COUNT(*) = 1
) t;
2️⃣3️⃣ Revenue by learner country (USD)
SELECT l.country,
       SUM(e.fee * f.rate_to_usd) AS revenue_usd
FROM enrollments e
JOIN learners l ON e.learner_id = l.learner_id
JOIN fx_rates f ON e.currency = f.currency
               AND e.enrollment_date = f.fx_date
GROUP BY l.country;
2️⃣4️⃣ Top instructor by revenue contribution.

Join enrollments → teaching_contracts.

2️⃣5️⃣ Build view for dashboard reporting.
CREATE VIEW course_profit_dashboard AS
SELECT c.course_name,
       SUM(e.fee * f.rate_to_usd) AS revenue_usd
FROM courses c
JOIN enrollments e ON c.course_id = e.course_id
JOIN fx_rates f ON e.currency = f.currency
               AND e.enrollment_date = f.fx_date
GROUP BY c.course_name;
🎯 These Questions Cover

✔ Joins
✔ Aggregations
✔ Window functions
✔ Ranking
✔ Currency conversion
✔ Profit analysis
✔ Data modeling
✔ Snowflake optimization
✔ DBT incremental logic
✔ Real interview scenario questions

If you want next level:

🔥 30 Snowflake-specific interview questions from this schema

🔥 20 DBT modeling questions

🔥 Performance tuning questions

🔥 Advanced SQL case study round

🔥 Create mock interview test (45 min assessment)

Tell me your target (Snowflake / Data Engineer / Architect).


Q1: Convert Enrollment Fees to USD Using Closest Prior FX Rate Requirement: For each enrollment, convert fee to USD using the most recent FX rate on or before 
enrollment_date.

Q2: Find Courses Where Instructor Payout Exceeds 70% of Total Revenue Requirement: Flag courses where total instructor payout > 70% of enrollment revenue (USD).
     
Q3: Top 2 RevenueGenerating Courses per Country

Excellent 👍 These are real interview-level analytical SQL questions (window functions + FX logic + business rules).

I’ll give clean production-level answers assuming standard SQL / Snowflake compatibility.

✅ Q1: Convert Enrollment Fees to USD Using Closest Prior FX Rate
🎯 Requirement

For each enrollment, use the most recent FX rate on or before enrollment_date.

✅ Solution (Using Window Function – Recommended Approach)
WITH fx_ranked AS (
    SELECT 
        e.enrollment_id,
        e.fee,
        e.currency,
        e.enrollment_date,
        f.rate_to_usd,
        ROW_NUMBER() OVER (
            PARTITION BY e.enrollment_id
            ORDER BY f.fx_date DESC
        ) AS rn
    FROM enrollments e
    JOIN fx_rates f
        ON e.currency = f.currency
       AND f.fx_date <= e.enrollment_date
)
SELECT 
    enrollment_id,
    fee,
    currency,
    enrollment_date,
    rate_to_usd,
    fee * rate_to_usd AS fee_usd
FROM fx_ranked
WHERE rn = 1;
🔎 Why This Works

Filters FX records where fx_date <= enrollment_date

Orders by fx_date DESC

Picks the most recent rate

Works in Snowflake, SQL Server, Postgres

✅ Q2: Courses Where Instructor Payout > 70% of Revenue (USD)
🎯 Requirement

Flag courses where:

Total Instructor Payout (USD) > 70% of Enrollment Revenue (USD)
✅ Step 1: Revenue in USD
WITH revenue AS (
    SELECT 
        e.course_id,
        SUM(e.fee * f.rate_to_usd) AS total_revenue_usd
    FROM enrollments e
    JOIN fx_rates f
      ON e.currency = f.currency
     AND f.fx_date <= e.enrollment_date
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY e.enrollment_id
        ORDER BY f.fx_date DESC
    ) = 1
    GROUP BY e.course_id
),
✅ Step 2: Instructor Payout in USD
payout AS (
    SELECT 
        t.course_id,
        SUM(t.payout_amount * f.rate_to_usd) AS total_payout_usd
    FROM teaching_contracts t
    JOIN fx_rates f
      ON t.currency = f.currency
     AND f.fx_date <= t.contract_date
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY t.contract_id
        ORDER BY f.fx_date DESC
    ) = 1
    GROUP BY t.course_id
)
✅ Final Result
SELECT 
    r.course_id,
    r.total_revenue_usd,
    p.total_payout_usd,
    (p.total_payout_usd / r.total_revenue_usd) * 100 AS payout_percentage
FROM revenue r
JOIN payout p 
  ON r.course_id = p.course_id
WHERE p.total_payout_usd > 0.7 * r.total_revenue_usd;
🔥 Interview Insight

This tests:

CTEs

Window functions

FX logic

Business ratio calculation

Financial KPI evaluation

✅ Q3: Top 2 Revenue-Generating Courses per Country
🎯 Requirement

Return top 2 courses per learner country based on revenue (USD).

✅ Step 1: Calculate Revenue per Course per Country
WITH revenue_country AS (
    SELECT 
        l.country,
        e.course_id,
        SUM(e.fee * f.rate_to_usd) AS revenue_usd
    FROM enrollments e
    JOIN learners l 
        ON e.learner_id = l.learner_id
    JOIN fx_rates f
        ON e.currency = f.currency
       AND f.fx_date <= e.enrollment_date
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY e.enrollment_id
        ORDER BY f.fx_date DESC
    ) = 1
    GROUP BY l.country, e.course_id
)
✅ Step 2: Rank Within Country
SELECT *
FROM (
    SELECT 
        country,
        course_id,
        revenue_usd,
        RANK() OVER (
            PARTITION BY country
            ORDER BY revenue_usd DESC
        ) AS rank_no
    FROM revenue_country
) ranked
WHERE rank_no <= 2;

Difficulty Level
Question	Level
Q1	Advanced SQL
Q2	Senior Data Engineer
Q3	Senior + Analytics

If you'd like, I can now:

🔥 Convert these into Snowflake-optimized versions

🔥 Provide DBT models for these

🔥 Give 10 more case-study style questions

🔥 Simulate a live SQL interview round

🔥 Create performance-tuned versions

Tell me your target role:
Snowflake Developer / Senior Data Engineer / Architect 🚀

Convert these into Snowflake-optimized versions

🔥 Provide DBT models for these

🔥 Give 10 more case-study style questions

🔥 Simulate a live SQL interview round

🔥 Create performance-tuned versions
looking for all please provide 

Excellent Srinivas 🔥
Now we’re moving into Senior / Architect-level Snowflake + DBT mastery.

I’ll give you everything structured clearly:

1️⃣ Snowflake-Optimized SQL Versions
2️⃣ Production-ready DBT Models
3️⃣ 10 Case-Study Interview Questions
4️⃣ Live SQL Interview Simulation
5️⃣ Performance-Tuned Architect-Level Version

✅ PART 1 — Snowflake Optimized Versions

We will use:

QUALIFY

Window functions

Micro-partition friendly logic

Avoid correlated subqueries

Minimal scans

🔹 Q1 Snowflake Optimized

Convert Enrollment Fees Using Closest Prior FX

🚀 Snowflake Version (Using QUALIFY)
SELECT 
    e.enrollment_id,
    e.course_id,
    e.learner_id,
    e.fee,
    e.currency,
    e.enrollment_date,
    f.rate_to_usd,
    e.fee * f.rate_to_usd AS fee_usd
FROM enrollments e
JOIN fx_rates f
    ON e.currency = f.currency
   AND f.fx_date <= e.enrollment_date
QUALIFY ROW_NUMBER() OVER (
    PARTITION BY e.enrollment_id
    ORDER BY f.fx_date DESC
) = 1;
Why Snowflake Optimized?

QUALIFY avoids subquery

Window function prunes partitions

Better micro-partition pruning if clustered by (currency, fx_date)

🔹 Q2 Snowflake Optimized

Instructor payout > 70% of revenue

WITH revenue AS (
    SELECT 
        e.course_id,
        SUM(e.fee * f.rate_to_usd) AS total_revenue_usd
    FROM enrollments e
    JOIN fx_rates f
      ON e.currency = f.currency
     AND f.fx_date <= e.enrollment_date
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY e.enrollment_id
        ORDER BY f.fx_date DESC
    ) = 1
    GROUP BY e.course_id
),

payout AS (
    SELECT 
        t.course_id,
        SUM(t.payout_amount * f.rate_to_usd) AS total_payout_usd
    FROM teaching_contracts t
    JOIN fx_rates f
      ON t.currency = f.currency
     AND f.fx_date <= t.contract_date
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY t.contract_id
        ORDER BY f.fx_date DESC
    ) = 1
    GROUP BY t.course_id
)

SELECT 
    r.course_id,
    r.total_revenue_usd,
    p.total_payout_usd,
    ROUND(p.total_payout_usd / r.total_revenue_usd, 2) AS payout_ratio
FROM revenue r
JOIN payout p
  ON r.course_id = p.course_id
WHERE p.total_payout_usd > 0.7 * r.total_revenue_usd;
🔹 Q3 Snowflake Optimized

Top 2 Courses per Country

WITH revenue_country AS (
    SELECT 
        l.country,
        e.course_id,
        SUM(e.fee * f.rate_to_usd) AS revenue_usd
    FROM enrollments e
    JOIN learners l 
        ON e.learner_id = l.learner_id
    JOIN fx_rates f
        ON e.currency = f.currency
       AND f.fx_date <= e.enrollment_date
    QUALIFY ROW_NUMBER() OVER (
        PARTITION BY e.enrollment_id
        ORDER BY f.fx_date DESC
    ) = 1
    GROUP BY l.country, e.course_id
)

SELECT *
FROM revenue_country
QUALIFY RANK() OVER (
    PARTITION BY country
    ORDER BY revenue_usd DESC
) <= 2;
✅ PART 2 — DBT Production Models

We build layered models:

stg_fx_rates
stg_enrollments
int_enrollments_usd
fct_course_profit
mart_top_courses_country
🔹 Model 1: stg_fx_rates.sql
{{ config(materialized='view') }}

SELECT
    currency,
    fx_date,
    rate_to_usd
FROM {{ source('raw', 'fx_rates') }}
🔹 Model 2: int_enrollments_usd.sql
{{ config(materialized='incremental') }}

WITH fx_ranked AS (

    SELECT 
        e.*,
        f.rate_to_usd,
        ROW_NUMBER() OVER (
            PARTITION BY e.enrollment_id
            ORDER BY f.fx_date DESC
        ) AS rn
    FROM {{ source('raw','enrollments') }} e
    JOIN {{ ref('stg_fx_rates') }} f
      ON e.currency = f.currency
     AND f.fx_date <= e.enrollment_date
)

SELECT *
FROM fx_ranked
WHERE rn = 1

{% if is_incremental() %}
AND enrollment_date > (SELECT MAX(enrollment_date) FROM {{ this }})
{% endif %}
🔹 Model 3: fct_course_profit.sql
{{ config(materialized='table') }}

WITH revenue AS (
    SELECT 
        course_id,
        SUM(fee * rate_to_usd) AS total_revenue_usd
    FROM {{ ref('int_enrollments_usd') }}
    GROUP BY course_id
),

payout AS (
    SELECT 
        course_id,
        SUM(payout_amount * rate_to_usd) AS total_payout_usd
    FROM {{ ref('int_contracts_usd') }}
    GROUP BY course_id
)

SELECT 
    r.course_id,
    r.total_revenue_usd,
    p.total_payout_usd,
    r.total_revenue_usd - p.total_payout_usd AS profit_usd
FROM revenue r
LEFT JOIN payout p
    ON r.course_id = p.course_id


    
