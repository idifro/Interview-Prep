# Week by week

Everything the plan covers from Week 1 (Dec 13, 2026) to Week 30 (Jul 11, 2027), summarized from the 30-week tracker as of Nov 23, including the syllabus additions. Set statuses in the 30-week tracker; this tab is the scan-friendly view. Health, job-search and weekly-review rows are left out. Weeks 7, 14, 21 and 28 are buffer weeks. For the same content grouped by subject, see the Topic map tab.

## Totals at a glance

| Area | Over 30 weeks |
| --- | --- |
| NeetCode | 130 problems: 5 a week in 26 weeks, through all NeetCode 150 topics from arrays and hashing to bit manipulation, then redo misses (W29) and timed sets (W30) |
| SQL | 52 problems: 2 a week in 26 weeks (LeetCode SQL 50, then DataLemur and StrataScratch) |
| Deep-ML and ML coding | 200 Deep-ML core items (about 8 a week; see the Deep-ML map tab), plus CV coding in W13 (IoU and NMS) and W15 (conv2d and bilinear resize) |
| ML breadth questions | 10 a day from Week 4, about 1,800 in total |
| LLD and Python | 18 sessions, Weeks 3 to 23 |
| System design | 12 classic problems (W1 to W13), 10 ML design problems (W15 to W25), full mock rounds (W26 to W30) |
| Mock interviews | About 35: 1 a week from W8, 2 a week from W17 |
| FDE customer cases | 10, every other content week from W8 |
| Timed builds | 5 (W6, W11, W16, W20, W29) |
| Books | *Designing ML Systems* (W1 to W6), *ML System Design Interview* ch. 1 to 8 (W8 to W16), *AI Engineering* ch. 1 to 10 (W17 to W23), *Inference Engineering* (W22 to W27), *DDIA* ch. 1 to 11 with the Thursday track (W1 to W13), *The Pragmatic Programmer* one chapter every Sunday |
| Papers | ReAct, Reflexion, Attention Is All You Need, Lost in the Middle, ResNet, ViT, DETR, PointNet++, CLIP, PagedAttention, ZeRO, LoRA, deletion tuning |
| Flagship projects | model-serving-bench (Gap 1, W1 to W30), Honda voice agent (Gap 2), finance dashboard with MCP, DeepStream smart store (W8 to W12), VLM invoice project (W18 to W21), legal reference extractor LLM (W22 to W25), plus resumes, intros and the LPS thesis refresh |
| LinkedIn posts | IISc thesis, Honda voice agent, OCR invoice extraction, finance dashboard with MCP, DeepStream smart store, RAG evaluation harness, VLM invoice benchmark, legal LLM vs NER, Honda agent in production |

## Week 1 (Dec 13 to Dec 20)

**Topics**

- **Foundations (Mon):** Probability: Bayes, distributions, expectation, CLT
- **GenAI and agents, G1 (Tue):** Learn: ReAct paper, tool schemas, stop conditions
- **ML deployment, D1 (Wed):** Learn: Latency, throughput, batching, async FastAPI
- **Distributed systems, DS1 (Thu):** Read: Latency numbers, CAP, consistency, data models (DDIA ch. 1-2)

**Projects and builds**

- Resume sessions 1 and 2; LPS README; Honda CI and Dockerfile

**Practice**

- 5 NeetCode (Arrays and hashing), 2 SQL, Deep-ML: 12 core items (Deep-ML map, Week 1)
- System design: classic problem: URL shortener

**Reading**

- Designing ML Systems ch. 1-2; paper: ReAct

## Week 2 (Dec 21 to Dec 27)

**Topics**

- **Foundations (Mon):** Probability: MLE vs MAP; 10 practice problems. Linear algebra: norms, projection, eigenvalues
- **GenAI and agents, G1 (Tue):** Build: ReAct agent in 150 lines, then LangGraph with a reducer and interrupt
- **ML deployment, D1 (Wed):** Build: FastAPI + Pydantic XGBoost service; Locust load test
- **Distributed systems, DS1 (Thu):** Exercise: Size a RAG system over 10M docs

