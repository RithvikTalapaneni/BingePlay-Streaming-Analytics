# 🎬 BingePlay – Streaming Analytics
An end-to-end SQL analytics project exploring user engagement, subscription revenue, churn detection, streaming behaviour, and content performance for a fictional Indian OTT platform using MySQL and advanced SQL techniques.

## 📌 Project Overview

BingePlay is a fictional Indian OTT streaming platform analytics project developed as part of The Unlox Academy's Data Analytics & Data Science Minor Project.

The project focuses on analysing streaming platform data using **MySQL and Advanced SQL** to uncover meaningful business insights related to subscription revenue, user engagement, content performance, and customer retention.

The analysis answers 12 real-world business questions using SQL queries and analytical techniques.

## 🎯 Project Objectives

- Analyse monthly recurring subscription revenue.
- Understand user signup trends.
- Evaluate device-wise streaming behaviour.
- Analyse customer ratings and content performance.
- Identify binge-watching patterns.
- Detect users who signed up but never watched content.
- Identify potential subscription downgrade opportunities.
- Analyse subscription upgrades and customer retention.
- Detect cliffhanger comebacks and consecutive-week engagement.
- Identify potential customer churn.

## 🗄️ Database Schema

The project uses five relational database tables:

| Table | Description |
|---|---|
| `users` | User information and signup details |
| `subscriptions` | Subscription plans and payment history |
| `shows` | Streaming content and show details |
| `watch_sessions` | User viewing activity |
| `ratings` | User ratings for shows |

### Dataset Statistics

| Table | Records |
|---|---:|
| Users | 3,000 |
| Subscriptions | 4,497 |
| Shows | 100 |
| Watch Sessions | 100,351 |
| Ratings | 5,000 |

## 🛠️ Technologies Used

- **MySQL** – Database management and querying.
- **SQL** – Data extraction and analysis.
- **Jupyter Notebook** – Organising and presenting analysis.
- **Python** – Supporting data analysis and database connectivity.

## 📊 SQL Concepts Applied

- SELECT, WHERE and ORDER BY
- GROUP BY and aggregate functions
- INNER JOIN and LEFT JOIN
- Subqueries and correlated subqueries
- Common Table Expressions (CTEs)
- Window Functions
- ROW_NUMBER() and LAG()
- Self Joins
- NOT EXISTS and NULL handling
- Date and time functions
- Gaps-and-Islands analysis

## 🔍 Business Questions Explored

The project covers 12 business questions across three difficulty levels.

### Tier 1 – SQL Fundamentals
1. Active Subscription Revenue
2. Monthly Signup Trends
3. Device Analytics
4. Rating Distribution
5. Originals vs Acquired Content

### Tier 2 – Joins & Subqueries
6. Binge Day Detection
7. Users Who Never Watched
8. Overpaying Premium/Family Users
9. Successful Upgrade Cohort
10. Cliffhanger Comeback Analysis

### Tier 3 – Advanced SQL
11. Consecutive-Week Engagement
12. Churn Detection

## 📁 Project Structure

```text
BingePlay-Streaming-Analytics/
│
├── BingePlay_Project_Brief.pdf
├── bingeplay_setup.sql
├── bingeplay_Rithvik.ipynb
└── README.md
```

## ⚙️ How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/BingePlay-Streaming-Analytics.git
```

### Step 2: Set up the database

Open MySQL Workbench and execute:

```sql
SOURCE bingeplay_setup.sql;
```

### Step 3: Verify the database

```sql
USE bingeplay;

SHOW TABLES;
```

### Step 4: Install dependencies

```bash
pip install pandas sqlalchemy pymysql jupyter
```

### Step 5: Open the Jupyter Notebook

```bash
jupyter notebook
```

Open `bingeplay_Rithvik.ipynb`, configure your MySQL connection credentials, and run the notebook.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Writing complex SQL queries to solve business problems.
- Analysing relational databases containing multiple tables.
- Applying advanced SQL concepts to real-world scenarios.
- Identifying customer engagement and churn patterns.
- Converting raw data into meaningful business insights.
- Handling NULL values and avoiding common SQL pitfalls.

## 👨‍💻 Author

**Rithvik**

Data Analytics & Data Science Enthusiast

---

⭐ If you find this project interesting, feel free to explore the repository!
