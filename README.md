# Data Generation using Modelling & Simulation for Machine Learning  
## Multi-Criteria Model Selection using TOPSIS


## Abstract


This project focuses on generating synthetic data using a physics-based simulation environment and applying multiple machine learning models to predict system performance. Instead of selecting the best model using a single evaluation metric, a Multi-Criteria Decision Making (MCDM) technique - **TOPSIS (Technique for Order Preference by Similarity to Ideal Solution)** - is used to scientifically rank the models.

The project integrates:

- Simulation
- Synthetic data generation
- Machine learning regression models
- Multi-criteria decision analysis



## 1. Problem Statement

Collecting large-scale real-world data can be expensive or impractical. Simulation-based modelling allows us to generate synthetic datasets under controlled conditions.

However, selecting the best machine learning model based on a single metric (like R²) may lead to biased conclusions.

This project aims to:

1. Generate 1000 simulation samples.
2. Train multiple ML regression models.
3. Evaluate them using multiple performance metrics.
4. Use TOPSIS to rank and select the best model.



## 2. Simulation Tool

We used the **CartPole-v1** environment from Gymnasium.

### Why CartPole?

- Physics-based dynamic system
- Controlled and reproducible environment
- Adjustable initial parameters
- Produces measurable reward output
- Suitable for regression modelling



## 3. Methodology

### Step 1: Simulation Data Generation

The CartPole system includes four state parameters:

| Parameter | Description |
|-----------|------------|
| Cart Position | Horizontal position of cart |
| Cart Velocity | Speed of cart |
| Pole Angle | Angle from vertical |
| Pole Angular Velocity | Angular velocity |

### Parameter Ranges Used

- Cart Position: [-2.4, 2.4]
- Cart Velocity: [-2, 2]
- Pole Angle: [-0.2, 0.2]
- Pole Velocity: [-2, 2]

For each simulation:

1. Random initial parameters are generated.
2. The simulation runs using random actions.
3. Total reward (number of steps before failure) is recorded.

This process is repeated **1000 times** to generate the dataset.

Final Dataset Structure:

| cart_pos | cart_vel | pole_angle | pole_vel | reward |
|----------|----------|------------|----------|--------|

The reward is used as the target variable.



### Step 2: Machine Learning Models

The following 8 regression models were trained:

1. Linear Regression
2. Ridge Regression
3. Lasso Regression
4. Decision Tree
5. Random Forest
6. Gradient Boosting
7. XGBoost
8. K-Nearest Neighbors (KNN)

Dataset split:

- 80% Training
- 20% Testing



### Step 3: Evaluation Metrics

Each model was evaluated using five metrics:

| Metric | Type | Description |
|--------|------|------------|
| MSE | Cost | Mean Squared Error |
| MAE | Cost | Mean Absolute Error |
| RMSE | Cost | Root Mean Squared Error |
| R² | Benefit | Coefficient of Determination |
| Training Time | Cost | Computational efficiency |

Why multiple metrics?

- MSE penalizes large errors.
- MAE gives average error magnitude.
- RMSE is interpretable in original units.
- R² measures goodness of fit.
- Training time measures computational cost.



## 4. TOPSIS for Model Ranking

Instead of selecting a model based only on R², we applied **TOPSIS**.

### Why TOPSIS?

TOPSIS ranks alternatives based on:

- Distance from ideal best solution
- Distance from ideal worst solution

It evaluates all criteria simultaneously.



### TOPSIS Steps

1. Normalize the decision matrix  
2. Multiply by weights  
3. Determine ideal best and ideal worst  
4. Compute distance from ideal best and worst  
5. Calculate closeness coefficient  
6. Rank models  



### Criteria Weights Used

| Metric | Weight | Impact |
|--------|--------|--------|
| MSE | 0.20 | Minimize |
| MAE | 0.15 | Minimize |
| RMSE | 0.20 | Minimize |
| R² | 0.35 | Maximize |
| Training Time | 0.10 | Minimize |

R² was given the highest weight because predictive accuracy is the most important factor.



## 5. Results

### Model Evaluation Table