**Projects and builds**

- Resume sessions 3 and 4; Honda deploy on Azure Container Apps
- LinkedIn post: IISc thesis results

**Practice**

- 5 NeetCode (Arrays and hashing), 2 SQL, Deep-ML: 8 core items (Deep-ML map, Week 2)
- System design: classic problem: Rate limiter

**Reading**

- Designing ML Systems ch. 3-4

## Week 3 (Dec 28 to Jan 3)

**Topics**

- **Foundations (Mon):** Statistics: hypothesis tests, confidence intervals, A/B tests. Linear algebra: SVD, PCA from SVD, low rank (the idea behind LoRA)
- **GenAI and agents, G2 (Tue):** Learn: MCP spec: tools, resources, transports, OAuth
- **ML deployment, D2 (Wed):** Learn: Multi-stage Docker, GitHub Actions, testing services
- **Distributed systems, DS2 (Thu):** Read: Replication (DDIA ch. 5); Cosmos DB consistency levels
- **LLD and Python:** LLD: parking lot

**Projects and builds**

- Resume sessions 5 and 6; finance-dashboard tests, types, Docker
- Record GenAI, CV and FDE intros

**Practice**

- 5 NeetCode (Two pointers), 2 SQL, Deep-ML: 12 core items (Deep-ML map, Week 3)
- System design: classic problem: Chat app

**Reading**

- Designing ML Systems ch. 5-6; paper: Reflexion

## Week 4 (Jan 4 to Jan 10)

**Topics**

- **Foundations (Mon):** Linear and logistic regression from scratch (notebooks); backprop in matrix form, Jacobian, autodiff
- **GenAI and agents, G2 (Tue):** Build: MCP server for the finance dashboard; use it from Claude
- **ML deployment, D2 (Wed):** Build: Dockerize D1; pytest, type checks, CI pipeline
- **Distributed systems, DS2 (Thu):** Exercise: Postgres read replica in Docker; measure lag
- **LLD and Python:** LLD: LRU cache with TTL

**Projects and builds**

- Finance dashboard: MLflow model and MCP server; Honda demo video
- Resumes v2 done (GenAI, CV, FDE)
- LinkedIn post: Honda voice agent
- Write the first 8 STAR stories

**Practice**

- 5 NeetCode (Sliding window), 2 SQL, Deep-ML: 19 core items (Deep-ML map, Week 4); 10 ML breadth questions a day
- System design: classic problem: News feed

**Reading**

- Designing ML Systems ch. 7-8

## Week 5 (Jan 11 to Jan 17)

**Topics**

- **Foundations (Mon):** SVM and decision tree from scratch; optimizers: momentum, Adam and AdamW derived, warmup and cosine, gradient clipping
- **GenAI and agents, G3 (Tue):** Learn: Structured outputs, tool design, context budgets, caching
- **ML deployment, D3 (Wed):** Learn: torch.compile, torch.export, ONNX Runtime; number formats and the roofline; quantization: scale and zero-point, symmetric vs asymmetric, granularity, calibration (MinMax, entropy, percentile), PTQ vs QAT and STE, PT2E
- **Distributed systems, DS3 (Thu):** Read: Partitioning and consistent hashing (DDIA ch. 6)
- **LLD and Python:** Python: generators and iterators

**Projects and builds**

- Finance dashboard deployed; OCR invoice light pass: schema validation, tests, Dockerfile

**Practice**

- 5 NeetCode (Stack), 2 SQL, Deep-ML: 20 core items (Deep-ML map, Week 5); 10 ML breadth questions a day
- System design: classic problem: Notification system

**Reading**

- Designing ML Systems ch. 9-10; paper: Attention Is All You Need

## Week 6 (Jan 18 to Jan 24)

**Topics**

- **Foundations (Mon):** Random forest, boosting, EDA and an sklearn pipeline; Xavier and He init, vanishing gradients, activations; one-page loss map
- **GenAI and agents, G3 (Tue):** Build: Structured outputs and memory for the finance agent; cost per query
- **ML deployment, D3 (Wed):** Build: Benchmark the ViT in each mode; PT2E PTQ then QAT; follow the benchmark rules (warmup, CUDA sync, percentiles). KD cheat sheet: logit KD with temperature and T² scaling, FitNets, the DeiT distillation token
- **Distributed systems, DS3 (Thu):** Exercise: Consistent hashing in Python
- **LLD and Python:** LLD: thread-safe token-bucket rate limiter

**Projects and builds**

- Timed build 1 (3 h): a deployed RAG demo over a public dataset
- LinkedIn post: OCR invoice extraction

**Practice**

- 5 NeetCode (Binary search), 2 SQL, Deep-ML: 18 core items (Deep-ML map, Week 6); 10 ML breadth questions a day
- System design: classic problem: Distributed cache

**Reading**

- Designing ML Systems ch. 11

## Week 7 (Jan 25 to Jan 31): buffer week

**Topics**

- **Buffer: catch up:** Finish unfinished tasks from the last 6 weeks
- **Buffer: revise:** Reread your notes from the last 6 weeks; redo 5 missed NeetCode problems
- **Buffer: rest:** Take at least 2 evenings fully off

**Reading**

- Finish any unread chapters from the last 6 weeks

## Week 8 (Feb 1 to Feb 7)

**Topics**

- **Foundations (Mon):** Image processing basics: filters, edges, morphology
- **GenAI and agents, G4 (Tue):** Learn: Chunking, embeddings, hybrid search, rerankers, HNSW and IVF-PQ, Graph RAG vs vector RAG
- **ML deployment, D4 (Wed):** Learn: TensorRT FP16 and INT8, implicit vs explicit (QDQ) INT8, optimization profiles, when a plugin is needed; Triton dynamic batching, instance groups, ensembles and BLS, model\_analyzer
- **Distributed systems, DS4 (Thu):** Read: Transactions, sagas, Raft (DDIA ch. 7, 9)
- **LLD and Python:** LLD: elevator system

**Projects and builds**

- **FDE customer case:** A bank wants a KYC document agent: discovery questions, scope, phased plan, risks, ROI
- DeepStream: YOLO to TensorRT INT8

**Practice**

- 5 NeetCode (Linked list), 2 SQL, Deep-ML: 11 core items (Deep-ML map, Week 8); 10 ML breadth questions a day
- System design: classic problem: Web crawler
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 1; paper: Lost in the Middle

## Week 9 (Feb 8 to Feb 14)

**Topics**

- **Foundations (Mon):** Camera geometry: calibrate an Axis camera, compute a homography
- **GenAI and agents, G4 (Tue):** Build: RAG eval harness on public legal text: 3 chunking strategies, with and without a reranker
- **ML deployment, D4 (Wed):** Build: Serve the ViT on Triton; perf\_analyzer with batching on and off; debug INT8 layer by layer and keep the worst layer in FP16
- **Distributed systems, DS4 (Thu):** Exercise: Saga with compensation for a booking flow
- **LLD and Python:** Python: decorators and context managers

**Projects and builds**

- DeepStream pipeline on 2 Axis cameras
- LinkedIn post: finance dashboard with MCP

**Practice**

- 5 NeetCode (Linked list), 2 SQL, Deep-ML: 4 core items (Deep-ML map, Week 9); 10 ML breadth questions a day
- System design: classic problem: Video upload
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 2

## Week 10 (Feb 15 to Feb 21)

**Topics**

- **Foundations (Mon):** LeNet, AlexNet, VGG in PyTorch on CIFAR-10
- **GenAI and agents, G5 (Tue):** Learn: ADK agents, workflow agents, sessions, A2A
- **ML deployment, D5 (Wed):** Learn: TorchServe basics; Ray Core, Serve, Data
- **Distributed systems, DS5 (Thu):** Read: Caching, queues and streams (DDIA ch. 11); Redis, Service Bus
- **LLD and Python:** LLD: vending machine (state pattern)

