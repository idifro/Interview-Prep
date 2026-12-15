# Topic map

Everything you will learn in the 30 weeks, grouped by topic and subtopic instead of by week. It covers every chapter and subtopic of your Inference Engineering and Deep Learning syllabi, plus the plan's system design, DSA, MLOps, agents and FDE tracks. The weeks in brackets show where each block is scheduled; the Week by week tab and the 30-week tracker have the day-level detail.

**Depth key:** items without a tag are studied properly (notes, code or a build). Items tagged *(awareness)* are the syllabus items the gap analysis put on the skip list: know what they are and when they matter in one or two sentences, but don't spend study time on them.

## 1. Math foundations

### 1.1 Linear algebra (W2–W4)

- Vectors: geometric and algebraic view, add, scale, dot product, norms (L1, L2, Lp, infinity), cosine similarity, projection, vector difference, Euclidean distance and the law of cosines, orthogonal and orthonormal vectors (Q⁻¹ = Qᵀ), basis and span, cross product *(awareness)*
- Matrices: shapes, add, multiply, transpose, matrix as a linear transformation, identity, diagonal, symmetric and orthogonal matrices, Hadamard product vs matrix multiply, broadcasting
- Decompositions: determinant and inverse *(awareness)*, eigenvalues and eigenvectors, eigendecomposition (A = PDP⁻¹), SVD, PCA from SVD, low-rank approximation (the idea behind LoRA)
- ML connections: embeddings, feature vectors, similarity search, weight matrices, attention as matrix products

### 1.2 Calculus for ML (W4)

- Gradient as a vector, Jacobian, Hessian
- Chain rule in matrix form, backpropagation as matrix operations
- Computational graphs and autodiff

### 1.3 Probability and statistics (W1–W3)

- Conditional probability and Bayes' rule
- Distributions: Bernoulli, binomial, Poisson, normal
- Expectation, variance, covariance; Central Limit Theorem (simulated in NumPy)
- MLE vs MAP
- Hypothesis tests, p-values, confidence intervals
- A/B test design and pitfalls

### 1.4 Optimization (W5)

- Convex vs non-convex functions, loss landscape, saddle points and local minima
- First- and second-order optimality conditions, sharp vs flat minima
- Gradient descent, line search and learning-rate intuition, Newton's method
- SGD and mini-batch GD, momentum, Adam (derived), AdamW vs L2 regularization
- Learning-rate schedules (warmup, cosine decay), gradient clipping

## 2. Classical ML (W1–W6)

### 2.1 Regression and classification

- Linear regression: closed form, gradient descent, probabilistic view (MLE = MSE)
- Why linear regression fails for classification; sigmoid from the odds ratio
- Logistic regression as a probabilistic model, its MLE derivation, the decision boundary
- Softmax regression; how these connect to neural networks

### 2.2 Classical models

- SVM: margin, kernels, hinge loss
- Decision trees: Gini, entropy, splits
- Random forests: bagging, feature sampling
- Gradient boosting: GBDT, XGBoost intuition
- When classical beats deep learning (tabular data)

### 2.3 ML practice and metrics

- EDA and sklearn pipelines, missing data, scaling
- Data leakage: train/serve skew, target leakage
- Cross-validation: k-fold, stratified, time series
- Class imbalance: resampling, class weights
- Metrics: precision, recall, F1, ROC-AUC, PR-AUC, confusion matrix, and when each matters
- Bias-variance tradeoff; regularization (L1, L2, early stopping)

### 2.4 Recommendation systems (optional, W29)

- Collaborative filtering, matrix factorization, two-tower retrieval
- Ranking with GBDT or DLRM, candidate generation then ranking then re-ranking
- Cold start, NDCG and recall@k

## 3. Loss functions (one-page loss map, W6; each loss again in its home topic)

- What a loss is: objective, optimization target, link to MLE
- Regression: MSE, MAE, Huber, log-cosh
- Classification: cross-entropy, BCE, label smoothing, focal
- Margin and ranking: hinge, triplet, margin ranking
- Contrastive and SSL: InfoNCE / NT-Xent, BYOL and DINO, VICReg and Barlow Twins (overview)
- Divergences: KL, cross-entropy vs KL, JS, Wasserstein
- Detection and segmentation: IoU, GIoU, DIoU, Dice, Tversky
- Generative: reconstruction plus KL (ELBO), VQ, diffusion denoising and score
- Distillation: soft-target KL with temperature
- Choosing and combining losses: multi-term weighting, class weights, "the loss is the bug"

## 4. Deep learning foundations (W6, W10–W12)

- Perceptron; MLP and universal approximation
- Activations: ReLU, GELU, sigmoid, tanh, SiLU
- Forward pass in matrix form; backpropagation from scratch (checked against autograd)
- Vanishing and exploding gradients; weight init (Xavier, He)
- Batch normalization, layer normalization
- Dropout and MC dropout; residual connections

## 5. Computer vision

### 5.1 Classical image processing and camera geometry (W8–W9)

- Filters, Sobel and Canny edges, histograms, thresholding, morphology, color spaces
- SIFT, ORB, Hough transform
- Pinhole model, intrinsics and extrinsics, lens distortion, Zhang checkerboard calibration
- Homography (DLT plus RANSAC), projection and back-projection, epipolar geometry, stereo depth
- Exercise: calibrate an Axis camera and build a bird's-eye homography

### 5.2 CNNs and architectures (W10–W12)

- Why CNNs: equivariance, parameter sharing; convolution, kernels, filters, feature maps
- Padding, stride, dilation, pooling, receptive field
- LeNet, AlexNet, VGG, GoogLeNet / Inception, ResNet, DenseNet, MobileNet (depthwise separable), EfficientNet
- Inductive bias: CNN vs transformer

### 5.3 Image classification (W10–W12)

- Problem formulation, CNN classifiers, ViT classifiers, Swin
- Top-1 and top-5 accuracy, transfer learning

### 5.4 Object detection (W12–W13)

- Boxes plus classes; Faster R-CNN and the RPN
- YOLO internals, anchor-free heads (FCOS, CenterNet)
- DETR, RF-DETR
- Losses (focal, GIoU); NMS and its variants (Soft-NMS, NMS-free DETR)
- mAP and IoU by hand; CV coding: IoU and NMS in NumPy

### 5.5 Segmentation (W15)

- Semantic (FCN, DeepLab), U-Net
- Instance (Mask R-CNN), panoptic, Mask2Former
- SAM and SAM 2
- mIoU and Dice; CV coding: conv2d and bilinear resize in NumPy

### 5.6 Tracking and re-identification (W15–W16)

- Kalman-filter tracking, SORT, DeepSORT, ByteTrack
- Multi-camera re-identification

### 5.7 3D perception and your thesis (W17–W18)

- PointNet, PointNet++, sparse convolutions, BEV representations
- LiDAR panoptic segmentation and the PQ metric, open-vocabulary 3D (your LPS model)

## 6. Transformers and attention (W12, W19–W20)

### 6.1 Attention basics

- Problems with RNNs and CNNs, Bahdanau attention, attention as a soft lookup
- Self-attention, Q, K and V, scaled dot product (why √d), causal masking, dropout in attention
- Single-head limits, multi-head attention, the dimension trade-off
- Feed-forward network (GELU vs ReLU), residuals, layer norm, pre-norm vs post-norm, the complete transformer block

### 6.2 Tokens and positions

- Tokenization: word, character and subword; BPE (build one), WordPiece, SentencePiece
- Word embeddings (Word2Vec), the input embedding matrix
- Positional encodings: why they are needed, integer and binary, sinusoidal, learned, RoPE, ALiBi

### 6.3 Transformer families

- Original encoder-decoder: encoder, decoder, teacher forcing, autoregressive inference
- BERT (encoder-only): MLM, NSP, input format, base vs large, RoBERTa, ALBERT, DistilBERT
- GPT (decoder-only): next-token prediction, greedy, top-k and top-p sampling, GPT-1 to GPT-4 scaling, in-context learning, why decoder-only won
- Comparison of the three; why transformers scale; scaling laws (Chinchilla)

### 6.4 Attention efficiency