| Model | MSE | MAE | RMSE | R² | Train Time (s) |
|-------|-----|-----|------|----|----------------|
| Linear Regression | 100.778977 | 7.503935 | 10.038873 | -0.039950 | 0.025927 |
| Ridge | 100.771239 | 7.503699 | 10.038488 | -0.039870 | 0.006169 |
| Lasso | 98.190654 | 7.426094 | 9.909120 | -0.013241 | 0.001850 |
| Decision Tree | 120.155000 | 6.205000 | 10.961524 | -0.239894 | 0.008353 |
| Random Forest | 70.946067 | 5.211850 | 8.422949 | 0.267899 | 0.490055 |
| Gradient Boosting | 76.683949 | 5.706155 | 8.756937 | 0.208689 | 0.232694 |
| XGBoost | 85.340440 | 5.920842 | 9.237989 | 0.119362 | 0.183441 |
| KNN | 91.181400 | 6.731000 | 9.548895 | 0.059088 | 0.003185 |



### TOPSIS Ranking Table

| Rank | Model | TOPSIS Score |
|------|-------|--------------|
| 1 | Gradient Boosting | 0.853068 |
| 2 | Random Forest | 0.826663 |
| 3 | XGBoost | 0.703798 |
| 4 | KNN | 0.602480 |
| 5 | Lasso | 0.470304 |
| 6 | Ridge | 0.422884 |
| 7 | Linear Regression | 0.420562 |
| 8 | Decision Tree | 0.172641 |

**Best Model: Gradient Boosting** (TOPSIS Score: 0.853068)

The model with the highest TOPSIS score is selected as the optimal model.



## 6. Result Graph

The bar graph shows the TOPSIS score of each model.

Interpretation:

- Higher score → Closer to ideal solution
- Ensemble models (Gradient Boosting, Random Forest, XGBoost) significantly outperform linear models
- Tree-based methods capture non-linear simulation dynamics effectively
- Despite Random Forest having the best R² (0.2679), Gradient Boosting ranks first due to its balanced performance across all criteria



## 7. Discussion

Observations:

- Tree-based ensemble methods outperform linear models across all metrics.
- The simulation environment exhibits non-linear behavior, explaining why linear models (Linear Regression, Ridge, Lasso) achieve near-zero or negative R² scores.
- Gradient Boosting achieves the best TOPSIS score by balancing error metrics, predictive accuracy, and computational efficiency.
- Random Forest achieves the highest R² (0.2679) but ranks second due to longer training time (0.49s).
- Decision Tree performs worst overall, suffering from overfitting with the highest MSE (120.16) and lowest R² (-0.24).
- KNN, despite its simplicity, ranks 4th overall, benefiting greatly from its low training time.

Using TOPSIS ensures balanced decision-making across all evaluation criteria rather than optimizing for a single metric.



## 8. Conclusion

This project demonstrates:

- Synthetic data generation using simulation
- Application of multiple ML regression models
- Multi-criteria evaluation
- Scientific model selection using TOPSIS

The best model selected using TOPSIS — **Gradient Boosting** — provides an optimal balance between:

- Accuracy (R²: 0.2087)
- Error minimization (MSE: 76.68, RMSE: 8.76, MAE: 5.71)
- Computational efficiency (Training Time: 0.23s)

This approach ensures robust and unbiased model selection.



## 9. Project Structure

```
CartPole-Simulation-ML/
│
├── CartPole_Simulation.ipynb
├── simulation_data.csv
├── model_ranking_topsis.csv
├── README.md
```



## 10. Future Improvements

- Hyperparameter tuning
- Cross-validation
- Entropy-based automatic weight calculation
- Neural network comparison
- Sensitivity analysis of weights



## 11. How to Run

1. Open the notebook in Google Colab.
2. Install required libraries.
3. Run all cells.
4. Results and rankings will be generated automatically.
5. CSV files (`simulation_data.csv` and `model_ranking_topsis.csv`) will be downloaded automatically.



## Final Statement

This project integrates Simulation + Machine Learning + Multi-Criteria Decision Making to provide a comprehensive framework for data-driven model evaluation.