**Projects and builds**

- **FDE customer case:** A manufacturer wants predictive maintenance on 500 machines: discovery questions, scope, phased plan, risks, ROI
- DeepStream: ByteTrack tracker and Prometheus metrics
- Grow to 14 STAR stories mapped to leadership themes

**Practice**

- 5 NeetCode (Trees), 2 SQL, Deep-ML: 9 core items (Deep-ML map, Week 10); 10 ML breadth questions a day
- System design: classic problem: Payment system
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 3; paper: ResNet

## Week 11 (Feb 22 to Feb 28)

**Topics**

- **Foundations (Mon):** GoogLeNet, ResNet-18, DenseNet, MobileNet
- **GenAI and agents, G5 (Tue):** Build: Expose the finance agent over A2A; one-page ADK vs LangGraph note
- **ML deployment, D5 (Wed):** Build: Ray Serve pipeline with autoscaling; Ray Data batch inference
- **Distributed systems, DS5 (Thu):** Exercise: Redis and a queue around your FastAPI service
- **LLD and Python:** LLD: logger with pluggable sinks

**Projects and builds**

- Timed build 2 (3 h): people counting from a video, with an API and a dashboard

**Practice**

- 5 NeetCode (Trees), 2 SQL, Deep-ML: 3 core items (Deep-ML map, Week 11); 10 ML breadth questions a day
- System design: classic problem: Search autocomplete
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 4

## Week 12 (Mar 1 to Mar 7)

**Topics**

- **Foundations (Mon):** ViT from scratch; read DETR
- **GenAI and agents, G6 (Tue):** Learn: Agent SDK docs, context engineering, compaction, permissions
- **ML deployment, D6 (Wed):** Learn: Deployments, HPA, GPU scheduling, AKS node pools
- **Distributed systems, DS6 (Thu):** Read: Storage engines, batch and stream, resilience, SLOs
- **LLD and Python:** Python: asyncio event loop and tasks

**Projects and builds**

- **FDE customer case:** A retailer wants shelf analytics from existing CCTV: discovery questions, scope, phased plan, risks, ROI
- DeepStream FPS table and demo video; LPS and DeepStream deep-dive sheet
- LinkedIn post: DeepStream smart store

**Practice**

- 5 NeetCode (Tries), 2 SQL, Deep-ML: 7 core items (Deep-ML map, Week 12); 10 ML breadth questions a day
- System design: classic problem: Ride matching
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 5; paper: ViT

## Week 13 (Mar 8 to Mar 14)

**Topics**

- **Foundations (Mon):** Detection depth: YOLO internals, anchor-free heads (FCOS), RF-DETR, NMS and its variants, mAP by hand, IoU losses
- **GenAI and agents, G6 (Tue):** Build: Coding-agent harness with tools in a Docker sandbox
- **ML deployment, D6 (Wed):** Build: Deploy on kind with HPA; repeat once on AKS
- **Distributed systems, DS6 (Thu):** Exercise: Rate limiter, circuit breaker and a dashboard
- **LLD and Python:** LLD: pub-sub message broker

**Projects and builds**

- ViT repo light pass: requirements, tests, ONNX and TensorRT path

**Practice**

- 5 NeetCode (Heaps), 2 SQL, CV coding: IoU and NMS in NumPy; 10 ML breadth questions a day
- System design: classic problem: Key-value store
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 6

## Week 14 (Mar 15 to Mar 21): buffer week

**Topics**

- **Buffer: catch up:** Finish unfinished tasks from the last 6 weeks
- **Buffer: revise:** Reread your notes from the last 6 weeks; redo 5 missed NeetCode problems
- **Buffer: rest:** Take at least 2 evenings fully off

**Practice**

