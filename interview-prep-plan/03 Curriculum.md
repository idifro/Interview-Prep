# Curriculum

Everything you study, in one place: the gap analysis, the interview fundamentals, the curriculum tracks, and the Gap 1 and Gap 2 modules. The 30-week tracker says which part runs each week. Weeks 7, 14, 21 and 28 are buffer weeks with no new topics, so the week ranges below skip them.

## Gap analysis

Your breadth is a strength for FDE roles, but GenAI and CV interviewers will probe depth in two places: how you serve models at scale, and the agent stack that has moved fast in 2025 and 2026. Your IISc final-year project is the LPS model: annotation-free, open-vocabulary LiDAR panoptic segmentation built from foundation-model pseudo labels. The ViT optimization work is a separate, earlier project.

| Area | What you already have | What interviewers will probe | Gap |
| --- | --- | --- | --- |
| Model optimization | ViT pruning and distillation (-49% latency, -29% FLOPs) | INT8 calibration, accuracy vs latency tradeoff, ONNX export issues, measured p50/p99 on real hardware | Small: deepen and add numbers |
| Model serving | Databricks endpoints, FastAPI APIs, Docker | Triton, dynamic batching, GPU utilization, Ray Serve, TorchServe, concurrency and backpressure | Large |
| Scaling on Kubernetes | Kubernetes listed in skills only | HPA, GPU node pools, KServe, Knative scale-to-zero, canary rollouts, cold starts | Large |
| MLOps | Databricks registry, retraining, Azure DevOps CI/CD, MLflow | Drift monitoring, model versioning and rollback design, feature stores, observability | Small: reframe |
| LLM serving | None on resume | vLLM, KV cache, continuous batching, quantized LLMs, rate limiting, cost per token | Large |
| CV in production | Smart store (patented), JKFenner retrieval, Viper lidar tool | Throughput per camera stream, edge vs cloud, tracking, DeepStream | Medium: no scale numbers |
| Agents | Agentic RAG, LangGraph multi-agent travel system, Graph RAG, MCP named in a bullet | ReAct loop internals, MCP protocol details, ADK and A2A, harness design, agent evals | Medium |
| Harness engineering | None | Context management, tool permissions, sandboxing, subagents, retries, traces | Large |
| LLM fundamentals | Transformers in theory list | KV cache math, LoRA and QLoRA fine-tuning, DPO, tokenization | Medium: fine-tuning is missing from your list |
| RAG at scale | Agentic RAG and Graph RAG at work | Chunking, hybrid search, rerankers, ANN index choice, RAG evals | Medium: no measured RAG evals |
| Distributed training | None | DDP, FSDP, ZeRO, tensor and pipeline parallelism, mixed precision | Large for GenAI roles |
| Low-level design and Python depth | Python in every project | Class design, concurrency, asyncio, GIL, profiling | Medium: never practiced as a round |
| Data engineering and debugging | Databricks pipelines at work | Spark, Delta Lake, diagnosing a broken service live | Small: show it in a repo |
| FDE customer skills | Client work at MHP | Discovery, scoping, phased plan, ROI, working under time pressure | Medium: no practice cases |
| CV depth and 3D | Smart store, LPS thesis | Detection internals, tracking, re-ID, point clouds, PQ | Medium: refresh the thesis |

## Interview fundamentals: DSA, ML coding, design rounds, behavioral

These rounds decide product-company loops, so they get fixed slots and never get skipped for project work.

### DSA and algorithms (5 NeetCode and 2 SQL a week)

- [ ] NeetCode 150 in topic order: arrays and hashing, two pointers, sliding window, stack, binary search, linked list, trees, tries, heaps, backtracking, graphs, 1-D and 2-D DP, greedy, intervals, bit manipulation. At 5 a week you cover about 120 by Week 27, then redo misses and do timed sets
- [ ] Algorithms to explain without notes: merge and quick sort, BFS and DFS, Dijkstra, topological sort, union-find, binary search on the answer, top-k with heaps
- [ ] SQL: LeetCode SQL 50, then DataLemur and StrataScratch (joins, window functions, CTEs, group-by edge cases)
- [ ] Rule: if a problem takes 25 minutes and you're still stuck, read the solution, then re-solve it from scratch 3 days later

### ML coding (Deep-ML core items, about 8 a week; see the Deep-ML map tab)

- [ ] From scratch in NumPy: linear and logistic regression with gradient descent, k-means, KNN, a decision tree split, softmax and cross-entropy
- [ ] In PyTorch: an MLP with manual backprop checked against autograd, a custom loss, multi-head attention, a transformer block, a training loop with early stopping
- [ ] CV coding (Weeks 13 and 15): IoU and NMS, 2-D convolution and bilinear resize in NumPy, a tiny ResNet block
- [ ] LLM: a BPE tokenizer, top-k and top-p sampling, a KV cache for one attention layer
- [ ] Time yourself at 30 to 40 minutes per problem, as in real rounds

