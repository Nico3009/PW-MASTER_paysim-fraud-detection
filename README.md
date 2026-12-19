# PaySim | Fraud detection in mobile payments

**English** · [Italiano](./README.it.md)

**How many payments should a fraud analyst review?** On a test set of 16,000 simulated payments, a Decision Tree flagged 36 transactions and caught 15 of 21 frauds. Random Forest caught the same number in 38 reviews and performed best at ranking payments by risk.

[View the notebook, confusion matrices and ROC curves](./PaySim_Fraud_Detection_NM.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/Nico3009/paysim-fraud-detection/blob/main/PaySim_Fraud_Detection_NM.ipynb) · [PaySim dataset](https://www.kaggle.com/datasets/ealaxi/paysim1)

## Model comparison

Fraud accounted for just 21 payments in the test set. A model that classified every payment as legitimate would achieve **99.87% accuracy** while missing every fraud. I compared how many frauds each model detected and how many legitimate payments it sent for review.

| Model | Frauds caught | False alarms | Precision | Recall | F1 | ROC-AUC |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Decision Tree | 15/21 | 21 | 41.67% | 71.43% | **0.5263** | 0.8565 |
| Random Forest | 15/21 | 23 | 39.47% | 71.43% | 0.5085 | **0.9736** |
| Local Outlier Factor | 14/21 | 1,069 | 1.29% | 66.67% | 0.0254 | 0.8255 |
| Isolation Forest | 3/21 | 809 | 0.37% | 14.29% | 0.0072 | 0.5973 |

## What changes when review capacity is limited?

I tested a stricter cutoff on the Random Forest risk score. The chart shows how the 38 original alerts split between frauds and legitimate payments.

```mermaid
pie showData
    title Random Forest — 38 reviews at the default threshold
    "Frauds caught" : 15
    "False alarms" : 23
```

| Random Forest rule | Reviews | Frauds caught | False alarms | Frauds missed |
| :--- | ---: | ---: | ---: | ---: |
| Default prediction | 38 | 15 | 23 | 6 |
| Risk score ≥ 80/100 | 14 | 12 | 2 | 9 |

The stricter cutoff saved **24 reviews** at the cost of **3 additional missed frauds**. Choosing a cutoff would require estimates of fraud losses and review costs. The score is uncalibrated, so 80 points does not imply an 80% probability of fraud.

## Method and limitations

- I drew a stratified sample of 80,000 synthetic PaySim transactions, including 103 frauds, and split it into 64,000 training and 16,000 test cases.
- I applied SMOTE-style oversampling to the training set only, then fitted the scaler on the balanced training data. Both anomaly detectors also used this label-informed sample.
- This analysis reconstructs my master's project. It includes post-payment balances and an existing fraud flag. A real-time evaluation would need to verify which fields are available before authorization.
- With only 21 test frauds, one case changes recall by 4.76 percentage points. My next step would be to compare models on a later period with the same review budget.

## Run the analysis

The [notebook](./PaySim_Fraud_Detection_NM.ipynb) contains Italian explanations and saved charts in section 5. You can read the results on GitHub without downloading the data.

1. Open the notebook in Colab or Jupyter. For the original environment, use Python 3.13 and run the following in a separate notebook cell.

   ```python
   %pip install numpy==2.3.2 pandas==2.3.2 scikit-learn==1.7.1 matplotlib==3.10.5 kagglehub
   ```

2. Restart the kernel and run the cells in order. If no local CSV is present, KaggleHub downloads PaySim version 2. Allow enough memory to load over six million rows before sampling.
3. See section 6 for the review threshold experiment and section 7 for the comparison with the original project results.

---

**Nicola Martiradonna** · Master AMDP · Unitelma Sapienza · 2026
