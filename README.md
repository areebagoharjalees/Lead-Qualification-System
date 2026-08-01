# Lead Qualification System

A simple **Lead Qualification System** developed in Python using the **Pandas** library. The project evaluates potential leads based on their budget, urgency, and decision-making authority. It calculates qualification scores, classifies leads as hot, warm, or cold, filters high-priority leads, and generates a lead qualification report.

## Project Overview

The Lead Qualification System stores lead information in a Pandas DataFrame and uses a scoring model to determine which leads should be prioritized for contact.

The system considers three main factors:

* **Budget**
* **Urgency**
* **Decision Maker Status**

Each factor receives a score, and the scores are combined to calculate the lead's total qualification score.

The system supports:

* Adding new leads
* Calculating budget scores
* Calculating urgency scores
* Calculating decision-maker scores
* Calculating total lead scores
* Classifying leads
* Displaying lead classifications
* Filtering hot leads
* Generating a lead qualification report
* Identifying the best lead to contact first

## Technologies Used

* **Python**
* **Pandas**
* **Jupyter Notebook** / Python environment

## Project Structure

```text id="b5z3j4"
Lead-Qualification-System/
│
├── lead_qualification.py
└── README.md
```

If developed in Jupyter Notebook:

```text id="x7c6q1"
Lead-Qualification-System/
│
├── Lead_Qualification_System.ipynb
└── README.md
```

## Installation

### 1. Install Python

Make sure Python is installed on your computer.

Check the installed version:

```bash id="2b4x6e"
python --version
```

### 2. Install Pandas

Install Pandas using pip:

```bash id="m6e7kn"
pip install pandas
```

## How to Run

If the project is saved as a Python file:

```bash id="0e9vcz"
python lead_qualification.py
```

If using Jupyter Notebook, open the notebook and execute the cells sequentially.

## Initial Lead Data

The system starts with five leads:

| Name         | Company    | Budget | Urgency    | Service                | Decision Maker | Score | Classification |
| ------------ | ---------- | -----: | ---------- | ---------------------- | -------------- | ----: | -------------- |
| Areeba Gohar | Galvan AI  |  2,000 | Immediate  | AI Intern              | Yes            |   100 | High           |
| Ahmed Ali    | LearnoBots |  1,500 | This Month | Social Media Marketing | No             |    30 | Medium         |
| Emaan Fatima | TIN        |    500 | Later      | Video Editor           | Yes            |    75 | Low            |
| Ali Khan     | AirBlue    |  6,500 | Immediate  | HR Intern              | Yes            |    20 | High           |
| Syeda Zainab | NDMA       |    250 | This Month | Website Development    | No             |    55 | Medium         |

A new lead can also be added through the `add_lead()` function.

## Lead Scoring Model

The system calculates a new qualification score based on three factors:

```text id="1n2x0m"
Total Score = Budget Score + Urgency Score + Decision Maker Score
```

Each factor contributes a maximum of **30 points**, giving a maximum possible total score of **90**.

---

## 1. Budget Score

The `budget_score()` function assigns points according to the lead's budget.

```python id="09o1yg"
def budget_score(bscore):
    if bscore > 3000:
        return 30
    elif 1000 <= bscore <= 3000:
        return 20
    else:
        return 10
```

### Budget Scoring Criteria

|             Budget | Score |
| -----------------: | ----: |
| Greater than 3,000 |    30 |
|      1,000 – 3,000 |    20 |
|        Below 1,000 |    10 |

The `calculate_budget_score()` function applies this scoring system to all leads:

```python id="7jv3nc"
def calculate_budget_score(df):
    df['Budget Score'] = df['Budget'].apply(budget_score)
    return df
```

---

## 2. Urgency Score

The `urgency_score()` function assigns points based on how soon the lead needs the service.

```python id="6cvvkr"
def urgency_score(uscore):
    if uscore == 'Immediate':
        return 30
    elif uscore == 'This Month':
        return 20
    else:
        return 10
```

