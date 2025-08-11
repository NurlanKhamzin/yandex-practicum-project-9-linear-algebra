# 🛡️ Client Personal Data Protection
Congratulations! You’ve completed the simulator course. Now it’s time to test your knowledge and tackle a new machine learning task — independently.
Once you finish, submit your work for review: the reviewer will send feedback within 24 hours. After that, you’ll need to revise the project and go through another round of review.
You’ll likely need to refine the case several times based on comments — that’s perfectly normal.
The project is considered complete once the reviewer approves all revisions.

## 📘 Project Description
You need to protect the personal data of clients from the insurance company “Come Hell or High Water”. Develop a method of data transformation that makes it difficult to recover personal information from the dataset. Justify the correctness of your method.
The data must be protected without degrading the performance of machine learning models after transformation. You do not need to select the best model — just ensure the quality remains stable.

## 🛠️ Project Instructions
1. Load and explore the data.
2. Answer the question and justify your decision:

Features are multiplied by an invertible matrix. Will the quality of linear regression change? (You can retrain the model.)

- a. It will change. Provide examples of matrices.

- b. It will not change. Explain how the parameters of linear regression in the original and transformed tasks are related.

3. Propose a data transformation algorithm to solve the task. Justify why the quality of linear regression will remain unchanged.

4. Implement the algorithm using matrix operations.

5. Verify that the quality of linear regression from sklearn does not differ before and after transformation. Use the R² metric.

## 📂 Data Description
The dataset is located in the file /datasets/insurance.csv.

Features:
- Gender
- Age
- Salary of the insured
- Number of family members

Target:
- Number of insurance payouts to the client over the past 5 years

## ✅ How Will My Project Be Evaluated?
We’ve prepared project evaluation criteria that reviewers follow. Before starting, study them carefully.
Reviewers will check:
- Are all steps from the instructions followed?
- Is the matrix multiplication conclusion justified?
- Is the transformation algorithm described and explained?
- Is the algorithm tested on the data?
- Is the project well-structured?
- Is the code clean and organized?

Everything you need is in the cheat sheets and notes from previous topics.

Good luck!