- 1 mock interview

**Reading**

- Finish any unread chapters from the last 6 weeks

## Week 15 (Mar 22 to Mar 28)

**Topics**

- **Foundations (Mon):** Segmentation and tracking: Mask R-CNN, U-Net, Mask2Former; SORT, DeepSORT, ByteTrack
- **GenAI and agents, G7 (Tue):** Learn: Tracing, LLM-as-judge calibration, trajectory evals
- **ML deployment, D7 (Wed):** Learn: Scale-to-zero, InferenceService, canary splits
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** LLD: in-memory file system

**Projects and builds**

- **FDE customer case:** A law firm wants contract Q&A with citations: discovery questions, scope, phased plan, risks, ROI
- Honda v2: evals in CI, guardrails
- LinkedIn post: RAG evaluation harness

**Practice**

- 5 NeetCode (Backtracking), 2 SQL, CV coding: conv2d and bilinear resize in NumPy; 10 ML breadth questions a day
- System design: ML design: Real-time CV inference for 100 store cameras
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 7; paper: DETR

## Week 16 (Mar 29 to Apr 4)

**Topics**

- **Foundations (Mon):** CLIP and SigLIP, open-vocabulary detection (Grounding DINO, OWL-ViT), SAM and SAM 2, DINOv2 to DINOv3 and registers, SSL collapse and linear probe; multi-camera re-identification
- **GenAI and agents, G7 (Tue):** Build: 50-case Honda eval set and evals in CI
- **ML deployment, D7 (Wed):** Build: Both models on KServe; 90/10 canary; cold start time
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** Python: GIL, threads vs processes

**Projects and builds**

- Timed build 3 (3 h): an agent with one MCP tool and a 10-case eval set

**Practice**

- 5 NeetCode (Backtracking), 2 SQL, Deep-ML: 3 core items (Deep-ML map, Week 16); 10 ML breadth questions a day
- System design: ML design: Visual product search over 1,800 classes
- 1 mock: rotate coding, ML design, project deep dive

**Reading**

- ML System Design Interview ch. 8

## Week 17 (Apr 5 to Apr 11)

**Topics**

- **Foundations (Mon):** 3D perception: PointNet, PointNet++, sparse convolutions, BEV
- **GenAI and agents, G8 (Tue):** Learn: Prompt injection, allowlists, gVisor and Firecracker
- **ML deployment, D8 (Wed):** Learn: Registry aliases, drift, Prometheus and Grafana
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** LLD: task scheduler with retries

**Projects and builds**

- **FDE customer case:** An insurer wants claims triage: discovery questions, scope, phased plan, risks, ROI
- Honda v2: dashboards and traces

**Practice**

- 5 NeetCode (Graphs), 2 SQL, Deep-ML: leftovers or the optional list (Deep-ML map); 10 ML breadth questions a day
- System design: ML design: RAG over 10M enterprise documents
- 2 mocks: coding and design or project deep dive

**Reading**

- AI Engineering ch. 1-2; paper: PointNet++

## Week 18 (Apr 12 to Apr 18)

**Topics**

- **Foundations (Mon):** Thesis revision: LiDAR panoptic segmentation, PQ, open-vocabulary 3D
- **GenAI and agents, G8 (Tue):** Build: Attack your harness with 10 injections; add defenses
- **ML deployment, D8 (Wed):** Build: KServe pulls the MLflow champion; drift report
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** LLD: expense splitter

**Projects and builds**

- VLM project, step 1: public invoice set (SROIE, CORD, DocILE) mapped to one JSON schema; zero-shot Qwen2.5-VL-3B vs your OCR plus LLM pipeline; learn VLM connector types (MLP, Q-Former, resampler), the Flamingo and BLIP-2 to LLaVA lineage, MMMU and DocVQA

**Practice**

- 5 NeetCode (Graphs), 2 SQL, Deep-ML: leftovers or the optional list (Deep-ML map); 10 ML breadth questions a day
- System design: ML design: Graph RAG over legal documents
- 2 mocks: coding and design or project deep dive

