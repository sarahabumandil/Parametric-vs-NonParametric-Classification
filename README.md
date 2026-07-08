# Pattern Recognition Project
### Comparative Study of Parametric and Non-Parametric Classifiers on the Two Moons Dataset

## 📊 Visual Results

Below is a comprehensive visual analysis of all five classification methods on the Two Moons dataset.

---

### 1. Dataset Overview

![Two Moons Dataset](fig_dataset.png)

**Description**: The Two Moons dataset consists of 500 samples (350 training, 150 testing) with 25% noise. The two classes form interleaving crescent shapes, making it **non-linearly separable**. This dataset is ideal for comparing parametric vs. non-parametric classifiers because:
- Each class is **not unimodal Gaussian** (challenging for MLE/MAP)
- The decision boundary is **curved** (requires flexible models)
- It's a classic benchmark for density estimation methods

---

### 2. Task 1: MLE (Maximum Likelihood Estimation)

![MLE Decision Boundary](fig_task1_mle.png)

**Method**: Single Gaussian per class (mean and covariance estimated via MLE)

**Test Accuracy**: **0.873**

**Key Observations**:
- The decision boundary is **smooth and near-linear/quadratic**
- Cannot capture the curved crescent shape
- Underperforms because each class is **not Gaussian-distributed**
- Demonstrates the limitation of parametric assumptions on non-linear data

---

### 3. Task 2: Bayesian MAP Estimation

![MAP Decision Boundary](fig_task2_map.png)

**Method**: Single Gaussian per class with Gaussian prior on the mean (weak prior, Σ₀ = 5I)

**Test Accuracy**: **0.873**

**Key Observations**:
- With a weak prior and ~175 samples per class, the MAP estimate **converges to MLE**
- Boundary and accuracy are **nearly identical** to MLE
- Prior only matters meaningfully when sample size is small
- Shows that Bayesian priors don't automatically improve performance without strong prior knowledge

---

### 4. Task 3: EM Gaussian Mixture Model

![EM Decision Boundary](fig_task3_em.png)

**Method**: Gaussian Mixture Model with K=3 components per class, fitted via EM algorithm

**Test Accuracy**: **0.933**

**Key Observations**:
- GMM can **bend around the crescent shape** much better than single Gaussian
- Boundary is **piecewise smooth** and follows the data distribution
- Performance depends on:
  - Number of components K
  - Random initialization (EM can converge to local optima)

**EM Convergence**:

![EM Convergence](fig_task3_em_convergence.png)

- EM converges in ~200 iterations
- Log-likelihood stabilizes, indicating parameter convergence
- Monitoring convergence helps validate the optimization

---

### 5. Task 4: Parzen-Window KDE

![KDE Decision Boundary](fig_task4_kde.png)

**Method**: Gaussian kernel density estimation with bandwidth h=0.25

**Test Accuracy**: **0.947**

**Key Observations**:
- **Best performance** among all methods
- Boundary follows **local density variations** precisely
- No training phase required (training set IS the model)
- Smoothness controlled by bandwidth parameter h

**Bandwidth Sensitivity**:

![KDE Bandwidth Comparison](fig_task4_kde_bandwidths.png)

| Bandwidth (h) | Test Accuracy | Effect |
|---|---|---|
| 0.05 | ~0.95 | **Overfitting**: Jagged boundary, high variance, captures noise |
| 0.25 | **0.947** | **Optimal**: Smooth but adaptive |
| 0.80 | ~0.90 | **Underfitting**: Over-smoothed, loses crescent shape |

**Tradeoff**: Small h → low bias, high variance; Large h → high bias, low variance.

---

### 6. Task 5: k-NN Density Estimation

![k-NN Decision Boundary](fig_task5_knn.png)

**Method**: k-Nearest Neighbor density estimation with k=10

**Test Accuracy**: **0.940**

**Key Observations**:
- Boundary is **highly local and adaptive**
- No training phase (training points define density)
- More computationally expensive at prediction time (nearest neighbor search)

**k Sensitivity**:

![k-NN k Comparison](fig_task5_knn_ks.png)

| k Value | Test Accuracy | Effect |
|---|---|---|
| 3 | ~0.93 | **High variance**: Noisy boundary, sensitive to local fluctuations |
| 10 | **0.940** | **Optimal**: Balanced bias-variance tradeoff |
| 40 | ~0.92 | **High bias**: Over-smoothed, loses local structure |

**Tradeoff**: Small k → low bias, high variance; Large k → high bias, low variance.

---

### 7. Comparative Analysis (Task 6)

#### Accuracy Comparison

![Accuracy Comparison](fig_task6_accuracy_bars.png)

| Method | Train Accuracy | Test Accuracy |
|---|---|---|
| KDE (Parzen) | 0.966 | **0.947** |
| k-NN density | 0.966 | **0.940** |
| EM (GMM) | 0.963 | **0.933** |
| MLE | 0.837 | **0.873** |
| MAP | 0.837 | **0.873** |

#### All Decision Boundaries Side-by-Side

![All Boundaries](fig_task6_all_boundaries.png)

**Key Insights**:
1. **Non-parametric methods (KDE, k-NN) outperform parametric methods** on this non-linear dataset
2. **Single Gaussian assumptions fail** because classes are not unimodal
3. **KDE provides the best balance** of accuracy and smoothness (with proper h)
4. **k-NN is the most locally adaptive** but can be noisy (with small k)
5. **EM offers a middle ground** between parametric and non-parametric approaches

---

## 📈 Performance Summary

| Aspect | Best Method | Why |
|---|---|---|
| **Accuracy** | KDE (0.947) | Captures local density variations optimally |
| **Smoothness** | MAP/MLE | Single Gaussian gives smooth but inaccurate boundaries |
| **Adaptability** | k-NN | Most local and adaptive, but noisy with small k |
| **Training Speed** | MLE/MAP | Closed-form solutions, no iteration |
| **Prediction Speed** | MLE/MAP | Fast PDF evaluation |
| **Hyperparameter Tuning** | EM/KDE/k-NN | Require careful tuning of K, h, k |

---

## 🔍 Conclusion

On non-Gaussian, multi-modal, or curved datasets like Two Moons:

- **Non-parametric methods (KDE, k-NN) significantly outperform** single-Gaussian parametric methods
- **KDE with optimal bandwidth** provides the best accuracy
- **k-NN** is most locally adaptive but requires careful k selection
- **EM-GMM** offers a balanced compromise between flexibility and complexity
- **Parametric methods** are fast but inaccurate on non-linear data

**Recommendation**: For complex, non-linear data, prefer non-parametric or mixture methods, but be prepared to tune hyperparameters and accept higher prediction-time cost.

---

## 📹 Video Walkthrough

This project includes a **25-30 minute video walkthrough** covering:
- Theoretical foundations of each algorithm
- Code implementation details
- Results interpretation and comparative analysis
- Hyperparameter sensitivity discussion
- Recommendations for practical applications

---

## 🛠️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/Two_Moons_Pattern_Recognition.ipynb
```
