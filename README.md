# 🚦 Traffic Safety Analytics — Databricks Lakehouse + Power BI

## 📌 Overview

Road accidents are not random — they follow patterns based on **location, time, weather, and visibility conditions**.

This project builds an end-to-end **modern data engineering & analytics pipeline** that transforms raw accident and weather data into actionable safety insights using:

* Databricks Lakehouse (Medallion Architecture)
* Multi-source data ingestion
* Feature engineering
* Gold analytical tables
* Interactive Power BI dashboard

The final dashboard helps identify **where, when, and why accidents become severe**, enabling proactive safety decisions for smart transportation systems.

---

## 🎯 Project Goal

To convert raw traffic accident & environmental data into **risk intelligence** that can support:

* Smart city planning
* Driver assistance systems (ADAS)
* Safety awareness campaigns
* Predictive accident prevention models

---

## 🏗️ Architecture — Medallion Lakehouse

The project follows the **Bronze → Silver → Gold architecture** used in real production data platforms.

### 🥉 Bronze Layer — Raw Ingestion

Raw accident dataset imported into Databricks without transformation.

Purpose:

* Preserve original data
* Enable reproducibility
* Source of truth

---

### 🥈 Silver Layer — Clean & Structured

Data cleaning and feature engineering performed:

* Fixed column names & data types
* Removed null & inconsistent records
* Extracted time features (hour, day, month)
* Created weather & night indicators
* Standardized severity metrics

This layer converts messy data → analytics-ready dataset.

---

### 🥇 Gold Layer — Business Insights Tables

Aggregated tables designed specifically for analytics:

| Table               | Purpose                         |
| ------------------- | ------------------------------- |
| `gold_hotspots`     | Identify dangerous locations    |
| `gold_time_risk`    | Identify risky hours & days     |
| `gold_weather_risk` | Understand environmental impact |

These tables power the dashboard directly.

---

## 📊 Dashboard — Traffic Safety Insights

An interactive Power BI dashboard built on Gold tables.

### What the Dashboard Answers

✔ Where do accidents occur most frequently?
✔ When are accidents most severe?
✔ Does weather increase accident risk?
✔ Are night conditions more dangerous?

---

## 📈 Key Visualizations

### 🗺️ Accident Hotspots Map

Shows cities & states with the highest accident frequency and severity.

> Helps authorities prioritize road safety measures.

---

### 🕒 Severity by Hour of Day

Reveals peak danger hours for drivers.

> Enables safer travel planning and alerts in smart navigation systems.

---

### 📅 Time Risk Matrix

Displays accident patterns across hours and days of week.

> Identifies rush hour & late-night risk zones.

---

### 🌧️ Weather & Night Risk Analysis

Compares accident severity across:

* Day vs Night
* Good vs Bad Weather

> Demonstrates how environmental conditions affect driving safety.

---

## 🧠 Insights Discovered

* Night driving significantly increases accident severity
* Certain hours consistently show peak risk periods
* Weather conditions strongly correlate with severe accidents
* A small number of locations contribute disproportionately to accidents

This proves accidents are **predictable patterns, not random events**.

---

## 🚀 Tech Stack

| Tool           | Purpose                              |
| -------------- | ------------------------------------ |
| Databricks     | Data engineering & lakehouse storage |
| Delta Tables   | Scalable analytics storage           |
| PySpark        | Data transformation                  |
| SQL            | Aggregations & analytics queries     |
| Power BI       | Visualization & storytelling         |
| Kaggle Dataset | Multi-source real-world data         |

---

## 🔄 Data Pipeline Flow

Raw CSV → Databricks Bronze → Clean Silver → Aggregated Gold → Power BI Dashboard

This mirrors a real enterprise analytics workflow.

---

## 📖 Storytelling — What This Project Demonstrates

This project is not just visualization — it simulates a real industry data workflow:

1. **Data Engineer Perspective**

   * Build scalable lakehouse pipeline
   * Clean multi-source data
   * Create analytical models

2. **Data Analyst Perspective**

   * Extract patterns from behavior
   * Identify risk factors
   * Create decision-ready dashboards

3. **Business Perspective**

   * Prevent accidents proactively
   * Improve transportation safety
   * Enable smart mobility systems

---

## 💡 Real-World Applications

* Advanced Driver Assistance Systems (ADAS)
* Smart traffic monitoring
* Insurance risk scoring
* Urban planning optimization
* Accident prevention AI models

---

## 🧩 Final Narrative

This project transforms raw traffic data into a **road safety intelligence system**.

Instead of reacting to accidents, organizations can:

**Predict → Prevent → Protect**

The dashboard shows that with the right data pipeline,
**data engineering + analytics can directly impact human safety.**

---

## ⭐ Why This Project Matters

* Demonstrates real industry architecture
* Combines engineering + analytics + storytelling
* Shows practical AI-ready feature creation
* Solves a real societal problem

---
Screenshots of Dashboard:
![1](https://github.com/user-attachments/assets/deac9744-ce40-4679-95ce-5803a28d5356)
![2](https://github.com/user-attachments/assets/f2cbd06d-7f52-4e38-9364-6c1e86085c71)
![3](https://github.com/user-attachments/assets/e5f70006-9401-444f-9154-acc86342cd68)
![4](https://github.com/user-attachments/assets/57c1eeac-c337-4d85-861d-0a7e1cde3a40)