**Reading**

- AI Engineering ch. 3-4

## Week 19 (Apr 19 to Apr 25)

**Topics**

- **Foundations (Mon):** How LLMs work: tokenization (BPE, WordPiece, SentencePiece), positional encodings (sinusoidal, RoPE, ALiBi), attention, encoder-decoder vs BERT vs decoder-only; start nanoGPT
- **GenAI and agents, G9 (Tue):** Learn: Planning tools, file memory, sub-agents, scheduled agents
- **ML deployment, D9 (Wed):** Learn: Spark DataFrames, Delta Lake, Databricks jobs; debugging with logs, traces and metrics
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** Python: memory and profiling

**Projects and builds**

- **FDE customer case:** A car dealer network wants a voice agent for service booking: discovery questions, scope, phased plan, risks, ROI
- VLM project, step 2: LoRA fine-tune Qwen2.5-VL-3B (or PaliGemma 2) with PEFT and TRL; field-level F1 vs the baseline

**Practice**

- 5 NeetCode (Advanced graphs), 2 SQL, Deep-ML: 8 core items (Deep-ML map, Week 19); 10 ML breadth questions a day
- System design: ML design: Multi-tenant LLM serving with rate limits
- 2 mocks: coding and design or project deep dive

**Reading**

- AI Engineering ch. 5-6; paper: CLIP

## Week 20 (Apr 26 to May 2)

**Topics**

- **Foundations (Mon):** nanoGPT training run; KV cache basics; perplexity and beam search; LLaMA parts (RMSNorm, SwiGLU), GQA, MQA, sliding window, MoE, Mamba concept
- **GenAI and agents, G9 (Tue):** Build: Scheduled sub-agent spending report from the finance MCP server
- **ML deployment, D9 (Wed):** Build: Spark batch scoring on a Delta table; break your FastAPI service and diagnose it from traces
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** LLD: library management

**Projects and builds**

- Timed build 4 (3 h, Sat): messy CSVs and PDFs to a working analytics agent; VLM project, step 3 (Sun): AWQ INT4 and FP8 quantization, accuracy check per format

**Practice**

- 5 NeetCode (1-D DP), 2 SQL, Deep-ML: 11 core items (Deep-ML map, Week 20); 10 ML breadth questions a day
- System design: ML design: Predictive maintenance with retraining and drift
- 2 mocks: coding and design or project deep dive

**Reading**

- AI Engineering ch. 7-8

## Week 21 (May 3 to May 9): buffer week

**Topics**

- **Buffer: catch up:** Finish unfinished tasks from the last 6 weeks
- **Buffer: revise:** Reread your notes from the last 6 weeks; redo 5 missed NeetCode problems
- **Buffer: rest:** Take at least 2 evenings fully off

**Projects and builds**

- **VLM project, step 4: ship:** Serve the base and quantized models on vLLM; benchmark accuracy vs latency, GPU memory and cost per 1,000 pages; README framed as the next step after the ViT optimization work; Gradio demo; add the VLM rows to model-serving-bench and consolidate its README

**Practice**

- 1 mock interview

**Reading**

- Finish any unread chapters from the last 6 weeks

## Week 22 (May 10 to May 16)

**Topics**

- **Foundations (Mon):** Pretraining and self-supervised learning
- **GenAI and agents, G10 (Tue):** Learn: Streaming STT, LLM, TTS; latency budget; barge-in
- **ML deployment, D10 (Wed):** Learn: prefill vs decode, PagedAttention, KV cache math with GQA, continuous batching, SmoothQuant, KV-cache quantization and GGUF, TTFT, TPOT and goodput, engine comparison (vLLM, SGLang, TRT-LLM, TGI)
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** LLD: extensible board game

**Projects and builds**

