# Data Documentation

## 1. Dataset Name

**Plant Growth Data Classification:**  

---

## 2. Data Source

**Organization / Website:Kaggle**  

**Dataset URL:https://www.kaggle.com/datasets/gorororororo23/plant-growth-data-classification?resource=download**  

---

## 3. Why I Chose This Dataset

This dataset is useful for my project, as it has all the factors that I need. It perfectally suits my projects needs, as it has factors that may impact plant growth, and a metric for the plant growth. 

---

## 4. Dataset Overview

| Item | Description |
|---|---|
| Number of rows | 193 |
| Number of columns |7 |
| File format | CSV |
| Target variable | Growth Milestone|
| Main feature types | Categorial |

---

## 5. What Does One Row Represent?

Each row represents one plant thats data has been recorded. 
---

## 6. Important Variables

Describe the most important columns.

| Variable | Meaning | Type | Example |
|---|---|---|---|
| Growth milestone | Descriptions or markers indicating stages or significant events in the growth process of the plants. | Numerical | 1 |
| Soil type | Type of soil used | Categorial | sandy |
| Fertilizer | Type of fertilizer used | Categorical | None |
| Sunlight Hours | Amount of sunlight a plant recieved | Numerical | 7.3 |

---

## 7. Target Variable

Complete this section if your project predicts something.

**Target Variable: Growth Milestone**  

**What does it represent?**

It represents whether or not a plant or not has hit a stage or significant event in the growth process of the plant, and how many.

**Possible target values:**

- 0
- 1
- 2

---

## 8. Data Quality

### Missing Values

Are there missing values?
No

---

### Duplicate Rows

Are there duplicate records?

Has not been checked

### Unusual or Incorrect Values

Did you find possible errors or unusual values?

**Notes: No**

---

## 9. Data Cleaning

Describe what you changed.
None was changed

--- 

## 10. Feature Preparation

Describe any changes made before analysis or machine learning.

Examples:

- Converted categories into numbers
- Created new features
- Normalized numerical values
- Removed unnecessary columns

**Changes Made:**

1.  
2.  
3.  

---

## 11. Train/Test Split

Complete this section if using machine learning.

**Training Data:** _____ %

**Testing Data:** _____ %

**Random Seed:**  

Example:

```text
Training: 80%
Testing: 20%
random_state = 42
```

---

## 12. Possible Data Limitations

Every dataset has limitations.

Think about:

- Is the dataset small?
- Does it represent only certain populations?
- Could the data contain bias?
- Were some values self-reported?
- Are important variables missing?
- Can the results be generalized to everyone?

**Limitations:**

1.  
2.  
3.  

---

## 13. Responsible Use of the Data

Consider privacy, fairness, and responsible AI.

**Does the dataset contain personal information?**

- [ ] Yes
- [ ] No
- [ ] Unsure

**Could the dataset contain bias?**

- [ ] Yes
- [ ] No
- [ ] Unsure

**Responsible-use notes:**

Write 2–4 sentences.

---

## 14. Data Files in This Project

| File | Purpose |
|---|---|
| `raw_data.csv` | Original dataset |
| `cleaned_data.csv` | Cleaned dataset |
| `data_analysis.ipynb` | Data exploration and analysis |

Modify these names to match your project.

---

## 15. Reproducibility

Someone reviewing this project should be able to understand:

- Where the data came from
- What each important variable means
- What cleaning was performed
- What features were changed or created
- What limitations exist
- How the final dataset was produced

**Code used to prepare the data is located in:**

```text
Enter file or notebook name here
```

---

## 16. References

List the dataset source and any documentation you used.

1. Dataset:
2. Dataset documentation:
3. Other references:
