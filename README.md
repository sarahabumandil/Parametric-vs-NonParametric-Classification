# Pattern Recognition Project
### Comparative Study of Parametric and Non-Parametric Classifiers on the Two Moons Dataset

---

## Project Overview

This project implements **five different classification methods** from scratch to compare their performance on the non-linearly separable **Two Moons dataset**. All algorithms are implemented manually using only `numpy`, `scipy`, `matplotlib`, and `pandas` — no machine learning libraries are used for estimation or classification.

The five methods compared are:

| # | Method | Type |
|---|---|---|
| 1 | MLE (Maximum Likelihood Estimation) | Parametric |
| 2 | Bayesian MAP Estimation | Parametric |
| 3 | EM (Gaussian Mixture Model) | Mixture |
| 4 | Parzen-window KDE | Non-Parametric |
| 5 | k-NN Density Estimation | Non-Parametric |

Each method is paired with a **Bayes MAP decision rule**:
$$\hat y(x) = \arg\max_{i} \; \hat p(x \mid \omega_i)\,\hat P(\omega_i)$$

---

## Dataset

![Two Moons Dataset](figures/fig_dataset.png)

The **Two Moons dataset** consists of:
- **500 total samples** (350 training, 150 testing)
- **25% noise** to make classification challenging
- Two interleaving crescent-shaped classes

**Why this dataset?**
- Non-linearly separable → tests model flexibility
- Non-Gaussian class distributions → challenges parametric methods
- Curved decision boundary → reveals limitations of simple classifiers

---

## Visual Results

### Task 1: MLE (Maximum Likelihood Estimation)

![Task 1: MLE Decision Boundary](figures/fig_task1_mle.png)

**Method**: Single Gaussian per class (mean and covariance estimated via MLE)

**Test Accuracy**: **0.873**

**Key Observations**:
- Decision boundary is **smooth and near-linear**
- Cannot capture the **curved crescent shape**
- Demonstrates limitations of **parametric assumptions**
- Each class is **not unimodal Gaussian** → MLE fails

---

### Task 2: Bayesian MAP Estimation

![Task 2: MAP Decision Boundary](figures/fig_task2_map.png)

**Method**: Single Gaussian per class with Gaussian prior on the mean (weak prior, Σ₀ = 5I)

**Test Accuracy**: **0.873**

**Key Observations**:
- With weak prior and ~175 samples/class, MAP **converges to MLE**
- Boundary and accuracy are **nearly identical** to MLE
- Prior only matters with **small sample sizes**
- Bayesian approach **doesn't automatically improve** performance

---

### Task 3: EM Gaussian Mixture Model

![Task 3: EM GMM Decision Boundary](figures/fig_task3_em.png)

**Method**: GMM with K=3 components per class, fitted via EM algorithm

**Test Accuracy**: **0.933**

**Key Observations**:
- GMM **bends around the crescent shape** much better
- Boundary is **piecewise smooth** and adaptive
- Performance depends on **number of components K** and **random initialization**
- EM can converge to **local optima**

**EM Convergence**:

![Task 3: EM Convergence](figures/fig_task3_em_convergence.png)

- EM converges in **~200 iterations**
- Log-likelihood stabilizes → parameter convergence
- Monitoring convergence validates optimization

---

### Task 4: Parzen-Window KDE

![Task 4: KDE Decision Boundary](figures/fig_task4_kde.png)

**Method**: Gaussian kernel density estimation with bandwidth **h = 0.25**

**Test Accuracy**: **0.947** (Best among all methods)

**Key Observations**:
- **Best performance** overall
- Boundary follows **local density variations** precisely
- **No training phase** required (training set IS the model)
- Smoothness controlled by bandwidth parameter **h**

**Bandwidth Sensitivity**:

![Task 4: KDE Bandwidth Sensitivity](figures/fig_task4_kde_bandwidths.png)

