About the Project:



Credit card fraud detection is a challenging real-world machine learning problem due to extreme class imbalance (only ~0.17% of transactions are fraudulent) and the high cost of acquiring labeled fraud data, which often fails to capture evolving fraud patterns. 

This project implements and compares two unsupervised anomaly detection models based on Generative Adversarial Networks—AnoGAN and BiGAN—using the Kaggle Credit Card Fraud Detection dataset. Rather than training a supervised classifier on scarce fraud examples, both models are trained exclusively on normal transactions (Class = 0) to learn the underlying distribution of legitimate behavior. At inference time, fraudulent transactions deviate from this learned manifold and receive high reconstruction/anomaly scores.   Key HighlightsOutlier-Resistant Preprocessing: Scales Time and Amount using RobustScaler (median and IQR) to match the PCA-transformed V1–V28 features without being skewed by extreme transaction amounts.


AnoGAN (Iterative Search): Uses a standard Generator and Discriminator trained on normal data; at test time, iteratively optimizes a latent vector z to minimize combined residual and feature-space discrimination loss. 

BiGAN (Fast Inference): Introduces an Encoder alongside the Generator and Discriminator to learn a bidirectional mapping, enabling fraud scoring in a single forward pass—making it far faster and more practical for real-time screening.

Imbalance-Aware Evaluation: Selects the optimal anomaly threshold by maximizing the F1-score on the Precision-Recall curve and benchmarks both models across Precision, Recall, F1-Score, ROC-AUC, AUPRC, and confusion matrices.         



google drive link of data : https://drive.google.com/file/d/1zaHxAC_DIQcX4fmy3sKigaSNYr1jDOzQ/view?usp=sharing 

 Generative Adversarial Network(GAN) working flow:
 

 <img width="800" height="400" alt="generative_adverarial_network_gans_IMAGE" src="https://github.com/user-attachments/assets/a9574723-6774-4556-8893-f58684ab750a" />