### ML breadth questions (10 a day from Week 4)

- [ ] Rapid-fire theory screens: bias-variance, regularization, batch norm vs layer norm, optimizers, class imbalance, metrics, attention cost, overfitting fixes, CV and LLM basics. Added from the syllabus review: Xavier and He init, vanishing gradients, activations, perplexity and beam search, RoPE vs ALiBi, GQA vs MQA, MoE routing, PEFT variants, roofline, symmetric vs asymmetric quantization, PTQ vs QAT, KD temperature, TTFT vs TPOT, MFU
- [ ] Answer out loud in under a minute each; keep a list of the ones you missed and redo them on buffer weeks

### Low-level design and Python depth (30 min, Weeks 3 to 23)

Senior loops often include an object-oriented design round or a Python deep dive. One problem a week, written as working code with tests.

- [ ] LLD problems: parking lot, LRU cache with TTL, thread-safe token-bucket rate limiter, elevator system, vending machine (state pattern), logger with pluggable sinks, pub-sub message broker, in-memory file system, task scheduler with retries, expense splitter, library management, extensible board game
- [ ] Python topics: generators and iterators; decorators and context managers; asyncio event loop and tasks; GIL, threads vs processes; memory and profiling; typing, dataclasses and Pydantic
- [ ] For each LLD problem: requirements, classes and interfaces, one design pattern you can name, concurrency concerns, tests

### System design (Thursday reading, Friday problem)

- [ ] Weeks 1 to 13: the distributed systems track below, with one classic problem each Friday: URL shortener, rate limiter, chat app, news feed, notification system, distributed cache, web crawler, video upload, payment system, search autocomplete, ride matching, a key-value store
- [ ] Weeks 15 to 25: ML system design, one per Friday:
  1. Real-time CV inference for 100 store cameras (your smart store)
  2. Visual product search over 1,800 classes (your JKFenner project)
  3. RAG over 10 million enterprise documents
  4. Graph RAG over legal documents (your IntelliCoreNext work)
  5. Multi-tenant LLM serving with rate limits and cost tracking
  6. Predictive maintenance with retraining and drift detection (ADNOC)
  7. Real-time fraud call detection (your fraud call detector)
  8. Sandbox platform for coding agents
  9. Recommendation system with a feature store
  10. Voice agent platform for a car dealer network (your Honda agent)
