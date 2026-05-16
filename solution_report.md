# Part 4: AI Solution Design for a Business Problem

## Task 1: Choose a Business Domain
I have selected the **Telecom** domain for this assignment, based on the provided AI use case reference catalog.

## Task 2: Define the Business Problem
**Problem being solved:** Customer Churn Prediction. Telecom companies lose revenue when customers leave for competitors. We need to predict which customers are likely to cancel their subscriptions so we can retain them.
**Users/Stakeholders:** The Marketing team, Customer Retention team, and Business Executives.
**Current manual/traditional process:** The current process is highly reactive. The retention team only acts when a customer calls to cancel their service or after the subscription has already expired. 
**Limitations of the current process:** By the time the customer calls to cancel, they have usually already made up their mind. It is too late to offer discounts or fix their issues, resulting in lost revenue and high customer acquisition costs to replace them.

## Task 3: Identify the AI Task Type
**AI Task Type:** Classification.
**Why it is suitable:** This problem requires us to categorize customers into two specific groups: those who will churn (leave) and those who will stay. Since the target output is a discrete category (Yes/No or 1/0), a binary classification task is the perfect fit.

## Task 4: Data Requirement Plan
**Type of data needed:** Historical customer data including usage, billing, and support tickets.
**Structured or unstructured:** Mostly Structured data (tables with numbers and categories), though support ticket text could be unstructured.
**Input features:** Monthly data usage, total call minutes, tenure (months with the company), number of support tickets raised, contract type (e.g., month-to-month vs. yearly), and monthly bill amount.
**Target variable/labels:** Churn (1 = Customer left, 0 = Customer stayed).
**Data collection method:** Extracted from the company's internal CRM (Customer Relationship Management) and Billing databases.
**Data quality risks:** Missing values for older customers, outdated billing information, or biased data if certain demographic features are accidentally included.

## Task 5: Model Recommendation
**Recommended Model:** Feed-forward neural network (or a strong machine learning classifier like Gradient Boosting).
**Why it is appropriate:** Feed-forward neural networks are excellent at finding complex, non-linear patterns in structured tabular data. Since our inputs (usage, billing, tickets) are numerical and categorical features, a basic neural network architecture will be highly effective at learning the combination of factors that lead to a customer churning.

## Task 6: Evaluation Plan
**Technical metrics:** - **Recall:** This is the most important metric because we want to catch as many potential churners as possible, even if we accidentally flag a few loyal customers (false positives). 
- **AUC (Area Under the Curve):** To measure the overall ability of the model to distinguish between churning and non-churning customers.
**Business metrics:** Customer retention uplift percentage, Customer Lifetime Value (CLV) saved, and reduced manual processing hours for support.
**Possible failure cases:** False positives (offering expensive retention discounts to customers who were never planning to leave).
**Human review/validation process:** The AI will generate a "Churn Risk Score" for each customer. A human marketing agent will review the high-risk list and decide on the best personalized promotion to offer.

## Task 7: Responsible AI Considerations
**Bias in data:** The model might unfairly target or ignore specific demographics based on their zip codes or billing plans.
**Incorrect predictions:** False negatives mean a customer leaves without us trying to save them. False positives waste marketing budget.
**Privacy concerns:** We are using highly sensitive customer billing and usage data. We must ensure personally identifiable information (PII) like names and raw phone numbers are anonymized.
**Over-reliance on AI:** The marketing team might stop looking for broad reasons why customers leave (like a bad network coverage area) and only rely on the AI's individual discounts.
**Human oversight:** AI should only flag the risk; human managers should approve the budget and strategy for the retention campaigns.

## Task 8: Final Solution Summary
- **Problem:** Telecom company is losing revenue due to reactive customer churn management.
- **Proposed AI solution:** A binary Classification system to predict churn risk scores for existing customers.
- **Required data:** Structured data from CRM including billing, usage statistics, and support ticket history.
- **Model recommendation:** Feed-forward neural network to capture patterns in customer behavior.
- **Expected business impact:** Proactive retention resulting in increased retention uplift, lower customer acquisition costs, and improved customer satisfaction scores.
- **Risks and mitigation plan:** Risks include privacy issues and false positives wasting budget. Mitigation involves anonymizing personal data, prioritizing "Recall" in model training, and requiring human agents to review high-risk customers before issuing high-value discounts.