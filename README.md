# 📊 Linear Regression — Gradient Descent vs Normal Equation

📌 **Project Overview**  
This project implements and compares two methods to solve Linear Regression:
- ✅ **Closed-form solution (Normal Equation)**
- 🔁 **Gradient Descent (implemented from scratch)**

Synthetic data is generated using the equation:
\[
y = 3 + 4x + \epsilon \quad \text{where} \quad \epsilon \sim \mathcal{N}(0, 1)
\]

---

🚀 **How to Run the Code**

Follow these steps to run the project:

1️⃣ **Clone the Repository**

git clone https://github.com/varshika66/Gradient-Descent-assignment-
cd linear-regression-assignment

2️⃣ **Install Required Dependencies**

pip install -r requirements.txt


3️⃣ **Run the Script**

python GradientDescent.py


📊 **Results & Analysis**

**Closed-form Solution:**

Directly computes the best-fit line using matrix algebra

Fast and accurate for small datasets

**Gradient Descent:**

Iteratively learns the parameters

Slower but scalable to large datasets

**MSE Loss Curve:**
Shows smooth convergence of Gradient Descent

✍️ **Conclusion:**
With an appropriate learning rate and number of iterations, Gradient Descent converges very closely to the Closed-form solution.
---

📂 **Project Structure**
| File/Folder                         | Description                        |
| ----------------------------------- | ---------------------------------- |
| `linear_regression_gd_vs_normal.py` | Main script that runs both methods |
| `requirements.txt`                  | Required Python packages           |
| `README.md`                         | Project documentation (this file)  |
| `figs/data_fit.png`                 | Raw data with both fitted lines    |
| `figs/loss_curve.png`               | Loss curve for Gradient Descent    |


---

## 🧑‍🎓 Student Information
- **Name:** Varshika Indukuri  
- **Student ID:** 700776627  
- **Course / Section:** CS 5710 
- **Assignment:** Programming Problem — Implement Gradient Descent for Linear Regression  
- **Date:** 09/13/2025  

---


📜 **License**
This project is created for academic purposes and submitted as part of coursework. Unauthorized use, distribution, or modification is prohibited without permission.