### Urgency Scoring Criteria

| Urgency    | Score |
| ---------- | ----: |
| Immediate  |    30 |
| This Month |    20 |
| Later      |    10 |

The `calculate_urgency_score()` function applies the scoring system:

```python id="u7l4s2"
def calculate_urgency_score(df):
    df['Urgency Score'] = df['Urgency'].apply(urgency_score)
    return df
```

---

## 3. Decision Maker Score

The `decision_maker()` function assigns points based on whether the lead is a decision maker.

```python id="f8l5f3"
def decision_maker(dmaker):
    if dmaker == 'Yes':
        return 30
    else:
        return 10
```

### Decision Maker Scoring Criteria

| Decision Maker | Score |
| -------------- | ----: |
| Yes            |    30 |
| No             |    10 |

The `calculate_decision_maker_score()` function applies the scoring system:

```python id="7m2vza"
def calculate_decision_maker_score(df):
    df['DM Score'] = df['Decision Maker'].apply(decision_maker)
    return df
```

---

## 4. Calculate Total Score

The `calculate_total_score()` function combines the three individual scores.

```python id="8c5k1x"
def calculate_total_score(df):
    df['Total Score'] = (
        df['Budget Score'] +
        df['Urgency Score'] +
        df['DM Score']
    )
    return df
```

### Example

For a lead with:

```text id="v3t8c1"
Budget Score = 20
Urgency Score = 30
DM Score = 30
```

The total score is:

```text id="p3s9xk"
20 + 30 + 30 = 80
```

---

## 5. Lead Classification

The system classifies leads according to their total score.

```python id="w4z8my"
def classify(tscore):
    if tscore >= 70:
        return 'Hot Lead'
    elif 40 <= tscore <= 69:
        return 'Warm Lead'
    else:
        return 'Cold Lead'
```

### Classification Criteria

| Total Score | Classification |
| ----------: | -------------- |
| 70 or above | Hot Lead       |
|     40 – 69 | Warm Lead      |
|    Below 40 | Cold Lead      |

The `classify_lead()` function applies the classification to all leads:

```python id="1q3y4z"
def classify_lead(df):
    df['Leads'] = df['Total Score'].apply(classify)
    return df
```

## Lead Qualification Results

After calculating the scoring components, each lead receives a qualification score.

The scoring system provides a structured way to prioritize leads based on their potential value and readiness.

The resulting DataFrame contains additional columns:

```text id="8f1q2k"
Budget Score
Urgency Score
DM Score
Total Score
Leads
```

## Display Leads

The `display_leads()` function displays the lead classifications.

```python id="5g9t4r"
def display_leads(df):
    return df['Leads']
```

This allows users to quickly see which leads are classified as Hot, Warm, or Cold.

## Filter Hot Leads

The `filter_hot_leads()` function filters the DataFrame to show only leads classified as **Hot Lead**.

```python id="3z7w8p"
def filter_hot_leads(df):
    filt = df['Leads'] == 'Hot Lead'
    return df[filt]
```

Hot leads are considered the highest-priority leads because their total qualification score is at least 70.

## Lead Qualification Report

The `lead_report()` function generates a final summary report.

The report includes:

* Total number of leads
* Number of hot leads
* Number of warm leads
* Number of cold leads
* Average lead score
* Best lead to contact first

```python id="6n8c2j"
def lead_report(df):
    print('------------FINAL REPORT------------')
    
    total_leads = len(df['Leads'])
    print('Total Leads: ', total_leads)
    
    no_of_hot_leads = (df['Leads'] == 'Hot Lead').sum()
    print('Number of Hot Leads are: ', no_of_hot_leads)
    
    no_of_warm_leads = (df['Leads'] == 'Warm Lead').sum()
    print('Number of Warm Leads are: ', no_of_warm_leads)
    
    no_of_cold_leads = (df['Leads'] == 'Cold Lead').sum()
    print('Number of Cold Leads are: ', no_of_cold_leads)
    
    average_lead_score = df['Total Score'].mean()
    print('Average Lead Score is: ', average_lead_score)
    
    best_lead = df.loc[df['Total Score'].idxmax()]
    print('The Best Lead to Contact First is: ')
    print(best_lead)
```

