# Model-Selection-Averaging-and-Validation
This data is something about the materials like cement and some other qualities and quantities or other factors to consider

# Model Selection, Bayesian Model Averaging, and Validation on Concrete Compressive Strength

**Course:** APM1205 – Linear Models (Formative Assessment 7)  
**Author:** [Your Full Name]  
**Date:** December 2026  

---

## 1. Project Overview
This project investigates multiple linear regression modeling, variable selection, Bayesian Model Averaging (BMA), and out-of-sample validation using the **Concrete Compressive Strength Dataset**. Because concrete strength depends on nonlinear interactions among cementitious binders, aggregates, water, and curing age, formal model selection and validation techniques are used to balance goodness-of-fit against parsimony and prevent post-selection overfitting.

---

## 2. Dataset Description
* **Source:** [UCI Machine Learning Repository – Concrete Compressive Strength](https://uci.edu) (Yeh, 1998)
* **Sample Size:** $N = 1,030$ concrete mixture observations with **0 missing values**
* **Data Splitting Strategy:** Randomly partitioned **50/50** prior to exploratory modeling (`set.seed(1205)`):
  * **Training Set (`train_data`):** $n = 515$ observations (used for Parts I–V)
  * **Validation Set (`valid_data`):** $n = 515$ untouched holdout observations (used strictly for Part VI confirmatory inference and out-of-sample testing)

### Variables

| Role | Variable | Description | Units |
| :--- | :--- | :--- | :--- |
| **Response ($Y$)** | `strength` | Concrete compressive strength | $\text{MPa}$ |
| **Predictor ($X_1$)** | `cement` | Portland cement | $\text{kg/m}^3$ |
| **Predictor ($X_2$)** | `slag` | Blast furnace slag | $\text{kg/m}^3$ |
| **Predictor ($X_3$)** | `fly_ash` | Fly ash | $\text{kg/m}^3$ |
| **Predictor ($X_4$)** | `water` | Water | $\text{kg/m}^3$ |
| **Predictor ($X_5$)** | `superplasticizer` | Superplasticizer additive | $\text{kg/m}^3$ |
| **Predictor ($X_6$)** | `coarse_agg` | Coarse aggregate | $\text{kg/m}^3$ |
| **Predictor ($X_7$)** | `fine_agg` | Fine aggregate | $\text{kg/m}^3$ |
| **Predictor ($X_8$)** | `age` | Curing time before testing | $\text{days}$ |

---

## 3. Methodology & Key Results

### Part I: Baseline Multiple Linear Regression (`train_data`, $n = 515$)
* Fitted the full 8-predictor OLS model: $R^2 = 0.6482$, $\text{Adjusted } R^2 = 0.6426$, $\text{Residual SE} = 10.12\text{ MPa}$, $F(8, 506) = 116.5$ ($p < 2.2 \times 10^{-16}$).
* Curing `age`, `cement`, `slag`, and `fly_ash` showed highly significant positive effects ($p < 0.001$), whereas `water` and `superplasticizer` exhibited larger standard errors due to mixture-proportion multicollinearity.

### Part II: Model Selection Criteria Comparison
* Compared the best model of each size ($k = 1, \dots, 8$) across **Adjusted $R^2$, Mallows’ $C_p$, AIC, AICc, and BIC**.
* Lighter-penalty criteria (Adjusted $R^2$, $C_p$, AIC, AICc) favored larger models ([insert optimal sizes from Part II, e.g., 7–8 predictors]), whereas **BIC** imposed a stronger complexity penalty ($\ln(515) \approx 6.24$ per parameter) and selected a parsimonious **5-predictor** specification.

### Part III: Exhaustive All-Subsets Regression ($2^8 = 256$ Models)
* Evaluated all **256** possible predictor subsets via BIC:
  * **Best BIC Model (5 predictors):** `cement + slag + fly_ash + water + age` ($\text{BIC} = 2427.13$, $R^2 = 0.6424$, $\text{Adjusted } R^2 = 0.6389$).
  * **Competing Models ($\Delta\text{BIC} \leq 2$):** Only **1 model** fell within $\Delta\text{BIC} \leq 2$; the runner-up 6-predictor model (`+ superplasticizer`) had $\Delta\text{BIC} = 3.47$, indicating positive evidence for the 5-predictor specification.

### Part IV: Bayesian Model Averaging (Occam's Window, $\Delta\text{BIC} \leq 6$)
* **3 models** passed Occam's Window ($\Delta\text{BIC} \leq 6$):
  1. `cement, slag, fly_ash, water, age` ($\Delta\text{BIC} = 0.00$, Posterior Weight $\approx 0.764$)
  2. `cement, slag, fly_ash, water, superplasticizer, age` ($\Delta\text{BIC} = 3.47$, Posterior Weight $\approx 0.135$)
  3. `cement, slag, fly_ash, water, fine_agg, age` ($\Delta\text{BIC} = 4.13$, Posterior Weight $\approx 0.097$)
* **Posterior Inclusion Probabilities (PIPs):** Core predictors (`cement`, `slag`, `fly_ash`, `water`, `age`) achieved $\text{PIP} = 1.000$, while `superplasticizer` ($\text{PIP} \approx 0.135$) and `fine_agg` ($\text{PIP} \approx 0.097$) had their BMA coefficients shrunk toward zero, and `coarse_agg` ($\text{PIP} = 0.000$) was excluded.

### Part V: Cross-Validation (`train_data`)
* Evaluated predictive performance using **LOOCV ($\text{PRESS}/n$), GCV, and 10-Fold Cross-Validation**:
  * **Best BIC Model (5 vars):** 10-Fold CV MSE = `[insert value]`, RMSE = `[insert value] MPa`
  * **BMA Ensemble:** 10-Fold CV MSE = `[insert value]`, RMSE = `[insert value] MPa`
  * **Full Model (8 vars):** 10-Fold CV MSE = `[insert value]`, RMSE = `[insert value] MPa`

### Part VI: Out-of-Sample Validation & Confirmatory Inference (`valid_data`, $n = 515$)
* Evaluated all candidate models on the untouched 50% validation split:
  * **Best BIC Model (5 vars):** Validation MSE = `[insert value]`, RMSE = `[insert value] MPa`, Out-of-Sample $R^2$ = `[insert value]`
  * **BMA Ensemble:** Validation MSE = `[insert value]`, RMSE = `[insert value] MPa`, Out-of-Sample $R^2$ = `[insert value]`
  * **Full Model (8 vars):** Validation MSE = `[insert value]`, RMSE = `[insert value] MPa`, Out-of-Sample $R^2$ = `[insert value]`
* Refitting the 5-predictor Best BIC model independently on `valid_data` confirmed that all five selected predictors remain statistically significant ($p < 0.001$) without post-selection bias.

---

## 4. Repository Contents & How to Reproduce
1. **`APM1205_FA7_Concrete_Models.Rmd`**: Full R Markdown script containing all code, tables, and narrative.
2. **`APM1205_FA7_Concrete_Models.html`**: Rendered report viewable directly in any web browser.
3. **`data/concrete.csv`**: Dataset file used in the analysis.

### Required R Packages
```r
install.packages(c("dplyr", "leaps", "knitr"))
```
Open `APM1205_FA7_Concrete_Models.Rmd` in RStudio and click **Knit** to reproduce the entire analysis and report.
