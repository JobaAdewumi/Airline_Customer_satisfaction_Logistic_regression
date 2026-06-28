# Airline Passenger Satisfaction Analysis

## 1. Dataset Overview
This dataset contains survey results from over 120,000 airline passengers. It includes customer profiles (Age, Customer Type), trip details (Class, Flight Distance), and ratings for various touchpoints like 'Inflight entertainment', 'Seat comfort', and 'Online support'.

## 2. Modeling Approach
- **Preprocessing:** 
    - Handled missing values via row deletion.
    - Encoded categorical variables ('Customer Type', 'Type of Travel', 'Class') using one-hot encoding.
    - Scaled features using `StandardScaler` to ensure numerical stability and model convergence.
- **Algorithm:** Logistic Regression with `max_iter=1000` to ensure the optimization solver reaches a global minimum.
- **Training:** Split the data into 70% training and 30% testing sets.

## 3. Final Performance Metrics
- **Overall Accuracy:** 83%
- **Classification Performance:**
    - **Dissatisfied:** Precision: 0.75 | Recall: 0.65
    - **Satisfied:** Precision: 0.74 | Recall: 0.82

### Confusion Matrix
| | Predicted Dissatisfied | Predicted Satisfied |
| :--- | :---: | :---: |
| **Actual Dissatisfied** | 11,359 | 6,197 |
| **Actual Satisfied** | 3,776 | 17,515 |

## 4. Key Insights
- **Inflight Entertainment** is the strongest predictor of passenger satisfaction.
- **Economy Class** and **Inconvenient Departure Times** are the strongest negative drivers of the passenger experience.
