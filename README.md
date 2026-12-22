# Data Science & Generative AI (IB2AD0): My Notebooks

Notebooks I completed for the Data Science & Generative AI module at Warwick Business School (2026/27). They are based on the course notebooks by the module team (https://github.com/MJMortensonWarwick/IB2AD0_Data_Science_GenerativeAI), with my answers to the exercises and my own extensions added at the end of each one.

I started this module with no Python experience. This repository shows my progress, from basic data handling in pandas to machine learning and transformer models.

## What's in this repository

| Folder | Notebook | What I did |
|---|---|---|
| Assignment_1 | 2.01 Data and Feature Engineering | Built my own DataFrames (exercise) |
| Assignment_2 | 2.02 Joining DataFrames | Compared left, inner, right and outer joins and what data each keeps |
| Assignment_2 | 2.03 Calculated Fields and Subsetting | Created a markup field; filtered orders under £20 |
| Assignment_2 | 2.04 Transforms and Concatenation | Grouped sales by month using the median instead of the mean, and explained the difference |
| Assignment_2 | 2.05 Exploratory Data Analysis | Extension: compared exam scores for students who did and didn't take the test preparation course |
| Assignment_3 | 4.01 Decision Trees | Re-tuned the tree for macro recall (medical setting) and evaluated the trade-off |
| Assignment_3 | 4.02 Logistic Regression | Extension: added a confusion matrix and macro precision/recall/F1 |
| Assignment_4 | 5.01 Random Forest and GBDT | Extension: counted each model's costly mistakes and looked at feature importance |
| Assignment_5 | 6.03 ML in Practice | Extension: tuned the prediction threshold for an imbalanced dataset |
| Assignment_6 | 8.01 Transformers: Backbone and Fine-tuning | Fixed outdated dataset/model names and answered the notebook's questions on frozen vs fine-tuned models |

## Tools used
- Python in Google Colab
- pandas and NumPy (data cleaning and preparation)
- matplotlib and seaborn (charts)
- scikit-learn (linear/logistic regression, decision trees, random forest, gradient boosting, evaluation metrics)
- imbalanced-learn (class imbalance)
- PyTorch and Hugging Face Transformers (BERT)

## How to run the notebooks
- Each notebook has an "Open in Colab" button at the top.
- Some notebooks need data files from the module's my.wbs page (e.g. `credit_data_final.csv` for 5.01, `fake_sales.xlsx` for 2.04, `students.csv` for 2.05). Upload them when the notebook asks.
- 8.01 needs a free Hugging Face token saved in Colab's Secrets as `HF_TOKEN`, and works best with a GPU runtime.

## Use of AI
I used Claude (Anthropic) as a study aid: to explain concepts, help write and debug code, and give feedback and example wording for my explanations, which I adapted. I ran and checked all the code and results myself.

## Author
Kamal Gadirbay, BSc Accounting & Finance, Warwick Business School
