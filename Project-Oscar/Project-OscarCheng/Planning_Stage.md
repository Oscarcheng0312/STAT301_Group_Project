Logistic Regression Case Study

This is an individual assignment! Every student needs to write and submit their own assignment independently.

However, you are part of a group, and at the end of the term you will submit a group report. We encourage you to talk and discuss your ideas with other group members. It will be insightful for the group if you explore the data from different angles. At this stage, there is no need to reach agreement.

The goal of the individual assignments is to help ensure that all group members are well prepared and able to contribute effectively and productively to the final report.

We include a rubric to outline the evaluation criteria for the assignment.

Presentation and Submission (15pts)
All parts of the analysis must be performed in R using a reproducible script. Each of you must submit two files in Canvas (Mechanics: 5pts):

The source Jupyter Notebook using R kernel (.ipynb file)
The rendered final document (.html file)
Throughout this mini report, provide brief explanations (1-2 sentences) to justify your answers (Writing: 10pts). In your notebook you need to cover the following: 

(1) Data Description (15 pts)
a) Provide a brief description of the dataset assigned to your group. If only part of the data will be used, a clear and reasonable justification is included. Indicate how the data were collected or explain what you will assume about the data collection process. (Reasoning: 5pts)
b) Write reproducible code to obtain the number of observations and variables. A table with the names and types of the variables. (Code: 5pts)
c) Include the data source and the citation requested by the owner(s). (Correctness: 5pts)
Note: the dataset may contain more variables than you think you need. Do not discard any variable in this stage. 

(2) Question (20pts)
In 2 or 3 sentences:

a) Clearly state the question you want to answer using the provided dataset and concepts learned in the course for Logistic regression. The datasets are rich, so think of a broader question rather than focusing only on the relationship between two variables. Briefly justify why the question is meaningful and explain why it can be addressed with the available data. Explain whether your question focuses on prediction, inference, or both. (Reasoning: 10pts)
b) Indicate which variable you will use as the binary response variable to answer the question. Which covariates do you anticipate will be the most important in the analysis? (Reasoning: 5pts)
Note: You can create new variables (including a binary response) from the data as long as you explain why this is needed. 
c) Explain the role that other variables in the dataset may play (e.g., controlling for demographic characteristics). (Reasoning: 5pts)
IMPORTANT: If you have been assigned a response variable, your question should focus on modeling that response variable using other variables in the dataset.

(3) Exploratory Data Analysis and Visualization (45 pts)
In this part, you will write a reproducible code to:

a) Load the dataset into your Jupyter notebook. The code should be fully reproducible, so it cannot read the dataset from a local folder on your computer. (Mechanics: 5pts)
b) Clean and wrangle your data into a tidy format. (Code: 5pts)
c) How many missing values are there for each variable in the dataset? Are there any variables with a large proportion of missing data (e.g., more than 20%)? (Code: 5pts, Reasoning: 5pts)
d) Is there evidence of class imbalance in any categorical variable in the dataset (e.g., one category makes up a large majority of the observations)? (Code: 5pts, Reasoning: 5pts)
e) Propose one visualization that you consider relevant to address your question or to explore the data. (Code: 5pts, Viz: 5pts, Reasoning: 5pts)
your plot should involve at least 3 variables from your dataset (e.g., consider using facets, points' sizes, colors, transparencies).
propose a high-quality, creative plot 
explain why you consider this plot relevant to address your question or to explore the data
IMPORTANT: Visualizations based primarily on pairs() or ggpairs() will not earn full marks. Instead, challenge yourself to create a more informative visualization that is clearly connected to your question and analysis. 


## My Group's data https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis

About Dataset
Context
Problem Statement

Customer Personality Analysis is a detailed analysis of a company’s ideal customers. It helps a business to better understand its customers and makes it easier for them to modify products according to the specific needs, behaviors and concerns of different types of customers.

Customer personality analysis helps a business to modify its product based on its target customers from different types of customer segments. For example, instead of spending money to market a new product to every customer in the company’s database, a company can analyze which customer segment is most likely to buy the product and then market the product only on that particular segment.

Content
Attributes

People

ID: Customer's unique identifier
Year_Birth: Customer's birth year
Education: Customer's education level
Marital_Status: Customer's marital status
Income: Customer's yearly household income
Kidhome: Number of children in customer's household
Teenhome: Number of teenagers in customer's household
Dt_Customer: Date of customer's enrollment with the company
Recency: Number of days since customer's last purchase
Complain: 1 if the customer complained in the last 2 years, 0 otherwise
Products

MntWines: Amount spent on wine in last 2 years
MntFruits: Amount spent on fruits in last 2 years
MntMeatProducts: Amount spent on meat in last 2 years
MntFishProducts: Amount spent on fish in last 2 years
MntSweetProducts: Amount spent on sweets in last 2 years
MntGoldProds: Amount spent on gold in last 2 years
Promotion

NumDealsPurchases: Number of purchases made with a discount
AcceptedCmp1: 1 if customer accepted the offer in the 1st campaign, 0 otherwise
AcceptedCmp2: 1 if customer accepted the offer in the 2nd campaign, 0 otherwise
AcceptedCmp3: 1 if customer accepted the offer in the 3rd campaign, 0 otherwise
AcceptedCmp4: 1 if customer accepted the offer in the 4th campaign, 0 otherwise
AcceptedCmp5: 1 if customer accepted the offer in the 5th campaign, 0 otherwise
Response: 1 if customer accepted the offer in the last campaign, 0 otherwise
Place

NumWebPurchases: Number of purchases made through the company’s website
NumCatalogPurchases: Number of purchases made using a catalogue
NumStorePurchases: Number of purchases made directly in stores
NumWebVisitsMonth: Number of visits to company’s website in the last month
Target
Need to perform clustering to summarize customer segments.

Acknowledgement
The dataset for this project is provided by Dr. Omar Romero-Hernandez.

Solution
You can take help from following link to know more about the approach to solve this problem.
Visit this URL

Inspiration
happy learning….

Hope you like this dataset please don't forget to like this dataset