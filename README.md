Problem statement:
Detect fraudulent transactions using 
1. BiGAN
2 AnoGAN

1. Unsupervised Learning on Normal Data Only Instead of trying to learn what fraud looks like, the script frames fraud detection as unsupervised anomaly detection. Both models are trained exclusively on normal transactions (Class == 0) to learn the underlying distribution (manifold) of legitimate behavior. When a fraudulent transaction appears at test time, it falls outside this learned manifold, causing the model to reconstruct it poorly and assign it a high anomaly score.
2. Outlier-Resistant Preprocessing (RobustScaler)To fix the feature scale mismatch without being distorted by extreme transaction amounts, Time and Amount are scaled using RobustScaler. Because it scales using the median and interquartile range (IQR) rather than the mean and standard deviation, it keeps all 30 features on a comparable scale while remaining resistant to outliers.
3. Two GAN Architectures (AnoGAN and BiGAN)The script compares two generative techniques to compute anomaly scores:AnoGAN (Iterative Reconstruction): Trains a standard Generator (G) and Discriminator (D) on normal data. At test time, it searches for a latent vector $z$ via 100 steps of backpropagation that best reconstructs the transaction x. It scores fraud by combining residual loss  and feature-space discrimination loss. This is flexible and requires no encoder, but is slow at scale.BiGAN (Fast Bidirectional Reconstruction): Solves AnoGAN's speed bottleneck by adding an Encoder (E) alongside G and D. The Discriminator evaluates joint pairs—(x_real, E(x_real)) vs. (G(z), z)—forcing E and G to become approximate inverses. At test time, a transaction is encoded and reconstructed in a single forward pass ($A(x) = \Vert{}x - G(E(x))\Vert{}_1$), making it fast enough for production.   

google drive link of data : https://drive.google.com/file/d/1zaHxAC_DIQcX4fmy3sKigaSNYr1jDOzQ/view?usp=sharing 

 Generative Adversarial Network(GAN) working flow:
 

 <img width="800" height="400" alt="generative_adverarial_network_gans_IMAGE" src="https://github.com/user-attachments/assets/a9574723-6774-4556-8893-f58684ab750a" />