- KV cache (code one for a single layer), the O(n²) problem
- FlashAttention 1 to 3, linear attention
- GQA, MQA, MLA, sliding-window attention (Mistral)
- Research: Perceiver, non-parametric transformers *(awareness)*

## 7. Large language models (W19–W27)

### 7.1 LM foundations

- Perplexity, context window, sampling, beam search

### 7.2 Modern architectures

- LLaMA: RoPE, RMSNorm, SwiGLU; Mistral
- Mixture of experts (Mixtral): routing, load balancing
- Mamba and state-space models at concept level; RWKV *(awareness)*
- Small LLMs: Phi, Gemma, SmolLM, MobileLLM

### 7.3 Training LLMs

- Pretraining: next-token objective, data pipelines and deduplication, mixed precision, gradient accumulation and checkpointing; nanoGPT run
- SFT and instruction tuning: chat templates, loss masking, data quality
- RLHF (reward model plus PPO), DPO, Constitutional AI and RLAIF, GRPO, RL with verifiable rewards
- Scaling laws; model merging and task arithmetic
- New research: weight-space programming, deletion tuning (reading, W29)

### 7.4 Parameter-efficient fine-tuning

- Why PEFT; LoRA (rank, target modules), QLoRA, adapters
- Prefix tuning, prompt tuning, IA³; which to use

### 7.5 Evaluation and forgetting

- Held-out task sets, lm-evaluation-harness
- Catastrophic forgetting and how to measure it

## 8. RAG, prompting and agents

### 8.1 Prompting and context (W5–W6, W27)

- Prompt engineering, zero-, one- and few-shot, chain of thought
- Structured outputs, prompt caching, context-window budgeting, memory

### 8.2 RAG and vector search (W8–W9)

- RAG overview: retriever plus generator; chunking strategies, embedding models
- Hybrid search (BM25 plus dense), rerankers, query rewriting
- ANN index internals: HNSW, IVF-PQ, recall vs latency; vector DBs (FAISS, Pinecone, Weaviate)
- RAG evaluation: faithfulness, context recall, recall@k
- Graph RAG vs vector RAG, agentic RAG

### 8.3 Agents (W1–W27, Gap 2)

- The agentic loop, ReAct, tool use and function calling, stop conditions
- Planning, reflection and self-critique, agent memory, multi-agent systems
- MCP: tools, resources, prompts, JSON-RPC, transports, OAuth, tool poisoning
- Google ADK and A2A
- Harness engineering: loop, tool registry, context budget, compaction, subagents, permissions, retries
- Evals and observability: tracing, LLM-as-judge calibration, trajectory evals, failure modes
- Guardrails and sandboxing: prompt injection, allowlists, human in the loop, gVisor and Firecracker
- Deep agents, sub-agents, scheduled and event-triggered automations
- Voice agents: streaming STT, LLM and TTS, latency budget, barge-in
- Deploying agents: stateful services, checkpointing, queues, scaling

## 9. Reinforcement learning (W24)

- Foundations: agent, environment, reward, policy, MDP, V and Q functions, Bellman equations, exploration vs exploitation
- Algorithms: Q-learning, REINFORCE (policy gradient), advantage, actor-critic, PPO (clip objective); DQN and SAC *(awareness)*
- RL for LLMs: RLHF, DPO, reward modeling, GRPO
- RL for robotics and CV, RL for detection *(awareness)*

## 10. Self-supervised vision and VLMs

### 10.1 Representations and SSL theory (W16)

- What a representation is and what makes one good; invariance vs equivariance
- Measuring it: linear probe, k-NN
- The SSL landscape: signal axis, pretext vs downstream, architecture by method grid; iBOT bridge and the EBM lens *(awareness)*
- Collapse: complete vs dimensional, why BYOL, DINO and JEPA avoid it, centering and sharpening, Sinkhorn-Knopp; the spectral view *(awareness)*
- Global vs dense features: \[CLS\] vs patch tokens, outlier and artifact tokens, why they hurt geometry

### 10.2 Vision encoders and the DINO lineage (W12, W16)