## Lead Report Metrics

### Total Leads

The total number of leads is calculated using:

```python id="x0h4j9"
len(df['Leads'])
```

### Hot Leads

The number of hot leads is calculated using:

```python id="j7x2k5"
(df['Leads'] == 'Hot Lead').sum()
```

### Warm Leads

The number of warm leads is calculated using:

```python id="t5f3n8"
(df['Leads'] == 'Warm Lead').sum()
```

### Cold Leads

The number of cold leads is calculated using:

```python id="v9k6p1"
(df['Leads'] == 'Cold Lead').sum()
```

### Average Lead Score

The average qualification score is calculated using:

```python id="c3m7z2"
df['Total Score'].mean()
```

### Best Lead

The lead with the highest total score is identified using:

```python id="r8n2w5"
df.loc[df['Total Score'].idxmax()]
```

This allows the business to determine which lead should be contacted first.

## Key Concepts Demonstrated

This project demonstrates several important Python and Pandas concepts:

* Creating dictionaries
* Creating Pandas DataFrames
* Adding records to DataFrames
* Using functions
* Applying custom functions using `apply()`
* Creating calculated columns
* Conditional statements
* Boolean filtering
* Grouping and analyzing data
* Calculating averages
* Finding maximum values
* Taking user input
* Building a basic lead scoring model
* Creating business-oriented data analysis logic

## Pandas Operations Used

### Applying a Scoring Function

```python id="8h5q3a"
df['Budget Score'] = df['Budget'].apply(budget_score)
```

### Boolean Filtering

```python id="4p6x9v"
df[df['Leads'] == 'Hot Lead']
```

### Calculating an Average

```python id="z2k7m4"
df['Total Score'].mean()
```

### Finding the Highest Score

```python id="6v3n8c"
df['Total Score'].idxmax()
```

### Adding a New Record

```python id="b9w5r1"
df.loc[len(df)] = [...]
```

## Current Limitations

The current implementation is a basic lead qualification system and has several areas that could be improved.

### Manual Classification Input

When adding a new lead, the current `add_lead()` function asks the user to manually enter:

```text
Score
Classification
```

However, these values could instead be calculated automatically from the budget, urgency, and decision-maker information.

### Existing Score and Classification Columns

The initial dataset contains manually entered `Score` and `Classification` columns. The system later creates its own scoring columns and lead classification.

A future version could remove the manually entered values and calculate everything automatically.

### Input Validation

The system does not currently validate:

* Negative budgets
* Invalid urgency values
* Invalid decision-maker values
* Invalid scores
* Empty names or company names

## Future Improvements

The Lead Qualification System can be expanded by adding:

* Automatic score calculation when adding a lead
* Automatic lead classification
* Lead IDs
* Lead status tracking
* Search leads by company or name
* Update lead information
* Delete leads
* More scoring factors
* Custom scoring weights
* Input validation
* CSV/Excel data storage
* Database integration
* Lead conversion tracking
* Follow-up dates
* Sales pipeline management
* Data visualization
* Dashboard development
* Email notifications for hot leads

## Learning Outcome

This project provides practical experience in using **Python and Pandas to solve a business-oriented data analysis problem**.

It demonstrates how raw lead information can be transformed into meaningful qualification scores and classifications using predefined business rules.

The project strengthens understanding of **data manipulation, conditional logic, custom scoring models, DataFrame operations, filtering, aggregation, and business decision-making using data**.

## Author

**Areeba Gohar Jalees**

This project was developed as part of Python and business analytics practice.
