# hospital-patient-feedback-healthcare-analytics
🏥 A healthcare analytics project analysing 100 patient-care interactions using Excel dashboards, AI-based patient feedback classification, machine learning concepts, and data-driven hospital management.
# 🏥 Hospital Patient Feedback & Healthcare Analytics Dashboard

<p align="center">

  **📊 Turning Hospital Data into Meaningful Healthcare Decisions**

  *A Data-Driven Approach to Patient Experience, Hospital Operations & Machine Learning*

</p>

---

## 🌟 About the Project

This project focuses on analysing hospital patient-care interactions using healthcare data analytics and machine learning concepts.

It uses a structured dataset of **100 patient-care interactions with 29 attributes** to explore patient experience, operational challenges, departmental responsibilities, priority levels and service quality.

The objective is to understand how hospitals can use structured data to identify operational issues, monitor patient feedback and support evidence-based management decisions.

This project demonstrates how healthcare management and digital healthcare can work together to improve hospital operations and patient experience.

## 🎯 Project Objectives

- 📌 Analyse patient feedback and experience signals.
- 🏥 Identify frequently occurring hospital operational issues.
- 📊 Understand departmental responsibilities and workload patterns.
- ⏱️ Examine target Service Level Agreement (SLA) timelines.
- 🚨 Identify high-priority patient-care interactions.
- 🤖 Explore machine learning-based patient feedback classification.
- 📈 Develop an interactive Excel dashboard for management decision-making.

## 📂 Repository Contents

| File | Description |
|---|---|
| `Hospital_100_Patients_ML_Dataset.csv` | Structured dataset containing 100 patient-care interactions and 29 columns. |
| `few shots word file.docx` | Project instructions, dashboard requirements and few-shot patient feedback classification examples. |

## 📊 Dataset Overview

The dataset contains **100 rows and 29 columns**, with each row representing one patient-care interaction in 2026.

**Key dataset information:**

- 👥 Patient records: 100
- 📑 Total attributes: 29
- 🏥 Operational scenarios: 20
- 🏢 Responsible departments: 9
- 📅 Data period: January–December 2026 (records through December 24).
- 🎯 Target variable: `Target_Is_Negative`

### Important Dataset Variables

| Variable | Purpose |
|---|---|
| Patient_ID | Patient record identifier |
| Interaction_Date | Date of interaction |
| Scenario | Type of hospital operational issue |
| Main_Domain | Main healthcare problem category |
| Responsible_Department | Department responsible |
| Priority_Level | High or Medium priority |
| Target_SLA_Minutes | Target response time |
| Shift | Morning, Afternoon or Evening |
| Patient_Experience_Signal | Patient experience classification |
| Target_Is_Negative | Binary classification target (1 = Negative, 0 = Not Negative) |

## 🤖 Machine Learning & Few-Shot Prompting

An important component of this project is understanding how AI can classify patient feedback.

The Word document includes few-shot prompting examples demonstrating how feedback can be categorised into Positive and Negative classes.

**Example:**

> "The nursing staff did not respond to my call on time."

**Expected classification:** Negative

**Reason:** The feedback indicates delayed staff response, suggesting a patient service and responsiveness concern.

This demonstrates how structured prompts can help AI understand classification patterns and apply them to new patient feedback.

## 📈 Excel Dashboard Development

The project brief outlines an interactive Excel dashboard designed to convert raw hospital data into meaningful operational insights.

The proposed Excel workbook contains four sheets:

| Sheet | Purpose |
|---|---|
| 📊 Dashboard | Interactive filters, KPI tiles, charts and scenario table |
| 📋 Summary | Supporting summary tables for visualisations |
| 📁 Data | Complete dataset formatted as an Excel Table |
| 📝 Data Notes | Data-quality findings and explanatory notes |

### Suggested Dashboard Insights

- Patient experience classification
- Department-wise operational issues
- Scenario-wise interaction analysis
- Priority-level distribution
- Shift-wise interaction patterns
- SLA-related operational monitoring

## 🛠️ Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Data analysis and interactive dashboard development |
| Python | Dataset inspection and analysis |
| Pandas | Data handling and preprocessing |
| Machine Learning Concepts | Patient feedback classification |
| Generative AI | Few-shot prompting and structured classification |
| GitHub | Project documentation and version control |

## 💡 Healthcare Management Relevance

This project connects healthcare analytics with practical hospital management.

It demonstrates how healthcare managers can use data to:

- Make informed operational decisions.
- Identify recurring patient-care concerns.
- Monitor service quality and responsiveness.
- Understand departmental performance.
- Support patient-centred healthcare delivery.
- Explore AI-assisted decision-making.

The project is particularly relevant to **Healthcare Operations Management, Digital Healthcare, Healthcare Analytics and Hospital Administration.**

## ⚠️ Data Notes

- The dataset contains 100 records and 29 columns.
- `Target_Is_Negative` uses 1 for Negative and 0 for Not Negative.
- The value `None` in `Sub_Category_2` is a valid text value, not a missing value.
- The dataset includes a `Record_Origin` field identifying the stated origin of records.
- The analysis should be based on the provided dataset without inventing additional patient records or findings.

## 🚀 Learning Outcomes

Through this project, I aim to develop an understanding of:

1. Healthcare data structures and patient-care datasets.
2. Data-driven hospital management.
3. Patient feedback classification using AI.
4. Excel-based healthcare dashboards.
5. Machine learning applications in healthcare.
6. Evidence-based decision-making in hospital operations.

## 👩‍🎓 Project Perspective

This project represents my learning journey as an MBA Healthcare Management student specialising in Digital Healthcare.

My objective is to understand how technology, analytics and artificial intelligence can contribute to better healthcare management and more efficient hospital operations.

---

<p align="center">

  **🏥 Healthcare + 📊 Data Analytics + 🤖 Artificial Intelligence**

  *Making Healthcare Management Smarter Through Data.*

</p>

⭐ If you find this project interesting, feel free to explore the dataset and project documentation!