- ViT, patch embeddings, MAE; MLP-Mixer *(awareness)*
- DINO to DINOv2 to DINOv3, registers, RoPE, multi-crop, SwiGLU, student-teacher with EMA and stop-grad
- DINOv3 losses and objective: DINO loss, iBOT loss, KoLeo, Gram anchoring, EMA teacher loop *(awareness)*

### 10.3 Contrastive learning and CLIP (W16)

- Contrastive core, InfoNCE, temperature
- CLIP, zero-shot transfer, limitations, ALIGN, SigLIP
- Open-vocabulary detection: Grounding DINO, OWL-ViT

### 10.4 Vision-language models (W18–W21, VLM project)

- Architecture families: dual-encoder, fusion, encoder-decoder, adapted LLM
- Connectors: linear, MLP projector, Q-Former, cross-attention resampler
- Visual tokenization: patch tokens, AnyRes and tiling, dynamic resolution
- Training recipe: alignment, then visual instruction tuning with LoRA
- Key models: Flamingo, BLIP-2, LLaVA, Qwen-VL, InternVL, GPT-4V and Gemini; unified architectures
- Tasks: VQA, captioning, grounding, OCR and documents, video
- Limits and evaluation: MMMU, MME, DocVQA

### 10.5 JEPA, world models and VLA

- JEPA foundations: latent vs pixel prediction, predictor plus latent z, link to BYOL and SimSiam *(awareness)*
- I-JEPA, V-JEPA and V-JEPA 2 (optional V-JEPA robotics stretch, W29); the JEPA zoo, C-JEPA and LeJEPA *(awareness)*
- Action-conditioned JEPA and world models: latent dynamics, planning in latent space, hierarchical JEPA *(awareness)*
- Vision-language-action: VLM to policy, SayCan and PaLM-E, RT-1 and RT-2, OpenVLA, π0, diffusion policy, VLA vs world models *(awareness)*

## 11. Generative models (W27, theory only)

- Autoencoders, latent space, denoising autoencoders
- VAE: ELBO, reparameterization, recon plus KL loss, posterior collapse, VQ-VAE
- Diffusion: forward and reverse process, Gaussian noise, schedules, denoising, DDPM, DDIM
- Classifier guidance and classifier-free guidance, latent diffusion, Stable Diffusion, text conditioning
- Score matching and the score-based link, ControlNet *(awareness)*

## 12. Inference engineering

### 12.1 Number formats and hardware (W5)

- FP32, FP16, BF16, FP8 (E4M3, E5M2), INT8, INT4, NF4
- Why quantization speeds inference: memory bandwidth, the roofline model, why decode is memory-bound
- How hardware runs it: INT8 GEMM with INT32 accumulate, VNNI, im2col, Tensor Cores, Hopper FP8

### 12.2 Quantization fundamentals (W5)

- Linear quantization: scale and zero-point
- Symmetric vs asymmetric, restricted range \[-127, 127\]
- Granularity: per-tensor, per-channel, per-group, per-token
- Which layers to quantize, BN folding, mixed precision
- Non-uniform quantization (log, k-means) and rounding schemes, HAQ and HAWQ *(awareness)*

### 12.3 PTQ and QAT (W5–W6)

- Calibration: MinMax, entropy (KL), percentile; dynamic vs static PTQ
- QAT: fake quantization, straight-through estimator
- PyTorch PT2E (the build path)
- Advanced PTQ (AdaRound, BRECQ, QDrop), advanced QAT (LSQ, PACT), FX mode *(awareness)*

### 12.4 Quantizing real models (W8–W12, W20, W22)

- Detection: YOLO and RT-DETR INT8, sensitive layers; segmentation quantization
- LLM weight-only: GPTQ, AWQ; SmoothQuant and activation outliers
- LLM ecosystem: bitsandbytes NF4, GGUF K-quants, KV-cache quantization, FP8
- QuIP#, AQLM, HQQ *(awareness)*

### 12.5 Fusion and debugging (W9)

- Conv-BN-ReLU fusion, requantization arithmetic
- Per-layer error diff, partial quantization (keep the worst layer in FP16)

### 12.6 Knowledge distillation (W6, W23)