- **FDE customer case:** A telecom wants fraud call detection: discovery questions, scope, phased plan, risks, ROI
- Legal LLM: labeled dataset from public text
- LinkedIn post: VLM invoice benchmark (accuracy vs latency, memory, cost)

**Practice**

- 5 NeetCode (1-D DP), 2 SQL, Deep-ML: 7 core items (Deep-ML map, Week 22); 10 ML breadth questions a day
- System design: ML design: Real-time fraud call detection
- 2 mocks: coding and design or project deep dive

**Reading**

- AI Engineering ch. 9; Inference Engineering ch. 1; paper: PagedAttention (vLLM)

## Week 23 (May 17 to May 23)

**Topics**

- **Foundations (Mon):** LoRA and QLoRA, PEFT comparison table; FlashAttention and quantization; LLM distillation (forward vs reverse KL)
- **GenAI and agents, G10 (Tue):** Build: Honda CRM over MCP, traces and latency breakdown
- **ML deployment, D10 (Wed):** Build: Serve a 1.5B model on vLLM behind a rate limiter; TTFT, TPOT, tokens per second, a latency-throughput Pareto plot and cost per 1,000 requests
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough
- **LLD and Python:** Python: typing, dataclasses and Pydantic

**Projects and builds**

- Legal LLM: QLoRA fine-tune vs NER baseline

**Practice**

- 5 NeetCode (2-D DP), 2 SQL, Deep-ML: 4 core items (Deep-ML map, Week 23); 10 ML breadth questions a day
- System design: ML design: Sandbox platform for coding agents
- 2 mocks: coding and design or project deep dive

**Reading**

- AI Engineering ch. 10; Inference Engineering ch. 2

## Week 24 (May 24 to May 30)

**Topics**

- **Foundations (Mon):** RL basics (MDP, policy gradient, PPO clip), then post-training: SFT, RLHF, DPO, Constitutional AI, GRPO
- **GenAI and agents, G11 (Tue):** Learn: Stateful agents, checkpointing, queues, scaling
- **ML deployment, D11 (Wed):** Learn: nano-vllm code, schedulers, chunked prefill, prefill-decode disaggregation, speculative decoding (Medusa, EAGLE), TP vs replicas; CUDA execution model and memory hierarchy
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough

**Projects and builds**

- **FDE customer case:** A hospital wants clinical note summaries under strict PII rules: discovery questions, scope, phased plan, risks, ROI
- Legal LLM: DPO pass and forgetting check

**Practice**

- 5 NeetCode (2-D DP), 2 SQL, Deep-ML: 15 core items (Deep-ML map, Week 24); 10 ML breadth questions a day
- System design: ML design: Recommendation system with a feature store
- 2 mocks: coding and design or project deep dive

**Reading**

- Inference Engineering ch. 3; paper: ZeRO

## Week 25 (May 31 to Jun 6)

**Topics**

- **Foundations (Mon):** Distributed training: data parallel, DDP and ring all-reduce math, FSDP, ZeRO, mixed precision
- **GenAI and agents, G11 (Tue):** Build: Honda agent as a stateful service with checkpoints and a queue on Kubernetes
- **ML deployment, D11 (Wed):** Build: Speculative decoding, prefix caching and chunked prefill on vLLM; add to the benchmark table; one Nsight Systems trace and one OpenAI Triton kernel
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough

**Projects and builds**

- Legal LLM: serve on vLLM; publish repo
- LinkedIn post: legal LLM vs NER

**Practice**

- 5 NeetCode (Greedy), 2 SQL, Deep-ML: 11 core items (Deep-ML map, Week 25); 10 ML breadth questions a day
- System design: ML design: Voice agent platform for a dealer network
- 2 mocks: coding and design or project deep dive

**Reading**

- Inference Engineering ch. 4

## Week 26 (Jun 7 to Jun 13)

**Topics**