- [ ] Weeks 26 to 30: one full mock system design round each Friday
- [ ] Cost and capacity math in every answer: GPU count from QPS and latency, tokens per second per GPU, cost per 1,000 requests, storage per month. Drilled on Week 27 and in D10
- [ ] Sources: [designed-to-scale](https://designed-to-scale.vercel.app/), *DDIA*, *ML System Design Interview*, Hello Interview, system-design-primer
- [ ] Format every answer the same way: requirements and scale, API, data model, high-level design, deep dive, bottlenecks, cost, monitoring

### FDE customer cases (every other content week, Weeks 8 to 29)

FDE loops test whether you can walk into a customer and leave with a plan. Write each case as a one-page doc, then present it out loud in 15 minutes.

- [ ] Ten cases: a bank's KYC document agent; predictive maintenance on 500 machines; shelf analytics from existing CCTV; contract Q&A with citations for a law firm; insurance claims triage; a voice agent for a car dealer network; telecom fraud call detection; clinical note summaries under strict PII rules; invoice extraction at 1 million documents a month; an internal coding agent for a SaaS company
- [ ] For each: discovery questions, success metric, scope for a 4-week pilot, phased plan, data and security risks, ROI estimate, what you would demo first

### Timed builds (Weeks 6, 11, 16, 20 and 29)

FDE and applied-AI loops often include a take-home or a live build. Each one is 3 hours on a timer, deployed and written up.

- [ ] Build 1: a deployed RAG demo over a public dataset
- [ ] Build 2: people counting from a video, with an API and a dashboard
- [ ] Build 3: an agent with one MCP tool and a 10-case eval set
- [ ] Build 4: messy CSVs and PDFs to a working analytics agent
- [ ] Build 5: a random problem picked on the day

### Behavioral and company prep

- [ ] 8 STAR stories by Week 4, 14 by Week 10, mapped to leadership themes: ownership, conflict, failure, ambiguity, influence without authority, customer obsession, mentoring
- [ ] Project deep-dive sheets: LPS and DeepStream (Week 12), serving benchmark and VLM project (Week 21), Honda agent (Week 27). Each sheet has the problem, architecture, numbers, tradeoffs, what failed and what you would do next
- [ ] 2 hours of company prep before any onsite: product, recent launches, values, likely questions, and your questions for them

## Curriculum tracks

These tracks hold every topic you asked for, in learning order. Do each exercise in a Jupyter notebook or repo so it doubles as interview evidence, and add new resources to the Resource tracker tab.

### A. Math and classical ML (Mon, Weeks 1 to 6)

- [ ] Probability: Bayes, common distributions, expectation and variance, CLT, MLE vs MAP
- [ ] Statistics: hypothesis tests, p-values, confidence intervals, A/B test design and pitfalls
- [ ] One notebook per model, written from scratch in NumPy and then compared with sklearn: linear regression (closed form and gradient descent), logistic regression, SVM (margin, kernels), decision tree (Gini, entropy), random forest, gradient boosting
- [ ] EDA and sklearn pipelines: missing data, leakage, scaling, cross-validation, imbalanced data, metrics (precision, recall, ROC-AUC, PR-AUC)
- [ ] Losses and intuition: MSE, MAE and Huber, cross-entropy, label smoothing, focal, contrastive (InfoNCE), triplet, hinge, KL vs cross-entropy, IoU and Dice, the KD loss, written up as a one-page loss map; bias-variance, regularization, learning rate effects. **Linear algebra and optimization (Weeks 2 to 6, new):** norms and projection, eigenvalues, SVD, PCA from SVD, low-rank approximation (the idea behind LoRA); Jacobian, backprop in matrix form, autodiff; momentum, Adam and AdamW derived, warmup and cosine schedules, gradient clipping; Xavier and He init, vanishing and exploding gradients, ReLU, GELU and SiLU

### B. Computer vision (Mon, Weeks 8 to 18)

- [ ] Image processing basics: convolution, filters, Sobel and Canny edges, histograms, thresholding, morphology, color spaces, SIFT and ORB, Hough transform
- [ ] Camera geometry: pinhole model, intrinsics and extrinsics, lens distortion, calibration, homography (DLT with RANSAC), projection, epipolar geometry, stereo depth
- [ ] Exercise: calibrate one Axis camera with a checkerboard, then compute a homography to a bird's-eye view of the floor (reuse it in the smart store)
- [ ] Architectures that shaped CV, each implemented in PyTorch on CIFAR-10 with one line on why it worked: LeNet, AlexNet (ReLU, dropout), VGG (depth with 3x3), GoogLeNet (inception), ResNet-18 (residuals), DenseNet, MobileNet and EfficientNet (efficiency)
- [ ] The move to transformers: ViT from scratch, DETR (CNN encoder plus transformer decoder), Swin, CLIP, SAM, DINOv2
- [ ] Detection depth (Week 13): YOLO internals, anchor-free heads (FCOS), Faster R-CNN, RF-DETR, mAP and NMS by hand plus NMS variants (Soft-NMS, NMS-free DETR), IoU losses
- [ ] Segmentation and tracking (Week 15): U-Net, Mask R-CNN, Mask2Former; SORT, DeepSORT, ByteTrack
- [ ] Foundation models and re-ID (Week 16): CLIP and SigLIP, open-vocabulary detection (Grounding DINO, OWL-ViT), SAM and SAM 2, DINOv2 to DINOv3 and registers; SSL collapse and how DINO avoids it, linear probe and k-NN evaluation; multi-camera re-identification
- [ ] 3D perception (Week 17): PointNet, PointNet++, sparse convolutions, BEV representations
- [ ] Thesis revision (Week 18): LiDAR panoptic segmentation, panoptic quality (PQ), open-vocabulary 3D. Interviewers will ask about your LPS model, so be able to whiteboard it

**Track B and E bridge: the VLM invoice project (weekends, Weeks 18 to 21).** It carries your ViT optimization work into vision-language models: LoRA fine-tune Qwen2.5-VL-3B (or PaliGemma 2) on public invoice and receipt data, quantize it with AWQ or GPTQ and FP8, serve it on vLLM, and publish accuracy against latency, memory and cost. Learn as you build: how a VLM joins a vision encoder to an LLM (patch tokens, projector, dynamic resolution), connector types (MLP projector, Q-Former, cross-attention resampler), the lineage from Flamingo and BLIP-2 to LLaVA, Qwen-VL and InternVL, VLM benchmarks (MMMU, DocVQA), what LoRA changes in each part, and why INT4 can hurt small dense text. Full steps are in Proof of work.

**Optional stretch after it ships (Week 29): V-JEPA for robotics.** Read the V-JEPA paper, then put a small action head on frozen V-JEPA features to predict robot joint angles and evaluate it in MuJoCo. Skip it if anything core is behind.

### C. LLMs, from how they work to inference engines (Mon, Weeks 19 to 27)

1. How LLMs work: BPE, WordPiece and SentencePiece tokenization, embeddings, positional encodings (sinusoidal, RoPE, ALiBi), attention, encoder-decoder vs BERT vs decoder-only and why decoder-only won, perplexity and beam search. Build GPT with Karpathy's nanoGPT. Modern architecture parts: LLaMA (RMSNorm, SwiGLU, RoPE), GQA, MQA and sliding-window attention, MoE (Mixtral, routing, load balancing), Mamba at concept level
2. Pretraining and self-supervised learning: next-token prediction, masked modeling, contrastive learning, MAE and JEPA, scaling laws
3. Post-training stages: RL basics first (MDP, policy gradient, advantage, actor-critic, PPO clip objective), then SFT, RLHF (reward model plus PPO), DPO, Constitutional AI, RL with verifiable rewards (GRPO, and why it drops the critic)
4. Fine-tuning at each stage: full vs LoRA and QLoRA, instruction tuning, when to fine-tune vs prompt vs RAG
5. KV cache and attention cost: cache size math, how GQA and MQA shrink it, FlashAttention, quantization
6. Inference internals: read the nano-vllm code (paged KV cache, continuous batching scheduler), then run speculative decoding and prefix caching on vLLM (Gap 1, D11). Reading only, no engine rewrite
7. Distributed training (Weeks 25 to 26): data parallel, DDP and ring all-reduce communication math, FSDP, ZeRO stages, mixed precision, tensor and pipeline parallelism (GPipe and the 1F1B bubble), MoE and expert parallel, 3D parallelism, gradient checkpointing, NCCL basics, MFU math; run DDP on 2 processes
8. Prompting and cost (Week 27): structured outputs, few-shot, chain of thought, prompt caching; cost and capacity math. Generative models, theory only: autoencoders and VAE (ELBO, reparameterization, VQ-VAE), diffusion (DDPM, DDIM, classifier-free guidance, latent diffusion)
9. Agents: sub-agent calling from a parent agent, MCP, automations (scheduled and event-triggered agents), agent design patterns. Gap 2 covers the builds
10. Research frontier (Week 29, reading only): weight-space programming, deletion tuning and model merging, covered in track E

### D. Software craft (applied in every repo; Gap 1 modules D1 and D2)

Product companies read your code. Each proof-of-work repo should pass this checklist before you post it.

- [ ] **Testing:** pytest, fixtures, parametrize, mocking external APIs and LLM calls, property-based tests with Hypothesis, coverage, test-driven development on one service
- [ ] **Typing:** type hints everywhere, mypy or pyright in strict mode, Pydantic models at boundaries, Protocols and generics
- [ ] **Code review:** read Google's engineering practices guide on code review; review your own PRs every Sunday with a checklist (naming, error handling, tests, complexity); open one PR to an open-source repo you use
- [ ] **Async Python:** event loop, asyncio.gather with a semaphore, timeouts, retries with backoff and jitter, httpx async client, async FastAPI endpoints, never blocking the loop; threads vs processes vs asyncio and the GIL
- [ ] **Optimization:** profile first (cProfile, line\_profiler, py-spy, torch profiler), then better algorithms and data structures, NumPy vectorization, lru\_cache, generators, Numba for hot loops
- [ ] **Project hygiene:** uv and pyproject.toml, ruff for lint and format, pre-commit hooks, structured logging, config through environment variables, clear error types
- [ ] Exercise: profile one slow function and make it 10x faster in 3 benchmarked steps
- [ ] Exercise: fetch 1,000 URLs with threads, then with asyncio, a concurrency limit and retries; compare time and memory

**Repo checklist:** README with architecture diagram and demo GIF, Dockerfile, tests above 70% coverage, types checked, GitHub Actions CI (lint, type check, test, build), `.env.example`, license.

### E. Training and fine-tuning (Mon, Weeks 19 to 27; weekend project in Weeks 22 to 25)

This closes the biggest GenAI resume gap: you will have trained, fine-tuned, aligned and served a model yourself.

**Topics, in order**

1. Pretraining: next-token objective, data pipelines and deduplication, scaling laws, mixed precision, gradient accumulation and checkpointing
2. Self-supervised learning beyond LLMs: masked modeling, contrastive learning, MAE, JEPA
3. Supervised fine-tuning and instruction tuning: chat templates, loss masking, data quality over quantity
4. Parameter-efficient fine-tuning: LoRA, QLoRA, adapters; choosing rank and target modules; one comparison table with prefix tuning, prompt tuning and IA³
5. Preference and RL post-training: RLHF (reward model plus PPO), DPO, GRPO and RL with verifiable rewards
6. Distillation from a large model into a small one: forward vs reverse KL, sequence-level KD, DistilBERT and TinyBERT (builds on the Week 6 KD cheat sheet)
7. Evaluation and forgetting: held-out task sets, lm-evaluation-harness, catastrophic forgetting and how to measure it
8. Model merging and task arithmetic
9. New research (Nov 2026, reading only):
   - **Weight-space programming** (MIT CSAIL blog post, early results, not peer reviewed): a frontier LLM reads a network's raw weights and edits them from a plain-language goal, with no gradient descent. Editing 0.016% of Qwen3.5-0.8B's weights lifted GSM8K from 13.8% to 67.1%. Logs are public. [DataCamp summary](https://www.datacamp.com/blog/weight-space-programming)
   - **Deletion tuning** ("The Surprising Effectiveness of Deleting Weights in LLM Post-Training", NYU and University of Calgary, arXiv 2611.10866): freeze the model and learn a binary mask that zeroes under 0.05% of gate-projection weights. On Qwen3-30B-A3B it matched full fine-tuning on math (58.54% vs 58.43%) with a 29.6 MB adapter, and it forgot less than full fine-tuning or LoRA under GRPO. Code is public. [Paper](https://alphaxiv.org/abs/2611.10866)

**Resources:** Sebastian Raschka's *Build a Large Language Model (From Scratch)*, Stanford CS336, Hugging Face LLM course and TRL docs, Unsloth docs for QLoRA on small GPUs, Chip Huyen's *AI Engineering* (fine-tuning chapters).

**Practice** (all fit your 6 GB A3000 with small models)

- [ ] Train a tiny GPT with nanoGPT on a small text corpus; plot loss vs tokens
- [ ] SFT a 0.5B model with TRL on an instruction dataset; compare before and after on 50 prompts
- [ ] QLoRA a 1.5B model with Unsloth; try ranks 8, 16 and 64 and record accuracy and memory
- [ ] DPO on a small preference dataset; measure win rate with a judge
- [ ] Optional: reproduce deletion tuning at small scale (a gate-projection mask on a 0.5B model) only if you have spare time

**Project: legal reference extractor LLM** (builds on your IntelliCoreNext NER work, using public legal text such as EUR-Lex, never client data)

- [ ] Build a labeled set of legal references from public documents
- [ ] QLoRA fine-tune a 1.5B model to output references as JSON; compare precision and recall with a fine-tuned NER baseline
- [ ] DPO pass on its mistakes; measure forgetting on a general benchmark
- [ ] Serve it with vLLM (Gap 1, D10), track runs in MLflow, publish the repo and a LinkedIn post with the comparison table

### F. Distributed systems (Thu, Weeks 1 to 13)

This is the base for every system design round. Each 2-week module pairs *DDIA* chapters with one hands-on exercise, and the table shows how each idea is used in design and which Azure service does it. Practice question sets come later, once the modules are done.

| Module | Topics | Role in system design | On Azure | Exercise |
| --- | --- | --- | --- | --- |
| DS1, Weeks 1 to 2 | Latency numbers, throughput, CAP and PACELC, consistency models; relational, document, graph and vector data models (*DDIA* ch. 1 to 2) | Back-of-envelope sizing; choosing a database | Azure SQL, PostgreSQL Flexible Server, Cosmos DB, Azure AI Search | Size storage and QPS for a RAG system over 10 million docs |
| DS2, Weeks 3 to 4 | Replication: leader-follower, multi-leader, leaderless, quorums, replication lag (ch. 5) | Read scaling, availability, failover | Cosmos DB multi-region writes and its 5 consistency levels, SQL geo-replication | Run Postgres with a read replica in Docker; measure lag |
| DS3, Weeks 5 to 6 | Partitioning: hash, range, consistent hashing, hot keys, rebalancing, secondary indexes (ch. 6) | Scaling writes and storage | Cosmos DB partition keys, Event Hubs partitions | Implement consistent hashing in Python; show key movement when a node is added |
| DS4, Weeks 8 to 9 | Transactions and isolation levels, 2PC, sagas, idempotency; consensus and leader election with Raft (ch. 7 and 9) | Payments, bookings, exactly-once effects | Service Bus sessions and transactions, Durable Functions for sagas | Build a saga with compensation for a travel booking flow |
| DS5, Weeks 10 to 11 | Caching (cache-aside, write-through, eviction, invalidation, stampede); queues and streams (at-least-once, ordering, dead-letter queues, backpressure) (ch. 11) | Latency, decoupling, smoothing spikes | Azure Cache for Redis, Service Bus, Storage Queues, Event Hubs (Kafka API) | Put Redis in front of your FastAPI service and a queue behind it; load test both |
| DS6, Weeks 12 to 13 | Storage engines (B-tree vs LSM, column stores), batch and stream processing (ch. 3, 10, 11); load balancing, rate limiting, retries with jitter, circuit breakers; metrics, logs, traces, SLOs | Analytics pipelines, resilience, operating at scale | Databricks, Stream Analytics, Load Balancer, Application Gateway, Front Door, API Management, Azure Monitor and Application Insights | Add a token-bucket rate limiter and a circuit breaker to a service; build a Grafana or App Insights dashboard |

By Week 13 you should be able to draw any classic design and say which Azure service you would use for each box and why.

### G. Recommendation systems (optional, Week 29)

- [ ] Collaborative filtering, matrix factorization, two-tower retrieval, ranking with GBDT or DLRM, candidate generation then ranking then re-ranking, cold start, NDCG and recall@k
- [ ] Exercise: MovieLens two-tower model in PyTorch, served with FAISS nearest-neighbor search

### H. Practice apps (touch each every week or two)

| Skill | Practice with |
| --- | --- |
| Coding | NeetCode 150, LeetCode, Deep-ML (ML coding problems) |
| SQL | LeetCode SQL 50, DataLemur, StrataScratch |
| Git and GitHub | Learn Git Branching, GitHub Skills; open one PR to an open-source repo you use (LangGraph, vLLM, an MCP server) |
| Docker | Docker's official get-started guide, KodeKloud labs; write multi-stage Dockerfiles for each Gap 1 service |
| APIs | FastAPI tutorial; design a REST API with versioning, pagination and errors for the finance dashboard |
| System design | designed-to-scale, Hello Interview, ByteByteGo |

### I. Books, in reading order

| Book | When | Why |
| --- | --- | --- |
| *Designing Machine Learning Systems*, Chip Huyen | Weeks 1 to 6 | ML system design vocabulary |
| *Machine Learning System Design Interview*, Ali Aminian and Alex Xu | Weeks 8 to 16 | Problem-by-problem practice |
| *Designing Data-Intensive Applications*, Martin Kleppmann | Weeks 1 to 13, with track F | Distributed systems depth |
| *AI Engineering*, Chip Huyen | Weeks 17 to 23 | Evals, RAG, agents, fine-tuning |
| *Inference Engineering*, Philip Kiely | Weeks 22 to 27 | LLM serving depth for Gap 1 |
| *The Pragmatic Programmer* | Sundays, all 30 weeks | Code craft habits |

### J. Interview skills

- [ ] Three 3-minute intros and CARL cards: Resume & intros tab
- [ ] 14 STAR stories and 3 deep-dive sheets (see Behavioral and company prep above)
- [ ] 1 mock a week from Week 8, 2 a week from Week 17: alternate coding, ML system design and project deep dives
- [ ] Papers, one every 2 weeks, tied to that week's topic: ReAct, Reflexion, Attention Is All You Need, Lost in the Middle, ResNet, ViT, DETR, PointNet++, CLIP, PagedAttention, ZeRO, LoRA, deletion tuning

## Gap 1: Production ML deployment and system design

Thirteen 2-week modules: learn on Wednesdays, build on Saturdays. Everything lands in one flagship repo, `model-serving-bench`, with an XGBoost model and your ViT served every way below and one benchmark table of latency, throughput, GPU memory and cost. Use small models and FP16/INT8 on your 6 GB A3000, run Kubernetes locally with kind, and use AKS only on the weekends you need it, then delete the cluster.

**D1, Weeks 1 to 2: Serving basics and async**

- [ ] Learn: latency vs throughput, p50/p99, batching, backpressure, async FastAPI (*Designing ML Systems*, ch. 7)
- [ ] Build: FastAPI + Pydantic service for the XGBoost model with timeouts, retries and structured errors; Locust load test at 10, 50 and 200 users

**D2, Weeks 3 to 4: Docker, CI and tests for ML services**

- [ ] Learn: multi-stage Docker builds, image size, GitHub Actions, testing model services
- [ ] Build: Dockerize D1, add pytest and type checks, and a CI pipeline that builds and pushes the image

**D3, Weeks 5 to 6: Torch inference**

- [ ] Learn: eager vs torch.compile vs torch.export, ONNX and ONNX Runtime; number formats (FP16, BF16, FP8, INT8, INT4, NF4) and the roofline (why decode is memory-bound); quantization fundamentals: scale and zero-point, symmetric vs asymmetric, per-tensor, per-channel, per-group and per-token granularity, BN folding; calibration (MinMax, entropy, percentile), dynamic vs static PTQ, QAT with fake quant and STE, PyTorch PT2E; benchmark rules (warmup, CUDA sync, percentiles). Week 6 KD cheat sheet: logit KD with temperature and T² scaling, feature KD (FitNets), the DeiT distillation token
- [ ] Build: benchmark your ViT in each mode, quantize it with PT2E (PTQ, then QAT), and record the accuracy drop

**D4, Weeks 8 to 9: TensorRT and Triton**

- [ ] Learn: TensorRT engines, FP16 vs INT8 calibration, implicit vs explicit (QDQ) INT8, dynamic shapes and optimization profiles, when a custom plugin is needed, trtexec, Torch-TensorRT; Triton model repository, instance groups, dynamic and sequence batching, ensembles and BLS, model\_analyzer
- [ ] Build: serve the ViT on Triton; compare throughput with dynamic batching on and off using perf\_analyzer; debug INT8 layer by layer, find the layer that breaks accuracy and keep it in FP16

**D5, Weeks 10 to 11: Ray (and TorchServe, light)**

- [ ] Learn: TorchServe handlers and archives, just enough to discuss it (it went into limited maintenance in 2025); Ray Core, Ray Serve autoscaling and model composition, Ray Data batch inference
- [ ] Build: a Ray Serve pipeline (preprocess, ViT, postprocess) with autoscaling; Ray Data batch inference over 10,000 images

**D6, Weeks 12 to 13: Kubernetes and AKS**

- [ ] Learn: Deployments, Services, Ingress, requests and limits, HPA, GPU scheduling, AKS node pools
- [ ] Build: deploy D2's image on kind with HPA, push load and watch it scale; repeat once on AKS

**D7, Weeks 15 to 16: KServe and Knative**

- [ ] Learn: Knative scale-to-zero and cold starts, KServe InferenceService, predictor and transformer, canary traffic splits
- [ ] Build: both models as InferenceServices; a 90/10 canary rollout; measure cold start time

**D8, Weeks 17 to 18: MLflow and monitoring**

- [ ] Learn: MLflow tracking, registry aliases (champion and challenger), pyfunc; data and prediction drift; Prometheus and Grafana
- [ ] Build: KServe pulls the champion model from MLflow; Prometheus metrics; an Evidently drift report

**D9, Weeks 19 to 20: Data pipelines and production debugging (new)**

- [ ] Learn: Spark DataFrames and partitioning, Delta Lake (ACID, time travel, MERGE), Databricks jobs; debugging a live service from logs, traces and metrics
- [ ] Build: Spark batch scoring on a Delta table; then break your FastAPI service on purpose (slow dependency, memory leak, bad config) and diagnose each from traces, as in a live debugging round

**D10, Weeks 22 to 23: LLM serving with vLLM**

- [ ] Learn: prefill vs decode and why one is compute-bound and the other memory-bound, PagedAttention, KV cache math (with GQA), continuous batching, AWQ, GPTQ and SmoothQuant, KV-cache quantization and GGUF, TTFT, TPOT and goodput, an engine comparison (vLLM, SGLang, TRT-LLM, TGI, llama.cpp), token-based rate limiting, Ollama vs vLLM
- [ ] Build: serve a 1.5B model with vLLM behind a rate limiter; load test TTFT, TPOT and tokens per second, plot the latency-throughput Pareto curve, and compute cost per 1,000 requests

**D11, Weeks 24 to 25: Inference internals (light)**

- [ ] Learn: read the nano-vllm code, schedulers, chunked prefill, prefill-decode disaggregation, sampling, speculative decoding with Medusa and EAGLE and the acceptance-rate math (*Inference Engineering*), tensor parallel vs more replicas for serving. Light GPU module: CUDA execution model, memory hierarchy and coalescing. No engine rewrite
- [ ] Build: turn on speculative decoding, prefix caching and chunked prefill in vLLM, measure the speedup, and add it to the benchmark table; profile the ViT with one Nsight Systems trace and write one OpenAI Triton kernel (fused softmax)

**D12, Weeks 26 to 27: Capstone**

- [ ] Plan: the end-to-end AKS deployment
- [ ] Build: deploy the finance dashboard or DeepStream stack end to end on AKS with CI/CD, autoscaling, MLflow and dashboards; write the architecture up

**D13, Weeks 29 to 30: Revision**

- [ ] Finish the benchmark README
- [ ] Record a 5-minute walkthrough video and post the results on LinkedIn

**Can you answer these by Week 30?** Why does dynamic batching raise throughput but hurt p99? When would you pick Triton over Ray Serve? What does scale-to-zero cost you? How do you roll back a bad model in under 5 minutes? How much VRAM does the KV cache of a 7B model need at 4k context and batch 8? How many GPUs do you need for 50 requests a second at 500 output tokens each? A Spark job got 3x slower overnight: where do you look first?

## Gap 2: Current GenAI (RAG, MCP, ReAct agents, harness engineering)

Thirteen 2-week modules: learn on Tuesdays, build on Sundays inside your existing repos (Honda voice agent, finance dashboard), so each module leaves something you can demo. The Honda agent is the flagship repo for this gap. Your resume already names MCP in the travel agent bullet, so expect deep questions on it.

**G1, Weeks 1 to 2: ReAct from scratch**

- [ ] Learn: the ReAct paper; tool calling with JSON schemas; stop conditions, step limits, feeding errors back to the model
- [ ] Build: a ReAct agent in about 150 lines on a raw LLM API, then rebuild it in LangGraph with typed state, a reducer and a human-approval interrupt

**G2, Weeks 3 to 4: MCP**

- [ ] Learn: the MCP spec: tools, resources, prompts, JSON-RPC, stdio vs streamable HTTP, OAuth for remote servers, tool-poisoning risks
- [ ] Build: an MCP server for the finance dashboard (spend by category, monthly summary); use it from Claude Desktop or Claude Code and from your G1 agent as a client

**G3, Weeks 5 to 6: Tools and context engineering**

- [ ] Learn: structured outputs, tool design (few, well-named tools), retrieval as a tool, context window budgeting, prompt caching, memory
- [ ] Build: add structured outputs and a memory store to the finance agent; measure tokens and cost per query

**G4, Weeks 8 to 9: RAG systems and vector search (new)**

- [ ] Learn: chunking strategies, embedding models, hybrid search (BM25 plus dense), rerankers, ANN indexes (HNSW, IVF-PQ) and their recall vs latency tradeoff, query rewriting, Graph RAG vs vector RAG, RAG evals (faithfulness, context recall)
- [ ] Build: a RAG evaluation harness on public legal text: compare 3 chunking strategies with and without a reranker, and report recall@k, faithfulness and latency

**G5, Weeks 10 to 11: Google ADK and A2A (light)**

- [ ] Learn: ADK agents and workflow agents, sessions and state, A2A and agent cards
- [ ] Build: expose the finance agent over A2A and write a one-page ADK vs LangGraph note. No full port

**G6, Weeks 12 to 13: Harness engineering**

- [ ] Learn: what a harness owns (the loop, tool registry, context budget, compaction, todo lists, subagents, permissions, retries). Read the Claude Agent SDK and OpenAI Agents SDK docs and Anthropic's posts on effective agents and context engineering
- [ ] Build: a minimal coding-agent harness with read, write, edit and bash tools in a Docker sandbox, permission prompts before writes, and step and token budgets

**G7, Weeks 15 to 16: Evals and observability**

- [ ] Learn: tracing with Langfuse or LangSmith and OpenTelemetry GenAI conventions; LLM-as-judge calibration; trajectory evals
- [ ] Build: a 50-case eval set for the Honda agent, a judge checked against 20 hand labels, and evals in GitHub Actions on every push

**G8, Weeks 17 to 18: Guardrails and sandboxing**

- [ ] Learn: direct and indirect prompt injection, tool allowlists, human in the loop, containers vs gVisor or Firecracker, cost caps
- [ ] Build: attack your G6 harness with 10 injection prompts, add defenses, and record which held

**G9, Weeks 19 to 20: Deep agents, sub-agents and automations**

- [ ] Learn: planning tools, file system as memory, sub-agent calling from a parent agent, scheduled and event-triggered agents
- [ ] Build: a research sub-agent setup that writes a weekly spending report from the finance MCP server on a schedule

**G10, Weeks 22 to 23: Voice agents**

- [ ] Learn: streaming STT, LLM and TTS, latency budget per turn, barge-in, telephony basics
- [ ] Build: Honda voice agent with CRM access through an MCP server, traces and a per-turn latency breakdown

**G11, Weeks 24 to 25: Deploying agents**

- [ ] Learn: stateful agents behind APIs, checkpointing, queues for long tasks, scaling and rate limits (ties to Gap 1)
- [ ] Build: the Honda agent as a stateful service with checkpoints and a queue on Kubernetes, with tracing. The fraud call detector v2 is optional

**G12, Weeks 26 to 27: Capstone**

- [ ] Plan: Honda agent evals in CI, guardrails, dashboards
- [ ] Build: the Honda agent in production shape and a demo video for Jabez

**G13, Weeks 29 to 30: Revision**

- [ ] Write up each Gap 2 build
- [ ] Turn each build into a one-page design doc you can talk through in interviews, and a LinkedIn post

**Papers, one every 2 weeks:** ReAct, Reflexion, Lost in the Middle, PagedAttention (vLLM), LoRA, and others listed in track J.

**Can you answer these by Week 30?** What breaks when a ReAct loop has 40 tools? How does MCP differ from plain function calling, and when is it overkill? Why does adding a reranker help more than a bigger embedding model? When does HNSW beat IVF-PQ? How do you stop a coding agent from running `rm -rf` on the host? How do you know your LLM judge is right? What do you drop from context when the window fills?