- Logit KD: temperature, T² scaling, DKD
- Feature KD: FitNets, attention transfer
- Transformer KD: DeiT distillation token, DINO as self-distillation
- LLM and VLM KD: DistilBERT, TinyBERT, forward vs reverse KL, sequence-level KD, CLIP distillation
- RKD, ReviewKD, CRD, DML, self-distillation schemes, detection and segmentation KD, incremental learning (LwF, iCaRL, RF-DETR incremental), diffusion distillation *(awareness)*

### 12.7 Compilers and TensorRT (W5–W9)

- Eager vs torch.compile vs torch.export; ONNX and ONNX Runtime
- TensorRT: builder, ONNX parser, trtexec, Python API, Torch-TensorRT
- INT8 in TensorRT: implicit vs explicit (QDQ), Model Optimizer
- Dynamic shapes and optimization profiles; real CV models
- Custom plugins: when one is needed *(awareness for writing one)*
- TensorRT-LLM (optional in the VLM project)

### 12.8 Triton Inference Server (W8–W9)

- Model repository, backends, config.pbtxt, instance groups
- Dynamic batching and sequence batching
- Ensembles and BLS
- perf\_analyzer and model\_analyzer; KServe (see 13)

### 12.9 DeepStream (W8–W12)

- GStreamer basics, nvstreammux, nvinfer, metadata probes
- YOLO custom parser, nvtracker (ByteTrack), multi-camera pipelines, Prometheus metrics
- DLA *(awareness, Jetson only)*

### 12.10 LLM serving (W22–W25)

- Prefill vs decode and why each is compute- or memory-bound
- KV cache: size math, paged, prefix caching, quantization, offload
- Continuous batching, chunked prefill, prefill-decode disaggregation
- Speculative decoding: draft models, Medusa, EAGLE, acceptance-rate math
- FlashAttention, GQA, MQA and MLA from the serving side
- Parallelism for serving: TP, PP, EP, SP; TP vs more replicas
- Engines: vLLM, SGLang (RadixAttention), TensorRT-LLM, TGI, llama.cpp, Ollama
- Metrics: TTFT, TPOT, ITL, goodput, the latency-throughput Pareto curve
- VLM serving, GPU choice, cost per 1,000 requests, token-based rate limiting

### 12.11 CUDA and profiling (W24–W25)

- CUDA execution model, memory hierarchy, coalescing, streams
- Nsight Systems (one trace of the ViT); OpenAI Triton (one fused-softmax kernel); cuBLAS
- Deep Nsight Compute, CUTLASS *(awareness)*

### 12.12 Distributed training (W25–W26)

- Data parallel, DDP, ring all-reduce communication math (run DDP on 2 processes)
- ZeRO stages 1 to 3, FSDP, mixed precision
- Megatron tensor parallel, GPipe and the 1F1B pipeline bubble
- MoE and expert parallel, context parallel, 3D parallelism
- Activation checkpointing and offload, NCCL basics, MFU math
- DeepSpeed and Megatron configuration, stragglers *(awareness)*

### 12.13 Benchmarking and edge (W5, all Gap 1 builds)

- Benchmark method: warmup, CUDA sync, percentiles, coordinated omission; the model-serving-bench table
- Jetson, power modes, edge debugging *(awareness)*

## 13. MLOps and production ML (Gap 1, W1–W30)

- Serving basics: latency vs throughput, p50 and p99, batching, backpressure, async FastAPI, Locust load tests
- Docker (multi-stage builds), GitHub Actions CI, testing model services
- Ray Core, Ray Serve autoscaling and composition, Ray Data batch inference; TorchServe basics
- Kubernetes and AKS: Deployments, Services, Ingress, requests and limits, HPA, GPU scheduling, node pools
- KServe and Knative: InferenceService, scale-to-zero, cold starts, canary splits
- MLflow tracking and registry aliases, drift detection (Evidently), Prometheus and Grafana
- Spark, Delta Lake, Databricks jobs; debugging a live service from logs, traces and metrics
- Capstone: end-to-end AKS deployment with CI/CD and autoscaling

## 14. System design

### 14.1 Distributed systems fundamentals (W1–W13, with DDIA)

