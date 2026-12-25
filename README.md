![Ayush Debnath — Data science and machine learning in Guwahati, India. A shooting star crosses a sky above hills drawn with moving contour lines.](./horizon.gif)

<p align="center">
  <a href="#selected-work">Selected work</a> &nbsp; / &nbsp;
  <a href="#toolkit">Toolkit</a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/ayush-debnath-4aa804353/">LinkedIn ↗</a> &nbsp; / &nbsp;
  <a href="mailto:debnathayush48@gmail.com">Email ↗</a>
</p>

## নমস্কার, I’m Ayush.

I grew up in Guwahati, studied computer science in the hills of Bhimtal, and somehow ended up teaching a language model Kumaoni. Bengali is my first language. You’ll find both languages in my projects here.

I work on **data science and machine learning**. At IIT Roorkee, I cleaned up 10,000+ environmental records and built dashboards for the research team. These days, I’m trying to beat a surprisingly stubborn forecasting model called *“whatever sold last week.”*

## Selected work

### 01 &nbsp; [RetailPulse AI ↗](https://github.com/Ayush-Debnath/retailpulse-ai)

**What will each store sell over the next 28 days?** I’m building a demand forecasting pipeline around the M5 retail dataset. The first challenge is working out when yesterday’s sales are a useful guide to tomorrow’s demand.

<details>
<summary>How I’m testing the forecasts</summary>

I’ve built checks for the incoming sales data and established historical baselines. Next I’ll move the forecast date forward through the dataset, giving each model only the history it would have had on that date. A seasonal baseline gives every more complex model a score to beat.

</details>

### 02 &nbsp; [Kumaoni & Bengali NLP ↗](https://github.com/Ayush-Debnath/kumaonibengaliLLM)

**How far can a small multilingual model get with limited Kumaoni text?** I fine-tuned mT5-small and built a chat interface to try out translation and question answering.

<details>
<summary>Inside the two training stages</summary>

I started with raw Kumaoni text so the model could learn recurring vocabulary and sentence patterns. Then I switched to paired prompts and responses, including Kumaoni questions and translations into Hindi and English.

</details>

### 03 &nbsp; [Credit risk scorecard ↗](https://github.com/Ayush-Debnath/CreditRiskScorecardDefaultPrediction)

**Can a model rank loans by default risk?** I compared three approaches across **2.6 million loan records**. The best model achieved **0.71 ROC-AUC** and a **0.30 KS statistic**.

<details>
<summary>From SQL to an individual prediction</summary>

I built reusable SQL features in DuckDB, then benchmarked logistic regression, random forest and XGBoost. I connected a FastAPI endpoint to a Streamlit app so I could inspect predictions one loan at a time.

</details>

## Toolkit

![Data engineering — Python, SQL, PySpark, DuckDB, PostgreSQL. Machine learning — XGBoost, PyTorch, scikit-learn, MLflow. Language and retrieval — Transformers, Qdrant, LangChain, spaCy. Deployment — FastAPI, Docker, GitHub Actions, Pytest.](./toolkit.png)

<details>
<summary>What’s with the shooting star?</summary>

A college junior gave me a copy of <em>Your Name</em>. It sat unwatched for months. Then one night I finally pressed play, and now there’s a shooting star on my GitHub profile.

</details>

---

**Open to entry-level roles in data science, analytics and data engineering.**  
Guwahati, India · Open to remote work · [debnathayush48@gmail.com](mailto:debnathayush48@gmail.com)