| Bandwidth (h) | Test Accuracy | Effect |
|---|---|---|
| 0.05 | ~0.95 | **Overfitting**: Jagged boundary, high variance |
| 0.25 | **0.947** | **Optimal**: Smooth but adaptive |
| 0.80 | ~0.90 | **Underfitting**: Over-smoothed, loses shape |

**Tradeoff**: Small h → low bias, high variance; Large h → high bias, low variance.

---

### Task 5: k-NN Density Estimation

![Task 5: k-NN Decision Boundary](figures/fig_task5_knn.png)

**Method**: k-Nearest Neighbor density estimation with **k = 10**

**Test Accuracy**: **0.940**

**Key Observations**:
- Boundary is **highly local and adaptive**
- **No training phase** (training points define density)
- Most **computationally expensive** at prediction time
- Requires **nearest neighbor search** per query point

**k Sensitivity**:

![Task 5: k-NN Sensitivity](figures/fig_task5_knn_ks.png)

| k Value | Test Accuracy | Effect |
|---|---|---|
| 3 | ~0.93 | **High variance**: Noisy boundary |
| 10 | **0.940** | **Optimal**: Balanced bias-variance |
| 40 | ~0.92 | **High bias**: Over-smoothed |

**Tradeoff**: Small k → low bias, high variance; Large k → high bias, low variance.

---

## Comparative Analysis

### Accuracy Comparison

![Task 6: Accuracy Comparison](figures/fig_task6_accuracy_bars.png)

| Method | Train Accuracy | Test Accuracy |
|---|---|---|
| KDE (Parzen) | 0.966 | **0.947** |
| k-NN density | 0.966 | **0.940** |
| EM (GMM) | 0.963 | **0.933** |
| MLE | 0.837 | **0.873** |
| MAP | 0.837 | **0.873** |

### All Decision Boundaries Side-by-Side

![Task 6: All Decision Boundaries](figures/fig_task6_all_boundaries.png)

---

## Key Insights

### 1. Non-Parametric vs Parametric
- **Non-parametric methods (KDE, k-NN) significantly outperform** parametric methods
- Single Gaussian assumptions **fail** because classes are not unimodal
- The dataset's **curved structure** requires flexible models

### 2. Best Method: KDE
- **Highest accuracy** (0.947)
- **Smooth decision boundary**
- Requires **careful bandwidth tuning** (h = 0.25 optimal)

### 3. Most Adaptive: k-NN
- **Most locally adaptive** boundary
- Can be **noisy** with small k
- Requires **nearest neighbor search** (computationally expensive)

### 4. Best Compromise: EM-GMM
- **Balances flexibility and complexity**
- Outperforms single Gaussian (0.933 vs 0.873)
- Performance depends on **K and initialization**

### 5. Limitations of Parametric Methods
- **Fast** to train and predict
- **Inaccurate** on non-linear, multi-modal data
- Only suitable when data truly follows **Gaussian distribution**

---

## Performance Summary

| Aspect | Best Method | Why |
|---|---|---|
| **Accuracy** | KDE (0.947) | Captures local density variations optimally |
| **Smoothness** | MAP/MLE | Single Gaussian gives smooth but inaccurate boundaries |
| **Adaptability** | k-NN | Most local and adaptive |
| **Training Speed** | MLE/MAP | Closed-form solutions |
| **Prediction Speed** | MLE/MAP | Fast PDF evaluation |
| **Tuning Required** | EM/KDE/k-NN | Require careful tuning of K, h, k |

---

## Conclusion

For **non-Gaussian, multi-modal, or curved datasets** like Two Moons:

1. **Non-parametric methods (KDE, k-NN) significantly outperform** single-Gaussian parametric methods
2. **KDE with optimal bandwidth** provides the best accuracy
3. **k-NN** is most locally adaptive but requires careful k selection
4. **EM-GMM** offers a balanced compromise between flexibility and complexity
5. **Parametric methods** are fast but inaccurate on non-linear data

**Recommendation**: For complex, non-linear data, prefer **non-parametric or mixture methods**, but be prepared to tune hyperparameters and accept higher prediction-time cost.

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Two_Moons_Pattern_Recognition.ipynb
