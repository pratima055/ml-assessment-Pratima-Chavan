# Business Case Analysis
## Promotion Effectiveness at a Fashion Retail Chain
---
## B1 : Problem Formulation

### B1(a) Understanding the ML problem.

A fashion retailer operates 50 stores across urban, semi-urban, and rural locations.
In this case,the company wants to decide which promotion works best for each store every month.
So the main thing we want to predict is :

**Target Variable:**
-Number of Items sold per store per month.

Instead on focusing on Revenue, we are focusing on how many products actually get sold.
---
**Input Features(What we can use to predict)**

1.** Store Details**
    - Size
    - Location Type (Urban,Semi-urban,Rural)
    - Footfall
2. ** Promotion Type**
    - Discount
    - BOGO
3. ** Time Related**
    - Month
    - Festivals
    - Weekends
4. ** Competition**
    - Number of nearby stores
5. ** Customer Mix (If Available)**
    - Type of Customers visiting a store.
    - (based on factors like Age,Income and Buying behaviour)
---

### Type of Problem

-This is regression problem because we are predicting a number(Items Sold)
- Also,since we already have past data (Input+ Sales),it's a**supervised learning Problem **

### B1(b) Why Items Sold is Better than Revenue.

At first, revenue sounds like a good metric,but it can actually confuse the model.
for example:
- A heavy discount may increase sales but reduce revenue.
- Expensive products may increase revenue but not volume

** Items sold is better because:**
- It directly reflects demand
- It shows actual promotion effectiveness

** Key Idea: **
The target variable should match the business goal. 
Here, the goal is to increase **Sales Volume**, not just revenue.
---
### B1(c) Alternate Modelling Strategy.

** Using one single model for all 50 stores may not work well because:**
- Urban stores behave differently than rural stores.
- Customer preferences vary a lot.
** A better approach would be:** 
- Group stores(for example,Urban vs rural) and build seperate models for each group.
- Or use a model that can capture these differences.
**This approach improves accuracy because customer behaviour and response to promotions vary by location** 
---

## B2 : Data & EDA Strategy

### B2(a) Data Preparation

**Data comes from:**
- Transactions
- Store details
- Promotions
- Calendar

These tables are joined using:
- 'store_id'
- 'date'
- 'promotion_id'

After joining, we will not keep raw transaction-level data. Instead, we aggregate it to a higher level.

**Final Dataset:**
- One row = one store per month

### Figure 1: Data Preparation Pipeline  
![Data Pipeline](C:\Users\pratima\OneDrive\Desktop\ml-assessment-pratima-chavan\part_b\Data Pipeline.png)

**Aggregations**
- Total items sold (target)
- Total transactions
- Average basket size
- Festival count
- Weekend count
- Promotion used
---

### B2(b) Exploratory Data Analysis

**I would perform :**
1.**Pramotions vs Sales comparison**
    - To understand which promotions perform better.
2.**Monthly trend analysis**
    - To identify seasonality and trends
3.**Correlation between features**
    - To check relationship between variables
4. **Store-level comparision**
    - To see differences across stores.
5. **Distribution of sales**
    - To see if the data is uneven or has extreme values.

**This helps in**
- Feature selection 
- Model choice
---

### B2(c) Handling Imbalance

Since around 80% of transactions occurred without any promotion, the Model may ignore the impact of promotion. 

**Solution:**
- Add promotion flag feature
- Use weighting to give importance to promotion data
- Consider two-step modeling approach
---

## B3 : Model Evaluation and Deployment

### (a) Train-Test Split

Use a **time-based split**:
-Train → older data
-Test → recent data

Random split is not suitable because it mixes past and future data,which can lead to incorrect results.

**Metrics**
-MAE → average error
-RMSE → penalizes large errors
-R² → overall model performance

---

### (b) Explaining Model Output

Different months may have different results due to seasonality.
Example:
-December → high demand → loyalty offers work better
-March → low deamnd → discounts work better

These differences can be explain using feature importance  to business team in simple terms:customer behaviour changes across months,so the best promotion also changes.


---

### (c) Deployment Process Steps

Steps:
1. Train and save models
2. Each month:
    - Prepare new data
    - Apply the same preprocessing
    - Run predictions
3. Select the best promotion for each store

Monitor model performance regularly and retrained if performance drops.

### Figure 2: Data Preparation Pipeline  
![Model Flow](C:\Users\pratima\OneDrive\Desktop\ml-assessment-pratima-chavan\part_b\Model Flow.png)

---














