# Junior Data Analyst – Interview Preparation

**Candidate:** Annie Mumbi  
**Target Role:** Junior Data Analyst  
**Education:** Bachelor of Science in Software Engineering, Kirinyaga University  
**Training:** Power Learn Project (PLP) – Data Analytics

## Part 1: Technical Interview Questions

### 1. What is the difference between INNER JOIN and LEFT JOIN in SQL?

An INNER JOIN returns only records that have matching values in both tables.

A LEFT JOIN returns all records from the left table, including those without a match in the right table. Where there is no match, the right-side columns contain NULL.

For example, when analysing sales data, I would use an INNER JOIN to retrieve customers who have made purchases. I would use a LEFT JOIN when I want to retain all registered customers, including those who have never made a purchase.

### 2. How do you handle missing values in a dataset using Pandas?

First, I inspect the dataset using `isnull().sum()` to identify missing values.

I then investigate why the values are missing and decide on the appropriate treatment. Depending on the situation, I may:

- Remove incomplete rows using `dropna()`.
- Fill numerical missing values using the mean or median with `fillna()`.
- Fill categorical missing values using the mode or an appropriate category.
- Retain missing values if they are meaningful to the analysis.

I avoid filling missing values without understanding the data because this could affect the accuracy of my analysis.

### 3. What is the difference between mean and median?

The mean is the average obtained by adding all values and dividing by the number of observations.

The median is the middle value after arranging the observations in ascending order.

The mean is useful when data is relatively balanced, while the median is often more reliable when a dataset contains extreme values or outliers.

For example, when analysing customer spending, a few customers making very large purchases can increase the mean. The median may provide a better representation of typical customer spending.

### 4. What is GROUP BY in SQL, and why is it useful?

`GROUP BY` groups records that share a common value so aggregate functions can summarise them.

For example:

```sql
SELECT
    product_name,
    SUM(quantity * unit_price) AS total_sales
FROM sales
GROUP BY product_name;
```

This query calculates total sales for each product. It can help a business identify products generating the most revenue and compare product performance.

### 5. What is a p-value in hypothesis testing?

A p-value measures how compatible the observed data is with the null hypothesis, assuming that the null hypothesis is true.

A small p-value, commonly below 0.05 when that significance level has been selected, provides evidence against the null hypothesis.

However, it does not tell us the probability that the null hypothesis is true or whether a result is practically important.

I would interpret a p-value alongside the study design, effect size and business context before making a conclusion.

## Part 2: Behavioural Interview Questions – STAR Method

### 1. Tell me about a time you faced a technical challenge.

**Situation:** During my PLP Data Analytics training, I worked on assignments involving datasets that needed to be inspected, cleaned and analysed before meaningful conclusions could be drawn.

**Task:** I needed to prepare the data correctly and use appropriate analytical techniques to answer the assignment questions.

**Action:** I used Python and Pandas to inspect data, check for missing or inconsistent values and organise the analysis. I broke the work into smaller steps and checked the results before drawing conclusions.

**Result:** I improved my understanding of the data analysis process and gained practical experience applying Python to real datasets.

**Preparation suggestion:** Be ready to mention one actual PLP assignment, such as your rainfall advisory, student performance analysis or Duka sales analysis. Explain one specific problem you encountered and how you resolved it.

### 2. Tell me about a time you demonstrated teamwork or collaboration.

**Situation:** During my learning journey in software engineering and data analytics, I have had opportunities to exchange ideas and learn from other people.

**Task:** I needed to communicate effectively, understand different approaches and make progress with my learning activities.

**Action:** I asked questions when I needed clarification, listened to feedback and shared ideas during learning discussions. I also tried to apply feedback to improve my work.

**Result:** I learned that collaboration involves listening, communicating clearly and being willing to learn from others.

**Preparation suggestion:** Before the interview, choose one genuine example involving a classmate, PLP peer, group assignment or learning discussion. Explain what you contributed and what you learned. Do not claim to have led a team unless you actually did.

## Part 3: Questions I Can Ask the Interviewer

1. What tools and technologies does your data analytics team use most frequently?
2. What would success look like for someone in this junior analyst position during their first three months?
3. What opportunities are available for professional development and mentorship?
4. What types of datasets and business problems would I work with in this role?

## Part 4: Preparing to Discuss My PLP Projects

I should be able to explain these projects clearly:

- **Gikomba Market Stall Analysis:** How I used Python to summarise daily sales, classify trading days and examine stock levels.
- **Rainfall Advisory Analysis:** How I inspected and cleaned rainfall data and used it to develop a planting advisory.
- **Duka Sales and Agent Analysis:** How I used data analysis to investigate branch, product, agent and sales patterns.
- **Student Performance Analysis:** How I explored student performance data and prepared findings for a board-oriented report.
- **PesaPap Fintech Growth Analytics:** How I used SQL to validate data and investigate business questions using queries and analytical techniques.

For each project, I should explain:
1. What problem was I trying to solve?
2. What data did I work with?
3. Which tools did I use?
4. What steps did I take?
5. What did I discover?
6. What recommendation or conclusion did I make?

Only state findings and numerical results that I can verify from my actual project files.

## Final Interview Reminder

- Explain answers in your own words rather than memorising paragraphs.
- Use actual PLP projects as practical examples.
- Do not exaggerate your experience or claim tools you have not used.
- Explain not only what you did, but why you did it.
- If you do not know an answer, explain how you would investigate it.
- Keep answers clear, confident and relevant.
- Support technical explanations with small examples where possible.

**My professional goal:** To grow into a skilled Data Analyst who uses data to support informed business decisions and solve practical problems.