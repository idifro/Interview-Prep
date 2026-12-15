# Deep-ML map

Deep-ML problems for each topic in the plan, from the Deep-ML [Deep Path](https://www.deep-ml.com/deep-path) page as it stood on Nov 23, 2026. When a topic comes up in the 30-week tracker, its Deep-ML puzzles, math and problems are listed here under the same week.

## How the two paths compare

| Path | Parts | Concepts | Steps | Puzzles | Math | Problems | Projects and labs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Essentials (default) | 10 | 71 | 620 | 118 | 108 | 305 | 84 |
| Everything (optional) | 14 | 112 | 3,185 | 130 | 602 | 2,166 | 235 |

- **Puzzle**: a short intuition question, about 5 to 10 minutes. **Math**: a derivation or calculation, about 15 minutes. **Problem**: code it (NumPy or PyTorch), about 20 to 30 minutes.
- Projects and labs are not scheduled here; the plan's own builds cover that ground. Some are Premium on Deep-ML.
- Everything adds SQL, algorithms, math drills, robotics and extra depth. Its extra concepts are listed per week as optional.

## How to use it

In this tab only the core items carry links, to keep it readable. The file deepml-map.md in the project files links every Essentials item.

- **Core (★)**: for each concept, the first puzzle, the first math item and the first two problems. Do the puzzle and math inside that day's topic slot (Mon or Wed), and the problems in the Saturday Deep-ML slot. This is about 2 to 2.5 hours a week, against 30 minutes before.
- **Rest of Essentials**: do them when the week has room, or in buffer weeks 7, 14, 21 and 28.
- **Everything**: optional. Use it to go deep on a topic an interview is likely to test, for example quantization and KV cache for inference roles, or detection for CV roles.
- Deep-ML's SQL and pandas problems (78) can stand in for the weekly 2 SQL. Its algorithms problems are an alternative to NeetCode, not an addition.

## Weekly load

| Week | Starts | Plan topic | Core ★ | All Essentials |
| --- | --- | --- | --- | --- |
| 1 | Dec 13 | Probability | 12 | 23 |
| 2 | Dec 21 | MLE vs MAP, linear algebra | 8 | 20 |
| 3 | Dec 28 | Statistics, SVD and PCA | 12 | 42 |
| 4 | Jan 4 | Linear and logistic regression, backprop | 19 | 46 |
| 5 | Jan 11 | SVM, trees, optimizers; D3 roofline | 20 | 46 |
| 6 | Jan 18 | Ensembles, EDA, init and losses; D3 KD | 18 | 42 |
| 8 | Feb 1 | Image processing; G4 RAG | 11 | 31 |
| 9 | Feb 8 | D4 TensorRT INT8 | 4 | 6 |
| 10 | Feb 15 | CNNs in PyTorch | 9 | 30 |
| 11 | Feb 22 | ResNet, MobileNet | 3 | 3 |
| 12 | Mar 1 | ViT from scratch | 7 | 15 |
| 13 | Mar 8 | Detection depth | 0 | 0 |
| 15 | Mar 22 | G7 evals | 3 | 7 |
| 16 | Mar 29 | CLIP, SAM, DINO | 3 | 5 |
| 17 | Apr 5 | 3D perception; D8 MLOps | 0 | 0 |
| 18 | Apr 12 | Thesis revision | 0 | 0 |
| 19 | Apr 19 | How LLMs work | 8 | 14 |
| 20 | Apr 26 | nanoGPT, LLaMA parts | 11 | 31 |
| 22 | May 10 | Pretraining; D10 serving | 7 | 15 |
| 23 | May 17 | LoRA, PEFT | 4 | 7 |
| 24 | May 24 | RL basics, post-training | 15 | 31 |
| 25 | May 31 | Distributed training; D11 build | 11 | 22 |
| 26 | Jun 7 | Tensor and pipeline parallel, MoE | 3 | 6 |
| 27 | Jun 14 | VAE and diffusion | 4 | 12 |
| 29 | Jun 28 | Optional recsys | 8 | 12 |
| 30 | Jul 5 | Revision | 0 | 0 |
| Bank |  | Not in the plan | 40 | 70 |

In the plan weeks: **200 core items** (about 8 a week) and 466 Essentials items in all. The tracker had 24 Deep-ML problems before, one a week. Core replaces that.

Weeks 4 to 6 are the heaviest (18 to 20 core items) because most classical ML falls there. Finish what is left in buffer week 7. Weeks 13, 17, 18 and 30 have no Essentials concept, so use them for leftovers or the optional lists.

## Week by week

### Week 1 (Dec 13): Probability

**Generative Classifiers and Nearest Neighbours** (Mon foundations)

- Puzzles: ★ [The rare disease test](https://www.deep-ml.com/intuition/rare-disease-test); Two clues; Which fruit is it?; Everyone is far away; Both lights green
- Math: ★ [Multivariate Gaussians](https://www.deep-ml.com/math-problems/36) (medium); LDA and QDA Derived from Bayes' Theorem; Naive Bayes and the Conditional Independence Assumption
- Problems: ★ [Calculate Covariance Matrix](https://www.deep-ml.com/problems/10) (easy); ★ [Bernoulli Naive Bayes Classifier](https://www.deep-ml.com/problems/140) (medium); Gaussian Naive Bayes Classifier; Linear Discriminant Analysis (LDA) Binary Classifier; Implement K-Nearest Neighbors

**Gaussian Inference** (Mon foundations)

- Puzzles: ★ [Two thermometers](https://www.deep-ml.com/intuition/two-thermometers)
- Math: ★ [Conditioning a Bivariate Gaussian: Slice, Shrink and the Schur Complement](https://www.deep-ml.com/math-problems/361) (medium); Sensor Fusion: Inverse-Covariance Weighting of Two 2D Sensors
- Problems: ★ [Gaussian Conditioning in Moment and Precision Form](https://www.deep-ml.com/problems/1725) (medium); ★ [Bayes Rule for Linear Gaussian Systems: Posterior and Evidence](https://www.deep-ml.com/problems/1727) (hard)

**Information Theory** (Mon foundations)

- Puzzles: ★ [Planning for the wrong world](https://www.deep-ml.com/intuition/wrong-world)
- Math: ★ [Forward vs Reverse KL: M-Projection, I-Projection and Three Minima](https://www.deep-ml.com/math-problems/372) (hard); Mutual Information of a Bivariate Gaussian
- Problems: ★ [Forward vs Reverse KL: Fit One Gaussian to a Bimodal Mixture](https://www.deep-ml.com/problems/1735) (medium); ★ [Continuous MI: Gaussian Closed Form vs Histogram Plug-in with Scott's Rule](https://www.deep-ml.com/problems/1734) (medium)

*Optional, full path:* Probability and statistics drills (69)

### Week 2 (Dec 21): MLE vs MAP, linear algebra

**Vectors and Matrices** (Mon foundations)

- Puzzles: ★ [As the crow flies](https://www.deep-ml.com/intuition/as-the-crow-flies); Match score; Score every movie at once; Every user, every movie; How much does it stretch?
- Math: ★ [Matrix Multiplication](https://www.deep-ml.com/math-problems/10) (medium); Inverse and Rank
- Problems: ★ [Matrix-Vector Dot Product](https://www.deep-ml.com/problems/1) (easy); ★ [Matrix times Matrix](https://www.deep-ml.com/problems/9) (medium); Calculate 2x2 Matrix Inverse

**Bayesian Inference** (Mon foundations)

- Puzzles: ★ [Two for two](https://www.deep-ml.com/intuition/two-for-two); Switch or stay?
- Math: ★ [Bayes' Theorem](https://www.deep-ml.com/math-problems/20) (medium); Bayesian Methods; Beta-Binomial Posterior Predictive, Plug-in and the Marginal Likelihood; Bayes Factor for a Fair Coin and the Bayesian Occam's Razor
- Problems: ★ [Compute Posterior Probability using Bayes' Theorem](https://www.deep-ml.com/problems/336) (easy); ★ [Bayesian Inference for Beta-Binomial Model](https://www.deep-ml.com/problems/213) (medium); Beta-Binomial Posterior Predictive, Evidence and Mixture Priors; Bayes Factor for a Coin and Its BIC Approximation

*Optional, full path:* LLM Agents and Tool Use (16); Linear algebra drills (23)

### Week 3 (Dec 28): Statistics, SVD and PCA

**Linear Regression as Statistics** (Mon foundations)

- Puzzles: ★ [Is the bet worth it?](https://www.deep-ml.com/intuition/fair-price); Do they move together?; How sure is the average?; How many heads?; Until the first six; Why sums look like bells; Which coin did they flip?
- Math: ★ [Probability Fundamentals](https://www.deep-ml.com/math-problems/19) (easy); Common Distributions II: Normal, Poisson, Exponential; Law of Large Numbers and Central Limit Theorem; Least Squares as Maximum Likelihood under Gaussian Noise; Coefficient Standard Errors, t-Statistics, and p-Values; RSE, R², and the F-Statistic for Overall Significance
- Problems: ★ [Normal Distribution PDF Calculator](https://www.deep-ml.com/problems/80) (medium); ★ [Central Limit Theorem Simulation](https://www.deep-ml.com/problems/182) (medium); Maximum Likelihood Estimation for Gaussian Distribution; Coefficient Standard Errors, t-Statistics and p-Values; RSE, R-Squared and the F-Statistic

**Hypothesis Testing and Experiments** (Mon foundations)

- Puzzles: ★ [Is it luck?](https://www.deep-ml.com/intuition/is-it-luck); Twenty jelly beans; Better in every hospital; The worst got better
- Math: ★ [Statistical Inference](https://www.deep-ml.com/math-problems/27) (medium); Type I and Type II Error, Power, and the Uniform Null; False Discovery Rate and Benjamini-Hochberg; Potential Outcomes and the ATE under Randomization; A/B Test Sample Size and Minimum Detectable Effect
- Problems: ★ [Two-Sample T-Test Implementation](https://www.deep-ml.com/problems/211) (hard); ★ [Calculate Statistical Power for Experiment Design](https://www.deep-ml.com/problems/296) (medium); Multiple Testing: Bonferroni, Holm and Benjamini-Hochberg; Sample Ratio Mismatch: A Chi-Square Check on Assignment Counts; Bayesian A/B Testing: Probability of Being Best and Expected Loss

**PCA and Dimensionality Reduction** (Mon foundations)

- Puzzles: ★ [The best single direction](https://www.deep-ml.com/intuition/best-direction); The direction that survives
- Math: ★ [Eigendecomposition and SVD](https://www.deep-ml.com/math-problems/16) (hard); PCA via Covariance Eigendecomposition
- Problems: ★ [Calculate Eigenvalues of a Matrix](https://www.deep-ml.com/problems/6) (medium); ★ [Singular Value Decomposition (SVD) of 2x2 Matrix](https://www.deep-ml.com/problems/12) (hard); Principal Component Analysis (PCA) Implementation; Calculate Explained Variance Ratio for PCA; Reconstruction Error from PCA; Implement t-SNE Gradient Calculation

*Optional, full path:* Linear Regression as Statistics (inference) (44)

### Week 4 (Jan 4): Linear and logistic regression, backprop

**Linear Regression** (Mon foundations)

- Puzzles: ★ [How wrong is the forecast?](https://www.deep-ml.com/intuition/how-wrong); Through the cloud; The shadow; Walk downhill
- Math: ★ [Orthogonality and Projections](https://www.deep-ml.com/math-problems/14) (medium); Least Squares and the Normal Equations; Derivatives and Gradients; Gradient Descent Updates; Bayesian Linear Regression: Posterior and Posterior Predictive
- Problems: ★ [Implement Orthogonal Projection of a Vector onto a Line](https://www.deep-ml.com/problems/66) (easy); ★ [Linear Regression Using Normal Equation](https://www.deep-ml.com/problems/14) (easy); Linear Regression Using Gradient Descent; Implement Gradient Descent Variants with MSE Loss; Numerical Gradient Checking; Bayesian Linear Regression: Sequential Posterior and Predictive Bands

**Regression Metrics** (Mon foundations)

- Puzzles: ★ [Better than guessing the average?](https://www.deep-ml.com/intuition/better-than-average)
- Math: ★ [Training Error, Test Error and the Bayes Rate](https://www.deep-ml.com/math-problems/104) (medium)
- Problems: ★ [Calculate R-squared for Regression Analysis](https://www.deep-ml.com/problems/69) (easy); ★ [Calculate Root Mean Square Error (RMSE)](https://www.deep-ml.com/problems/71) (easy); Detect Overfitting or Underfitting

**Logistic Regression** (Mon foundations)

- Puzzles: ★ [Yes or no chances](https://www.deep-ml.com/intuition/yes-or-no); Score a forecaster; Scores into chances
- Math: ★ [Logistic Regression as Maximum Likelihood](https://www.deep-ml.com/math-problems/40) (medium); Softmax and Cross-Entropy
- Problems: ★ [Sigmoid Activation Function Understanding](https://www.deep-ml.com/problems/22) (easy); ★ [Softmax Activation Function Implementation](https://www.deep-ml.com/problems/23) (easy); Derivative of Softmax; Derivative of Cross-Entropy Loss w.r.t. Logits; Binary Classification with Logistic Regression; Train Logistic Regression with Gradient Descent; Train Softmax Regression with Gradient Descent

**Neurons, Activations and Backprop** (Mon foundations)

- Puzzles: ★ [Stacking straight lines](https://www.deep-ml.com/intuition/stacking-straight-lines); Who’s to blame; Every input meets every error
- Math: ★ [Neural Network Derivatives](https://www.deep-ml.com/math-problems/3) (medium); Backpropagation and the Chain Rule
- Problems: ★ [Single Neuron](https://www.deep-ml.com/problems/24) (easy); ★ [Implement ReLU Activation Function](https://www.deep-ml.com/problems/42) (easy); Derivatives of Activation Functions; Single Neuron with Backpropagation; Implementing Basic Autograd Operations; Backpropagation Gradients for a Dense Layer

**Training an MLP** (Mon foundations)

- Puzzles: ★ [Keep the signal alive](https://www.deep-ml.com/intuition/keep-the-signal-alive)
- Math: ★ [Variance Preservation and He/Glorot Scaling](https://www.deep-ml.com/math-problems/131) (medium)
- Problems: ★ [Implement Xavier/Glorot Weight Initialization](https://www.deep-ml.com/problems/289) (medium)

*Optional, full path:* Regression Metrics and Diagnosis (10); Tensor Puzzles: broadcasting fluency (22); Training an MLP: initialization, parameters and convergence (13); Calculus drills (5)

### Week 5 (Jan 11): SVM, trees, optimizers; D3 roofline

**Regularization and Generalization** (Mon foundations)

- Puzzles: ★ [Shrink toward zero](https://www.deep-ml.com/intuition/shrink-toward-zero)
- Math: ★ [Regularization and Generalization](https://www.deep-ml.com/math-problems/31) (medium); Bias–Variance Decomposition; Model Selection: CV, AIC, and BIC; Ridge vs Lasso: Constraint Geometry and Soft-Thresholding
- Problems: ★ [Implement Ridge Regression Loss Function](https://www.deep-ml.com/problems/43) (easy); ★ [Implement Lasso Regression using ISTA](https://www.deep-ml.com/problems/50) (medium); Elastic Net Regression via Gradient Descent; Implement K-Fold Cross-Validation; Bias-Variance Decomposition from Bootstrap; Implement Early Stopping Based on Validation Loss

**Decision Trees** (Mon foundations)

- Puzzles: ★ [How surprising?](https://www.deep-ml.com/intuition/how-surprising); Best question to ask
- Math: ★ [Information Theory: Entropy](https://www.deep-ml.com/math-problems/24) (medium); Regression Trees and Recursive Binary Splitting; Classification Trees: Gini, Entropy and Information Gain
- Problems: ★ [Entropy & Cross-Entropy](https://www.deep-ml.com/problems/205) (medium); ★ [Implement Gini Impurity Calculation for a Set of Classes](https://www.deep-ml.com/problems/64) (easy); Find the Best Gini-Based Split for a Binary Decision Tree; CART Recursive Tree Builder

**Support Vector Machines and Kernels** (Mon foundations)

- Puzzles: ★ [Leave room](https://www.deep-ml.com/intuition/leave-room)
- Math: ★ [Margins and Soft-Margin SVMs](https://www.deep-ml.com/math-problems/42) (medium); The GP Posterior Predictive by Conditioning a Joint Gaussian
- Problems: ★ [Implement Hinge Loss for SVM](https://www.deep-ml.com/problems/283) (easy); ★ [Implement RBF (Gaussian) Kernel Function](https://www.deep-ml.com/problems/280) (medium); SVM Dual Formulation via Coordinate Descent; Pegasos Kernel SVM Implementation; GP Regression the Stable Way: Cholesky Predictions and the Log Marginal Likelihood

**Optimizers and Schedules** (Mon foundations)

- Puzzles: ★ [Smooth the noise](https://www.deep-ml.com/intuition/smooth-the-noise); The ball keeps rolling; One step size per direction; One bad batch
- Math: ★ [Adam Bias Correction](https://www.deep-ml.com/math-problems/132) (medium)
- Problems: ★ [Momentum Optimizer](https://www.deep-ml.com/problems/146) (easy); ★ [Implement Adam Optimization Algorithm](https://www.deep-ml.com/problems/49) (medium); Implement AdamW Optimizer Step; CosineAnnealingLR Learning Rate Scheduler; Gradient Clipping by Global Norm

**Latency, Throughput and the Roofline** (Wed Gap 1)

- Puzzles: ★ [Is it the math or the memory?](https://www.deep-ml.com/intuition/math-or-memory)
- Math: ★ [Bytes in the KV Cache (MHA, GQA, MQA, MLA)](https://www.deep-ml.com/math-problems/62) (easy); Arithmetic Intensity of Matmul vs Decode Attention; Roofline: Time is the Max of Bytes/BW and FLOPs/Peak
- Problems: ★ [Compute TTFT ITL and TPS from a Token Timestamp Stream](https://www.deep-ml.com/problems/411) (easy); ★ [Compute Arithmetic Intensity and Classify Bottleneck](https://www.deep-ml.com/problems/414) (easy); Classify LLM Prefill vs Decode as Compute-Bound or Memory-Bound; Estimate KV Cache Size from Model Config

*Optional, full path:* Optimizers and Learning-Rate Schedules (57); Latency, throughput and the roofline (30)

### Week 6 (Jan 18): Ensembles, EDA, init and losses; D3 KD

**Data, Splits and Baselines** (Mon foundations)

- Puzzles: ★ [Fair share](https://www.deep-ml.com/intuition/fair-share); The billionaire; Grade calculator; Average growth; Average speed; Average on the go; How spread out?; Who did better?; Colors into numbers; Grading its own homework; Miles vs millimetres
- Math: ★ [ML Workflow Basics](https://www.deep-ml.com/math-problems/30) (easy)
- Problems: ★ [Random Train/Validation/Test Split with Shuffling](https://www.deep-ml.com/problems/1058) (easy); ★ [Feature Scaling Implementation](https://www.deep-ml.com/problems/16) (easy); One-Hot Encoding of Nominal Values; StandardScaler Fit and Transform; Handle Missing Data with Imputation

**Classification Metrics** (Mon foundations)

- Puzzles: ★ [Grade a spam filter](https://www.deep-ml.com/intuition/grade-a-spam-filter); Pick the sick one; The rare class gets ignored
- Math: ★ [Precision and Recall at a Threshold](https://www.deep-ml.com/math-problems/127) (easy); AUC as the Probability of Ranking a Positive Above a Negative
- Problems: ★ [Generate a Confusion Matrix for Binary Classification](https://www.deep-ml.com/problems/75) (easy); ★ [Implement ROC Curve Calculation](https://www.deep-ml.com/problems/276) (medium); Calculate AUC (Area Under ROC Curve); Calculate Expected Calibration Error (ECE)

**Ensembles and Boosting** (Mon foundations)

- Puzzles: ★ [Ask 25 bad judges](https://www.deep-ml.com/intuition/ask-a-hundred-judges); Fix the last one’s mistakes
- Math: ★ [Bagging, Variance Reduction and Random Forests](https://www.deep-ml.com/math-problems/114) (hard); Boosting: Learning Slowly from Residuals
- Problems: ★ [Implement Bagging Classifier from Scratch](https://www.deep-ml.com/problems/307) (hard); ★ [Random Forest Fit from Scratch](https://www.deep-ml.com/problems/807) (medium); Implement Gradient Boosting Regressor Step; XGBoost Objective Function Calculation; Implement Stacking Classifier

**Regularization and Losses for Deep Nets** (Mon foundations)

- Puzzles: ★ [Random no-shows](https://www.deep-ml.com/intuition/random-no-shows); Never be 100% sure
- Problems: ★ [Dropout Layer](https://www.deep-ml.com/problems/151) (medium); ★ [Numerically Stable Cross-Entropy](https://www.deep-ml.com/problems/914) (medium)

**Distillation and Pruning** (Wed Gap 1)

- Puzzles: ★ [Learn from the teacher’s doubts](https://www.deep-ml.com/intuition/learn-from-the-teachers-doubts)
- Problems: ★ [Knowledge Distillation Loss](https://www.deep-ml.com/problems/227) (medium); ★ [Magnitude Pruning to a Target Sparsity](https://www.deep-ml.com/problems/1400) (easy)

*Optional, full path:* Classification Metrics: thresholds, imbalance and calibration (48); Distillation and Pruning Basics (4)

### Week 8 (Feb 1): Image processing; G4 RAG

**Clustering and Mixture Models** (Mon foundations)

- Puzzles: ★ [Two pizza shops](https://www.deep-ml.com/intuition/two-pizza-shops)
- Math: ★ [The K-Means Objective and Lloyd's Algorithm](https://www.deep-ml.com/math-problems/120) (medium); The EM Algorithm
- Problems: ★ [K-Means Clustering](https://www.deep-ml.com/problems/17) (medium); ★ [Implement K-Means++ Initialization](https://www.deep-ml.com/problems/362) (medium); Silhouette Score for Clustering Evaluation; Implement DBSCAN Clustering Algorithm; Spectral Clustering via Graph Laplacian; Implement Gaussian Mixture Model (GMM) E-step; Implement Gaussian Mixture Model (GMM) M-step

**Text, Retrieval and Ranking (classical)** (Tue Gap 2)

- Puzzles: ★ [Invent the score](https://www.deep-ml.com/intuition/invent-the-score); Shared interests; Which words matter?; The tenth mention; King − man + woman; How many typos?
- Problems: ★ [Implement TF-IDF (Term Frequency-Inverse Document Frequency)](https://www.deep-ml.com/problems/60) (medium); ★ [BM25 Ranking](https://www.deep-ml.com/problems/90) (medium); Ranking Metrics: NDCG@k, MRR and MAP@k; Sentiment Classifier: fit/predict with TF-IDF Features

**Embedding Models, Retrieval and RAG** (Tue Gap 2)

- Puzzles: ★ [Find your twin](https://www.deep-ml.com/intuition/find-your-twin)
- Math: ★ [In-Batch Negatives: What the Batch Size Buys a Contrastive Loss](https://www.deep-ml.com/math-problems/256) (medium); Temperature in the Contrastive Softmax: Gradients and Margins
- Problems: ★ [Word2Vec Skip-Gram with Negative Sampling](https://www.deep-ml.com/problems/1398) (medium); ★ [Query-Document InfoNCE with In-Batch Negatives and False-Negative Masking](https://www.deep-ml.com/problems/1571) (medium); Matryoshka Representation Learning: One Loss per Nested Dimension; Two-Tower Retrieval with In-Batch Softmax Negatives; MTEB-Style Scoring: nDCG@10 Retrieval, Mean(Task) and Mean(Type); Recursive Character Text Splitter with Overlap; RAG Prompt Assembly: Cosine Top-k, a Score Floor, Deduplication and a Context Budget; Hybrid Search with Reciprocal Rank Fusion

*Optional, full path:* Classical Computer Vision: filters, features and geometry (26); Embedding models, retrieval and RAG (42)

### Week 9 (Feb 8): D4 TensorRT INT8

**Quantization** (Wed Gap 1)

- Puzzles: ★ [One outlier ruins it](https://www.deep-ml.com/intuition/one-outlier-ruins-it)
- Math: ★ [Uniform Quantization: Scale and Zero-Point](https://www.deep-ml.com/math-problems/45) (medium)
- Problems: ★ [Implement INT8 Quantization](https://www.deep-ml.com/problems/294) (medium); ★ [Quantization Scale Calibration (AbsMax and Percentile)](https://www.deep-ml.com/problems/1255) (medium); INT4 Pack/Unpack and Weight-Only W4A16 Matmul; NF4 Quantization (NormalFloat4)

### Week 10 (Feb 15): CNNs in PyTorch

**PyTorch** (Mon foundations)

- Problems: ★ [Create a Float Tensor from a Python List](https://www.deep-ml.com/problems/880) (easy); ★ [Compute a Gradient with PyTorch Autograd](https://www.deep-ml.com/problems/884) (easy); Build a Linear Regression Model with nn.Module; Run One Training Step: Forward, Loss, Backward, Optimizer; Build an MLP with nn.Sequential; Build a Dataset and Use It with a DataLoader

**Training Mechanics** (Mon foundations)

- Puzzles: ★ [Same step, smaller batches](https://www.deep-ml.com/intuition/same-step-smaller-batches)
- Problems: ★ [Gradient Accumulation Over Micro-Batches](https://www.deep-ml.com/problems/912) (medium); ★ [Mixed-Precision Forward with `autocast`](https://www.deep-ml.com/problems/911) (medium); Trade Compute for Memory with Gradient Checkpointing

**Convolutional Networks and Computer Vision** (Mon foundations)

- Puzzles: ★ [Same rule everywhere](https://www.deep-ml.com/intuition/same-rule-everywhere); How far can it see?; Find the edges; Zoom in; Fix the colors; Did it see the ear?; Output size; Far looks smaller; How far is it?; Did the box hit?; One box per face; Find the patch
- Math: ★ [Convolution Arithmetic and Parameter Sharing](https://www.deep-ml.com/math-problems/116) (medium)
- Problems: ★ [Simple Convolutional 2D Layer](https://www.deep-ml.com/problems/41) (medium); ★ [Implement Global Average Pooling](https://www.deep-ml.com/problems/114) (easy); Implement a Simple Residual Block with Shortcut Connection; Implement a ResNet Basic Block; Apply a 2D Convolution; Sobel Edge Detection; IoU and Mean Average Precision for Object Detection

*Optional, full path:* PyTorch: tensors, autograd and modules (22); Training Mechanics: precision, checkpointing, data loading (25)

### Week 11 (Feb 22): ResNet, MobileNet

**Normalization Layers** (Mon foundations)

- Puzzles: ★ [Don’t depend on the neighbours](https://www.deep-ml.com/intuition/dont-depend-on-neighbours)
- Problems: ★ [Implement Batch Normalization for BCHW Input](https://www.deep-ml.com/problems/115) (medium); ★ [Implement Layer Normalization for Sequence Data](https://www.deep-ml.com/problems/109) (medium)

### Week 12 (Mar 1): ViT from scratch

**Attention** (Mon foundations)

- Puzzles: ★ [Who should “it” listen to?](https://www.deep-ml.com/intuition/who-to-listen-to); Listen and collect; Don’t peek
- Math: ★ [Attention as a Soft Dictionary Lookup](https://www.deep-ml.com/math-problems/133) (easy); Scaled Dot-Product Variance: Why Divide by the Square Root of d; Multi-Head Attention: Parameters and FLOPs per Layer
- Problems: ★ [Implement Self-Attention Mechanism](https://www.deep-ml.com/problems/53) (medium); ★ [Implement Masked Self-Attention](https://www.deep-ml.com/problems/107) (medium); Build Scaled Dot-Product Attention; Implement Multi-Head Attention

**The Transformer Block** (Mon foundations)

- Puzzles: ★ [Word order matters](https://www.deep-ml.com/intuition/word-order-matters); Keep the original
- Problems: ★ [Sinusoidal Positional Encoding](https://www.deep-ml.com/problems/906) (easy); ★ [Build a Transformer Encoder Layer](https://www.deep-ml.com/problems/491) (hard); Pre-Norm GPT Transformer Block Forward Pass

*Optional, full path:* The Transformer Block: positions, feed-forward, residuals (22)

### Week 13 (Mar 8): Detection depth

*Optional, full path:* Object Detection and Segmentation (12)

### Week 15 (Mar 22): G7 evals

**Evaluating LLMs** (Tue Gap 2)

- Puzzles: ★ [At least one right](https://www.deep-ml.com/intuition/at-least-one-right)
- Problems: ★ [Pass@k and Majority Voting Evaluation Metrics](https://www.deep-ml.com/problems/226) (easy); ★ [MMLU Log-Probability Scoring](https://www.deep-ml.com/problems/316) (medium); Rubric-Based LLM Judge Evaluation; Pairwise Preference Judge for LLM Comparison; Cohen's Kappa and Judge Position Bias; Context Precision, Context Recall and Hit Rate from Reference Spans

### Week 16 (Mar 29): CLIP, SAM, DINO

**Autoencoders, GANs and Contrastive Learning** (Mon foundations)

- Math: ★ [ELBO Decomposition with Gaussian KL](https://www.deep-ml.com/math-problems/136) (medium)
- Problems: ★ [Implement Variational Autoencoder (VAE) Loss (ELBO)](https://www.deep-ml.com/problems/393) (medium); ★ [Reparameterization Trick and the VAE Prior KL](https://www.deep-ml.com/problems/1384) (easy); Train a Simple GAN on 1D Gaussian Data; Contrastive Loss (InfoNCE / SimCLR-style)

*Optional, full path:* Learning with Fewer Labels (13); Vision-language and multimodal models (3)

### Week 17 (Apr 5): 3D perception; D8 MLOps

*Optional, full path:* Serving operations and MLOps (17)

### Week 19 (Apr 19): How LLMs work

**Recurrent Networks and Sequences** (Mon foundations)

- Math: ★ [Recurrent Networks, Weight Sharing and Vanishing Gradients](https://www.deep-ml.com/math-problems/117) (hard); The Constant Error Carousel and Why Gates Are Needed
- Problems: ★ [Implementing a Simple RNN](https://www.deep-ml.com/problems/54) (medium); ★ [Implement a Simple RNN with Backpropagation Through Time (BPTT)](https://www.deep-ml.com/problems/62) (hard); Implement Long Short-Term Memory (LSTM) Network; Implement an LSTM Cell from Scratch; Bahdanau Additive Attention

**Tokenization** (Mon foundations)

- Puzzles: ★ [Merge the most common pair](https://www.deep-ml.com/intuition/merge-common-pair)
- Problems: ★ [Regex-Based Text Tokenizer](https://www.deep-ml.com/problems/940) (easy); ★ [BPE Encode Text Using Merge Table](https://www.deep-ml.com/problems/950) (medium); BPE Decode Token IDs to Text; Byte Pair Encoding (BPE) Tokenizer

**Token Embeddings and Next-Token Data** (Mon foundations)

- Problems: ★ [Token Embedding Lookup Table](https://www.deep-ml.com/problems/945) (easy); ★ [Construct Next-Token Prediction Targets](https://www.deep-ml.com/problems/954) (easy)

*Optional, full path:* Softmax in finite precision: collapse, cancellation and grokking (23); Token embeddings and next-token data (10)

### Week 20 (Apr 26): nanoGPT, LLaMA parts

**First Language Models** (Mon foundations)

- Puzzles: ★ [Too small to store](https://www.deep-ml.com/intuition/too-small-to-store); How confused is the model?; Never say never
- Math: ★ [Perplexity as Exponentiated Cross-Entropy](https://www.deep-ml.com/math-problems/164) (easy)
- Problems: ★ [Build Bigram Count Matrix from Words](https://www.deep-ml.com/problems/983) (easy); ★ [Train Bigram Language Model as a Neural Network](https://www.deep-ml.com/problems/988) (medium); Calculate Perplexity for Language Models

**Build a GPT and Decode From It** (Mon foundations)

- Puzzles: ★ [Confident or cautious](https://www.deep-ml.com/intuition/temperature); Roll a loaded die; Cut the long tail; The greedy trap
- Problems: ★ [Build a Tiny GPT](https://www.deep-ml.com/problems/918) (hard); ★ [Count Trainable Parameters with Weight Tying in a GPT Model](https://www.deep-ml.com/problems/1009) (medium); Implement Weight Tying Between Embedding and LM Head; Temperature Sampling; Top-p (Nucleus) Sampling; Greedy Autoregressive Text Generation; Beam Search Decoding

**Positions, Long Context, Efficient Attention and Mamba** (Mon foundations)

- Puzzles: ★ [Distance, not place](https://www.deep-ml.com/intuition/distance-not-place); Softmax on the go
- Math: ★ [Hybrid Attention: KV-Cache and FLOPs Reduction](https://www.deep-ml.com/math-problems/236) (medium); Zero-Order Hold: Discretising a Continuous State Space Model; Mamba's Constant Inference State versus the Transformer KV Cache
- Problems: ★ [Implement Llama 3.1 RoPE Frequency Rescaling](https://www.deep-ml.com/problems/1024) (hard); ★ [Implement Multiquery Attention (MQA)](https://www.deep-ml.com/problems/390) (medium); Implement Grouped Query Attention (GQA); Multi-Head Latent Attention (MLA); Sliding Window Attention; Implement Gated DeltaNet Linear Attention; Discretise a Selective SSM: Zero-Order Hold vs Euler; Mamba's Selective Scan: Batched Sequential Reference

*Optional, full path:* First language models: bigram, MLP and perplexity (17); Build a GPT (10); Decoding and sampling (13); Positions and long context (21); State space models: Mamba and the selective scan (29)

### Week 22 (May 10): Pretraining; D10 serving

**Pretraining at Scale** (Mon foundations)

- Math: ★ [Federated Averaging: Aggregation and Communication Cost](https://www.deep-ml.com/math-problems/153) (medium); Ring All-Reduce: Communication Volume and Time; Tensor Parallelism: Communication per Layer and When It Pays
- Problems: ★ [Computing Optimal Model Size with Scaling Laws](https://www.deep-ml.com/problems/505) (medium); ★ [Compute-Optimal Model Size via IsoFLOP Parabola](https://www.deep-ml.com/problems/764) (medium); MinHash for Near-Duplicate Document Detection; Simulate DDP All-Reduce Gradient Averaging; Designing 4D Parallelism for Large Model Training

**KV Cache, Paging, Batching and Prefix Caching** (Wed Gap 1)

- Puzzles: ★ [Don’t redo the work](https://www.deep-ml.com/intuition/dont-redo-the-work)
- Math: ★ [PagedAttention Internal Fragmentation](https://www.deep-ml.com/math-problems/67) (easy); Prefix-Cache Hit Rate and TTFT
- Problems: ★ [KV Cache for Efficient Autoregressive Attention](https://www.deep-ml.com/problems/376) (medium); ★ [Implementing PagedAttention: Block-wise Attention Computation](https://www.deep-ml.com/problems/492) (hard); Continuous Batching (In-Flight Batching) Simulator; Prefix Cache Hit Rate Calculator

*Optional, full path:* Pretraining at scale: data, scaling laws, distributed training (28); KV cache, paging, batching and scheduling (30); Speech and multimodal serving (14)

### Week 23 (May 17): LoRA, PEFT

**Supervised Fine-Tuning and PEFT** (Mon foundations)

- Puzzles: ★ [A small change to a big matrix](https://www.deep-ml.com/intuition/small-change-big-matrix)
- Math: ★ [LoRA Parameter and Compute Arithmetic](https://www.deep-ml.com/math-problems/154) (easy)
- Problems: ★ [Mask Instruction Tokens for Loss Computation](https://www.deep-ml.com/problems/1066) (medium); ★ [Masked Cross-Entropy Loss for Supervised Finetuning](https://www.deep-ml.com/problems/795) (medium); LoRA: Low-Rank Adaptation Forward Pass; Calculate LoRA Trainable Parameter Count vs Full Fine-Tuning; Recursively Replace Linear Layers with LoRA

*Optional, full path:* Efficient attention and hybrid architectures (39); Supervised fine-tuning and PEFT (29)

### Week 24 (May 24): RL basics, post-training

**Preference Alignment** (Mon foundations)

- Puzzles: ★ [Which answer do people prefer?](https://www.deep-ml.com/intuition/which-answer-preferred)
- Math: ★ [Bradley-Terry Preference Model](https://www.deep-ml.com/math-problems/51) (medium); DPO as Closed-Form KL-Constrained RL
- Problems: ★ [Bradley-Terry Model for Pairwise Rankings](https://www.deep-ml.com/problems/322) (medium); ★ [Reward Model Loss from Pairwise Human Preferences](https://www.deep-ml.com/problems/484) (medium); Direct Preference Optimization (DPO) Loss; DPO Implicit Reward Computation; Identity Preference Optimization (IPO) Loss; Rejection Sampling Best-of-K Selection

**RL for LLMs** (Mon foundations)

- Puzzles: ★ [Ask the wrong crowd](https://www.deep-ml.com/intuition/ask-the-wrong-crowd); Grade on a curve
- Math: ★ [PPO Clipped Surrogate Objective](https://www.deep-ml.com/math-problems/53) (medium); The Learning Barrier: Why All-Fail Groups Teach Nothing
- Problems: ★ [Compute GAE Advantages with Episode Boundaries](https://www.deep-ml.com/problems/487) (medium); ★ [PPO Clipped Surrogate Loss with Clip Diagnostics](https://www.deep-ml.com/problems/485) (medium); Group Relative Advantage for GRPO; KL Divergence Estimator for GRPO; Implement the GRPO Objective Function; Implement RAFT for RLVR with Binary Rewards; RLOO: REINFORCE Leave-One-Out Advantages

**MDPs and Dynamic Programming** (Mon foundations)

- Puzzles: ★ [A reward now or later](https://www.deep-ml.com/intuition/reward-now-or-later)
- Math: ★ [Bellman Expectation for State and Action Values](https://www.deep-ml.com/math-problems/55) (medium); Bellman Optimality and the Greedy Policy
- Problems: ★ [Implement the Bellman Equation for Value Iteration](https://www.deep-ml.com/problems/157) (medium); ★ [Policy Iteration for Markov Decision Processes](https://www.deep-ml.com/problems/467) (hard)

**Policy Gradients and Actor-Critic** (Mon foundations)

- Math: ★ [Policy Gradient Theorem and REINFORCE](https://www.deep-ml.com/math-problems/58) (medium); Advantage and Generalized Advantage Estimation
- Problems: ★ [Policy Gradient with REINFORCE](https://www.deep-ml.com/problems/122) (hard); ★ [REINFORCE with Baseline: Episode Update](https://www.deep-ml.com/problems/481) (hard); Actor-Critic Algorithm; Trust Region Policy Optimization (TRPO)

*Optional, full path:* Preference alignment (35); RL for LLMs: PPO, GRPO and beyond (74); MDPs and dynamic programming (26)

### Week 25 (May 31): Distributed training; D11 build

**Speculative Decoding** (Wed Gap 1)

- Puzzles: ★ [Let the intern draft](https://www.deep-ml.com/intuition/let-the-intern-draft)
- Math: ★ [Speculative Speedup as a Geometric Series](https://www.deep-ml.com/math-problems/65) (medium); DSpark: Confidence-Scheduled Variable-Length Verification
- Problems: ★ [Draft-Target Speculative Decoding Simulation](https://www.deep-ml.com/problems/430) (medium); ★ [Implement Speculative Decoding Verification](https://www.deep-ml.com/problems/394) (hard); DSpark Verification Planner: Global Top-k on Acceptance Confidence

**Parallelism and Disaggregation** (Mon foundations)

- Math: ★ [Prefill and Decode in Different Datacenters: The Transfer Budget](https://www.deep-ml.com/math-problems/307) (easy)
- Problems: ★ [Tensor Parallelism All-Reduce Communication Cost](https://www.deep-ml.com/problems/438) (medium); ★ [Disaggregated Prefill-Decode Serving Simulator](https://www.deep-ml.com/problems/440) (hard); Decode Load Balancer on Batch Slots and KV Memory

**CUDA** (Wed Gap 1)

- Problems: ★ [Your First CUDA Kernel: Thread Index](https://www.deep-ml.com/problems/1201) (easy); ★ [Vector Addition](https://www.deep-ml.com/problems/1202) (easy); Parallel Reduction: Array Sum; Naive Matrix Multiplication; Tiled Matrix Multiply CUDA Kernel; Fused Row-wise Softmax CUDA Kernel; Warp Shuffle Reduction; Online Softmax; Scaled Dot-Product Attention

**Triton** (Wed Gap 1)

- Problems: ★ [Triton: Vector Addition Kernel](https://www.deep-ml.com/problems/968) (easy); ★ [Triton: Numerically Stable Fused Softmax](https://www.deep-ml.com/problems/973) (medium); Triton: Block Matrix Multiplication

*Optional, full path:* Speculative decoding (10); Decode kernels and fusion (5); Parallelism and disaggregation (10); CUDA basics (24)

### Week 26 (Jun 7): Tensor and pipeline parallel, MoE

**Mixture of Experts** (Mon foundations)

- Puzzles: ★ [Big team, small bill](https://www.deep-ml.com/intuition/big-team-small-bill); Send it to the right expert
- Problems: ★ [Implement the Noisy Top-K Gating Function](https://www.deep-ml.com/problems/124) (medium); ★ [Implement a Sparse Mixture of Experts Layer](https://www.deep-ml.com/problems/125) (hard); Mixture of Experts Load Balancing Loss; MoE with Shared Expert Forward Pass

*Optional, full path:* Mixture of experts (26); Training and Serving MoE at Scale (36)

### Week 27 (Jun 14): VAE and diffusion

**Diffusion: from DDPM to Flow Matching** (Mon foundations)

- Puzzles: ★ [Fade to static](https://www.deep-ml.com/intuition/fade-to-static)
- Math: ★ [The DDPM Objective: Per-Step KL and the Noise-Prediction Reparameterization](https://www.deep-ml.com/math-problems/246) (hard); Denoising Score Matching and Tweedie's Formula; Classifier and Classifier-Free Guidance; Flow Matching with Gaussian Probability Paths
- Problems: ★ [Forward Diffusion Process](https://www.deep-ml.com/problems/303) (medium); ★ [DDPM Noise Schedule (Linear Beta Schedule)](https://www.deep-ml.com/problems/395) (medium); Noise Prediction Loss for Diffusion Training; Implement DDPM Reverse Sampling Step; DDIM Deterministic Sampling Step; Classifier-Free Guidance for Conditional Diffusion; Conditional Flow Matching with Gaussian Paths

*Optional, full path:* Diffusion: from DDPM to flow matching (45)

### Week 29 (Jun 28): Optional recsys

**Continual Learning** (Mon foundations)

- Puzzles: ★ [Protect what matters](https://www.deep-ml.com/intuition/protect-what-matters)
- Math: ★ [Elastic Weight Consolidation: A Fisher-Weighted Leash](https://www.deep-ml.com/math-problems/265) (medium); Measuring Continual Learners: The Accuracy Matrix, BWT and FWT
- Problems: ★ [Catastrophic Forgetting on a Two-Task Linear Model](https://www.deep-ml.com/problems/1584) (easy); ★ [Diagonal Fisher Information and the EWC Penalty](https://www.deep-ml.com/problems/1586) (medium); Replay Buffers: Reservoir Sampling and a Class-Balanced Ring; Task Vectors, Task Arithmetic and TIES Merging

**Bandits** (Mon foundations)

- Puzzles: ★ [Try the unknown](https://www.deep-ml.com/intuition/try-the-unknown)
- Math: ★ [Multi-Armed Bandits: Regret and UCB](https://www.deep-ml.com/math-problems/61) (easy)
- Problems: ★ [Build a Multi-Armed Bandit Testbed](https://www.deep-ml.com/problems/542) (easy); ★ [Upper Confidence Bound (UCB) Action Selection](https://www.deep-ml.com/problems/162) (easy); Thompson Sampling for Bernoulli Bandits

*Optional, full path:* Continual learning (26)

## Bank: on Deep-ML but not in the plan

Not scheduled. Pick from these only if a target role asks for them (for example RL for robotics roles, GNNs for graph work, or time series for fintech).

| Concept | Path | Items |
| --- | --- | --- |
| Survival Analysis | Essentials | 4 |
| Beyond Linearity | Essentials | 5 |
| Anomaly Detection | Essentials | 3 |
| Time Series and Financial ML | Essentials | 5 |
| tinygrad and JAX | Essentials | 4 |
| Interpretability | Essentials | 6 |
| Monte Carlo and Temporal-Difference Learning | Essentials | 7 |
| n-step Methods and Eligibility Traces | Essentials | 2 |
| Function Approximation | Essentials | 3 |
| Planning and Dyna | Essentials | 2 |
| Deep RL | Essentials | 2 |
| Games and Search | Essentials | 3 |
| Graph Neural Networks | Essentials | 10 |
| Tensor Compilers | Essentials | 9 |
| AI Safety and Governance | Essentials | 5 |
| Beyond Linearity: Polynomials, Splines, Local Regression and GAMs | Everything | 13 |
| Research architectures: looped, latent and recurrent-depth transformers | Everything | 37 |
| Lattice deduction transformers | Everything | 18 |
| Byte-Level Models and Dynamic Chunking (H-Net) | Everything | 37 |
| From Tokens to Bytes: pretokenization, the prompt boundary and compute multipliers | Everything | 22 |
| Video, world models and latent actions | Everything | 50 |
| Monte Carlo and temporal-difference learning | Everything | 34 |
| Function Approximation: semi-gradient TD, tile coding, the deadly triad | Everything | 61 |
| Deep RL: DQN, replay, options and beyond | Everything | 25 |
| Games, search and self-play | Everything | 26 |
| RL systems, environments and sim-to-real | Everything | 34 |
| Graphs as matrices | Everything | 8 |
| Message passing and its limits | Everything | 11 |
| Node embeddings, link prediction and spectral filters | Everything | 15 |
| Serving at DeepSeek scale: load balancing, the KV store and disaggregation | Everything | 29 |
| CUDA intermediate: memory, warps, scans | Everything | 10 |
| CUDA pro: attention kernels | Everything | 4 |
| Graph IR, rewrites and symbolic index math | Everything | 16 |
| Views, movement ops and the scheduler | Everything | 13 |
| Codegen: loops, tiling and GPU mapping | Everything | 13 |
| Proxies, privacy, fairness and gates | Everything | 10 |
| Kinematics, rotations and filtering | Everything | 8 |

## SQL, pandas and algorithms (Everything only)

- SQL basics: 13 problems
- SQL intermediate: joins, windows, product metrics: 50 problems
- SQL hard: retention and streaks: 7 problems
- pandas: 8 problems
- Arrays, strings and two pointers: 36 problems
- Hashing, heaps, stacks and queues: 16 problems
- Linked lists, trees and tries: 20 problems
- Graphs, grids and dynamic programming: 41 problems
- Systems-style design drills: 37 problems

The full lists are on the Deep Path page under Everything, Parts 11 and 12.