- Latency numbers, throughput, CAP and PACELC, consistency models; relational, document, graph and vector data models
- Replication: leader-follower, multi-leader, leaderless, quorums, replication lag
- Partitioning: hash, range, consistent hashing, hot keys, rebalancing, secondary indexes
- Transactions and isolation levels, 2PC, sagas, idempotency, Raft consensus
- Caching (cache-aside, write-through, eviction, invalidation, stampede); queues and streams (at-least-once, ordering, DLQs, backpressure)
- Storage engines (B-tree vs LSM, column stores), batch and stream processing
- Load balancing, rate limiting, retries with jitter, circuit breakers; metrics, logs, traces, SLOs
- Azure mapping for each: SQL, Cosmos DB, AI Search, Redis, Service Bus, Event Hubs, Databricks, Front Door, API Management, Monitor

### 14.2 Classic problems (W1–W13)

- URL shortener, rate limiter, chat app, news feed, notification system, distributed cache, web crawler, video upload, payment system, search autocomplete, ride matching, key-value store

### 14.3 ML system design (W15–W25)

- Real-time CV for 100 store cameras, visual product search, RAG over 10M documents, Graph RAG over legal documents, multi-tenant LLM serving, predictive maintenance, fraud call detection, sandbox platform for coding agents, recommendations with a feature store, voice agent platform
- Cost and capacity math: GPUs from QPS and latency, tokens per second per GPU, cost per 1,000 requests, storage per month
- Answer format: requirements and scale, API, data model, high-level design, deep dive, bottlenecks, cost, monitoring

## 15. DSA, algorithms and coding rounds

### 15.1 NeetCode 150 (5 a week, W1–W30)

- Arrays and hashing, two pointers, sliding window, stack, binary search, linked list, trees, tries, heaps, backtracking, graphs, advanced graphs, 1-D DP, 2-D DP, greedy, intervals, math and bit manipulation; redo misses and timed sets

### 15.2 Algorithms to explain without notes

- Merge sort, quick sort, BFS, DFS, Dijkstra, topological sort, union-find, binary search on the answer, top-k with heaps

### 15.3 SQL (2 a week)

- LeetCode SQL 50, then DataLemur and StrataScratch: joins, window functions, CTEs, group-by edge cases

### 15.4 ML coding (Deep-ML core items by topic, about 8 a week; see the Deep-ML map tab)

- NumPy from scratch: linear and logistic regression, k-means, KNN, a decision tree split, softmax and cross-entropy
- PyTorch: MLP with manual backprop, a custom loss, multi-head attention, a transformer block, a training loop with early stopping
- CV: IoU, NMS, conv2d, bilinear resize, a tiny ResNet block
- LLM: BPE tokenizer, top-k and top-p sampling, KV cache for one attention layer

## 16. Software craft, LLD and Python (W1–W23)

- Testing (pytest, fixtures, mocking LLM calls, Hypothesis, coverage), typing (mypy or pyright strict, Pydantic, Protocols), code review, project hygiene (uv, ruff, pre-commit, structured logging)
- Async Python: event loop, gather with a semaphore, timeouts, retries with backoff and jitter
- Profiling and optimization: cProfile, line\_profiler, py-spy, torch profiler, vectorization, Numba
- Python depth: generators and iterators, decorators and context managers, asyncio, GIL and threads vs processes, memory and profiling, typing and dataclasses
- LLD problems: parking lot, LRU cache with TTL, token-bucket rate limiter, elevator, vending machine, logger, pub-sub broker, in-memory file system, task scheduler, expense splitter, library management, board game

## 17. FDE and interview skills (W1–W30)

- FDE customer cases: discovery questions, success metric, 4-week pilot scope, phased plan, data and security risks, ROI, first demo (10 cases)
- Timed builds: RAG demo, people counting, MCP agent with evals, analytics agent from messy data, a surprise problem
- Behavioral: 14 STAR stories, three deep-dive sheets (LPS and DeepStream, serving benchmark and VLM, Honda agent), GenAI, CV and FDE intros, company prep
- Papers: ReAct, Reflexion, Attention Is All You Need, Lost in the Middle, ResNet, ViT, DETR, PointNet++, CLIP, PagedAttention, ZeRO, LoRA, deletion tuning
