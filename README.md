# AI-Driven Wireless Network Anomaly Detection System 🛡️📡

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-orange.svg)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Unsupervised-success.svg)
![Domain](https://img.shields.io/badge/Domain-Network%20Security%20%26%20IoT-purple.svg)

## Project Overview
An unsupervised machine learning pipeline designed to monitor TCP/IP network traffic and isolate zero-day anomalies, malicious behavioral patterns, and cyberattacks (such as DoS and probing). Built with a focus on **edge-device deployment**, this system utilizes rigorous mathematical dimensionality reduction and deep learning reconstruction techniques to flag intrusions with high accuracy.

## Key Highlights
* **High-Precision Detection:** Detected zero-day network anomalies, achieving a macro-average F1-score of **85%**, by designing and training an Autoencoder neural network to map baseline system behavior.
* **Algorithmic Optimization:** Improved model inference efficiency by over **40%** by applying Principal Component Analysis (PCA) to compress the highly-dimensional network feature space.
* **Statistical Calibration:** Recovered anomaly recall capabilities, successfully intercepting over **10,175 simulated cyberattacks**, by dynamically optimizing detection thresholds using 95th-percentile statistical boundaries rather than rigid baseline limits.

## Tech Stack & Mathematics
* **Language:** Python
* **Deep Learning Framework:** TensorFlow / Keras
* **Data Processing:** Pandas, NumPy, Scikit-learn
* **Mathematical Core:** * **Linear Algebra:** Eigenvalue decomposition and Covariance Matrix computation ($\Sigma=\frac{1}{n-1}X^TX$) for PCA.
  * **Calculus:** Gradient Descent and Backpropagation to minimize the loss function.
  * **Statistics:** Percentile-based thresholding and Standard Scaling ($z=\frac{x-\mu}{\sigma}$).

## System Architecture

### 1. Data Ingestion & Preprocessing
Utilizes the standard **NSL-KDD** network intrusion dataset. Categorical networking features (e.g., `protocol_type`, `service`, `flag`) are one-hot encoded, expanding the feature space to over 115 dimensions. Continuous variables are normalized using Scikit-Learn's `StandardScaler` to ensure neural network convergence stability.

### 2. Dimensionality Reduction (PCA)
To ensure the model is lightweight enough for IoT/edge routers, Principal Component Analysis (PCA) is applied. By projecting the dataset onto its principal eigenvectors, the feature space is compressed by >40% while retaining 95% of the statistical variance.

### 3. Unsupervised Deep Learning (Autoencoder)
An Autoencoder neural network is trained exclusively on **normal, safe network traffic**. The architecture includes an encoder bottleneck and a decoder designed to perfectly reconstruct baseline data packets. 
* **Optimizer:** Adam
* **Loss Function:** Mean Squared Error ($MSE=\frac{1}{n}\sum_{i=1}^{n}(Y_i-\hat{Y}_i)^2$)

### 4. Anomaly Thresholding
When a malicious packet (e.g., a DDoS attack) passes through, the Autoencoder fails to reconstruct it, resulting in a spiked MSE. The system calculates the MSE for all baseline traffic and sets a dynamic trigger threshold at the **95th percentile** of the normal error distribution. Any packet exceeding this reconstruction error is flagged as a cyberattack.

## Results & Visualizations
The recalibrated statistical thresholding allowed the model to successfully intercept **10,175 actual attacks**, minimizing false negatives and achieving an overall F1-score of **0.85**.

*(Note: Add your `confusion_matrix.png` image here in the GitHub repository)*
![Confusion Matrix](./confusion_matrix.png)

## How to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/Nithun7023/Network-Anomaly-Detection.git](https://github.com/Nithun7023/Network-Anomaly-Detection.git)
   cd Network-Anomaly-Detection