- **Foundations (Mon):** Distributed training: tensor and pipeline parallelism (1F1B bubble), MoE and expert parallel, 3D parallelism, MFU, gradient checkpointing; run DDP on 2 processes
- **GenAI and agents, G12 (Tue):** Plan: Honda agent evals in CI, guardrails, dashboards
- **ML deployment, D12 (Wed):** Plan: The end-to-end AKS deployment
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough

**Projects and builds**

- **FDE customer case:** A logistics firm wants invoice extraction at 1M documents a month: discovery questions, scope, phased plan, risks, ROI
- Capstone: AKS end-to-end deployment

**Practice**

- 5 NeetCode (Intervals), 2 SQL, Deep-ML: 3 core items (Deep-ML map, Week 26); 10 ML breadth questions a day
- System design: mock system design round
- 2 mocks: coding and design or project deep dive

**Reading**

- Inference Engineering ch. 5; paper: LoRA

## Week 27 (Jun 14 to Jun 20)

**Topics**

- **Foundations (Mon):** Prompting, sub-agents and MCP recap; cost and capacity math; VAE and diffusion (DDPM, DDIM, classifier-free guidance, latent diffusion), theory only
- **GenAI and agents, G12 (Tue):** Build: Honda demo video for Jabez
- **ML deployment, D12 (Wed):** Build: Deploy finance dashboard or DeepStream on AKS with CI/CD
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough

**Projects and builds**

- Capstone: Honda in production shape; deep-dive sheet

**Practice**

- 5 NeetCode (Math and bit manipulation), 2 SQL, Deep-ML: 4 core items (Deep-ML map, Week 27); 10 ML breadth questions a day
- System design: mock system design round
- 2 mocks: coding and design or project deep dive

**Reading**

- Inference Engineering, remaining chapters

## Week 28 (Jun 21 to Jun 27): buffer week

**Topics**

- **Buffer: catch up:** Finish unfinished tasks from the last 6 weeks
- **Buffer: revise:** Reread your notes from the last 6 weeks; redo 5 missed NeetCode problems
- **Buffer: rest:** Take at least 2 evenings fully off

**Practice**

- 1 mock interview

**Reading**

- Finish any unread chapters from the last 6 weeks

## Week 29 (Jun 28 to Jul 4)

**Topics**

- **Foundations (Mon):** Optional: recsys basics; read weight-space programming, deletion tuning, model merging
- **GenAI and agents, G13 (Tue):** Write: Write-ups of every Gap 2 build
- **ML deployment, D13 (Wed):** Write: Finish the benchmark README
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough

**Projects and builds**

- **FDE customer case:** A SaaS company wants an internal coding agent: discovery questions, scope, phased plan, risks, ROI
- Timed build 5 (3 h); polish pinned repos and READMEs
- **Optional stretch:** V-JEPA, scoped down: frozen V-JEPA features plus a small action head that predicts robot joint angles, evaluated in MuJoCo (or Isaac Sim). Start only after the VLM project has shipped
- LinkedIn post: Honda agent in production

**Practice**

- 5 NeetCode (Redo misses), 2 SQL, Deep-ML: 8 core items (Deep-ML map, Week 29); 10 ML breadth questions a day
- System design: mock system design round
- 2 mocks: coding and design or project deep dive

**Reading**

- Reread your book notes; paper: Deletion tuning (arXiv 2611.10866)

## Week 30 (Jul 5 to Jul 11)

**Topics**

- **Foundations (Mon):** Revision: math, classical ML, CV, LLMs
- **GenAI and agents, G13 (Tue):** Build: One-page design docs for interviews
- **ML deployment, D13 (Wed):** Build: Walkthrough video and LinkedIn post
- **System design reading (Thu):** One designed-to-scale or Hello Interview ML design walkthrough

**Projects and builds**

- Final repo polish and profile README

**Practice**

- 5 NeetCode (Timed sets), 2 SQL, Deep-ML: leftovers or the optional list (Deep-ML map); 10 ML breadth questions a day
- System design: mock system design round
- 2 mocks: coding and design or project deep dive

**Reading**

- Reread your book notes
