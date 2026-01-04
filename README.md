![Screenshot 2024-09-15 101758](https://github.com/user-attachments/assets/b0b6dfaf-2cff-473d-a3e3-9c01c67e584b)

# Customer Retention Intelligence

In the fiercely competitive telecommunications landscape, retaining your existing user base is paramount. "Customer Churn"—the phenomenon of users migrating to competitors—can severely erode profitability. This project, **Customer Retention Intelligence**, leverages advanced predictive modeling to identify at-risk customers by analyzing their usage patterns, service interactions, and behavioral metrics. By proactively identifying these signals, service providers can implement targeted retention strategies to enhance customer satisfaction and loyalty.

This repository contains the complete analytical toolkit used to predict customer attrition, from raw data processing to the deployment of the prediction engine. It also provides deep insights into the drivers of churn and actionable recommendations for business stakeholders.

---

## Table of Contents
- [Executive Summary](#executive-summary)
- [Mission Objective](#mission-objective)
- [Methodology](#methodology)
- [Analytical Insights](#analytical-insights)
- [Visual Analytics](#visual-analytics)
- [Strategic Findings](#strategic-findings)
- [References](#references)
- [Usage Instructions](#usage-instructions)
- [Running the Intelligence Engine](#running-the-intelligence-engine)
- [Deployment](#deployment)

---

## Executive Summary

Customers today have limitless options for communication services. Their satisfaction is fragile, often hinging on a single support interaction or service disruption. Understanding the nuanced reasons behind a customer's decision to leave is critical for sustainable growth.

The **Customer Retention Intelligence** system analyzes the "Churn Rate"—a vital health metric for any subscription business. By reducing churn, companies avoid the steep costs of acquiring new customers. The insights generated here empower decision-makers to formulate precise interventions, personalize offerings, and build lasting trust.

---

## Mission Objective

Our primary goal is to deploy a high-precision predictive classifier that segments customers based on their likelihood to churn. This leverages a rich dataset of demographic and behavioral attributes.

1. **Strategic Data Overview:**
   Analyzing core attributes including tenure, partnership status, and dependents to understand the customer lifecycle.

2. **Customer Profiling:**
   Deep diving into demographics, billing preferences, and payment habits to construct detailed user personas.

3. **Service Ecosystem Analysis:**
   Evaluating the impact of add-on services like Online Security, Tech Support, and Streaming media on retention.

4. **Financial & Contractual Metrics:**
   Correlating contract duration and paperless billing choices with long-term loyalty.

5. **Retention Analytics Pipeline:**
   A structured approach covering EDA (Exploratory Data Analysis), Feature Engineering, and Model Training to derive actionable conclusions.

6. **Interactive Dashboards:**
   Utilizing Power BI to render complex data into intuitive visual narratives for stakeholders.

---

## Methodology

1. **Data Ingestion & Refining:**
   - Aggregated a holistic dataset of customer interactions and service details.
   - Performed rigorous cleaning to handle missing values and inconsistencies.

2. **Exploratory Intel (EDA):**
   - Uncovered latent patterns and correlations driving attrition.
   - Segmented user bases to identify high-risk cohorts.

3. **Predictive Core:**
   - Trained and optimized machine learning algorithms (Logistic Regression, Random Forest, Gradient Boosting).
   - Selected the best-performing model based on precision and recall to minimize false negatives.

4. **Visual Storytelling:**
   - Deployed interactive Power BI dashboards to track retention metrics in real-time.

---

## Analytical Insights

Discover the hidden factors influencing customer loyalty through our comprehensive analysis.

| Feature                                      | Visualization                                                                                       |
|----------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Categorical Drivers                          | ![Categorical Features](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/ce2e270e-2118-41b5-8207-1fccd2e98982)   |
| Attrition Target                             | ![Churn Target Variable](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/681e2805-d61e-4d56-be55-fa0495a5bfd5)  |
| Demographics Breakdown                       | ![Customer Information](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/234d902f-f514-4d2f-b28a-6d5813c67909)   |
| Distribution Metrics                         | ![Distribution Analysis](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/e72dbd50-9c94-4c44-bf89-1b3baa090a64)   |
| Mean Tenure Analysis                         | ![Mean Tenure](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/0f8feb7e-d723-4061-beb6-62275d6a54b9)         |
| Loyalty vs Tenure                            | ![Screenshot](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/5942dbb4-47c7-467e-a075-14dc47ca7572)          |

---

## Visual Analytics

Explore our interactive Power BI suite designed for executive reporting and tactical planning.

| Executive Overview | Deep Dive Analytics |
|---------------|-------------|
| ![Overview](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/18855f1b-fefe-4317-bede-fb8219d67e9f) | ![detailed_insights](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction/assets/143819712/7c068b03-4cdb-4659-b3e3-c15dc481cd59) |
| High-level view of health metrics, preferences, and revenue risks. | Granular analysis of customer segments and service usage behaviors. |

<p align="center">
  <a href="https://app.powerbi.com/links/t0l3Kk1rqd?ctid=a2e8c89e-7534-4ccf-b1fa-00c12005cb9d&pbi_source=linkShare">
    <img src="https://img.shields.io/badge/Power%20BI-Live%20Dashboard-gold?style=for-the-badge&logo=powerbi" alt="Power BI Dashboard">
  </a>
</p>

*Access the live Power BI dashboard to manipulate data variables and generate custom insights.*

---

## Strategic Findings

- **Risk Segmentation:** identified specific demographic groups with the highest propensity to leave.
- **Service Value:** Tech support and security features are strong retention drivers.
- **Contract Impact:** Short-term contracts significantly correlate with higher turnover.

---

## References

- [Customer Acquisition vs Retention Costs](https://hockeystack.com/blog/average-customer-acquisition-cost-by-industry/)
- [SaaS Metrics Guide](https://www.klipfolio.com/resources/kpi-examples/call-center/subscriber-acquisition-cost)
- [Understanding Churn](https://www.zendesk.com/in/blog/customer-churn-rate/#georedirect)
- [Retention Strategies](https://www.profitwell.com/customer-churn/churn-prevention)

---

## Usage Instructions

### Initialization

1.  **Clone the Repository**

    ```bash
    git clone <your-new-repo-url>
    cd <your-project-directory>
    ```

2.  **Install Dependencies**

    ```bash
    pip install -r requirements.txt
    ```

3.  **Explore the Data**
    - Navigate the `data/` directory to understand the raw input format.

### Running the Intelligence Engine

To launch the predictive web interface:

```bash
python app.py
```

Once running, access the dashboard at:

```
http://127.0.0.1:5000/
```

**Interface Preview:**

| Input Form | Risk Prediction |
|---------|---------|
| ![Image 1](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction-ML-PowerBI/assets/143819712/9666462b-b639-4ba4-8739-ad43b9ae80f5) | ![Image 2](https://github.com/virajbhutada/Telecom-Customer-Churn-Prediction-ML-PowerBI/assets/143819712/25373380-8e11-4b4e-9673-651b0dd90f90) |

- **Input:** Enter customer service metrics and demographic data.
- **Predict:** The system will calculate the retention probability.

---

## Deployment

Deploy this solution to any standard Python hosting environment (Heroku, AWS Elastic Beanstalk, Azure App Service).

1. **Environment Config:** Ensure `requirements.txt` is present.
2. **Deploy:** Push to your production branch or use CLI tools.
3. **Monitor:** Track application performance and prediction accuracy.

### Connect With Me

**[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-blue?logo=linkedin)](https://www.linkedin.com/) [![GitHub](https://img.shields.io/badge/GitHub-Profile-2b3137?logo=github)](https://github.com/)**

