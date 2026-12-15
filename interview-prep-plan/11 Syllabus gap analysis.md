# Syllabus gap analysis

I compared every chapter and subtopic of your two syllabi (Inference Engineering, 83 chapters; Deep Learning, 50 chapters) against the 30-week plan. Each row is marked **covered**, **thin** (named but without the depth interviewers probe) or **missing**, and given a priority for GenAI, CV and FDE interviews. Nothing has been changed in the plan yet.

**Bottom line:** the plan already covers about 70% of both syllabi, including all of RAG, agents, classical CV, detection, segmentation, tracking, 3D, LoRA, RLHF, DPO, vLLM basics and DeepStream. The real gaps sit in four clusters, and they matter because interviewers will probe your own resume claims (ViT INT8 and distillation):

1. **Quantization and distillation theory.** You claim them on your resume, but the plan only names them.
2. **LLM serving anatomy and metrics.** Prefill vs decode, TTFT and TPOT, chunked prefill, GQA, and choosing an engine.
3. **Modern LLM architecture parts.** RoPE, RMSNorm, SwiGLU, GQA, MoE, plus the RL basics behind RLHF and GRPO.
4. **Math and optimization foundations.** SVD and PCA, backprop in matrix form, the Adam derivation, initialization, plus GPU and CUDA basics.

Estimated cost: about 34 extra hours over 30 weeks, almost all as extra topics in existing slots (D3, D4, D10, D11, tracks A, B and C). No new weekly slot is needed.

## Priority key

- **Must:** asked often in GenAI, CV or FDE loops, or tied to a resume claim. Add it.
- **Should:** comes up at product companies; add it as a learn-only topic, with no build.
- **Skip:** research depth that rarely comes up. Leave it in your notebooks.

## Inference Engineering syllabus vs plan

| Part | Syllabus chapters | Plan today | Status | Priority | What to add |
| --- | --- | --- | --- | --- | --- |
| 1. Number formats and hardware (Ch 1–3) | FP32 to NF4, FP8 E4M3/E5M2, roofline, memory bandwidth, Tensor Cores | Not covered | Missing | Must | Formats table, roofline, why decode is memory-bound (D3) |
| 2. Quantization fundamentals (Ch 4–7) | Scale and zero-point, symmetric vs asymmetric, per-tensor, per-channel, per-group and per-token granularity, BN folding, mixed precision | D3 says "dynamic vs static quantization" | Thin | Must | Add all of these to D3 Learn |
| 2. Non-uniform, HAQ and HAWQ (Ch 8–9) | Log and k-means quantization, Hessian-aware bit allocation | Not covered | Missing | Skip | |
| 3. PTQ and QAT (Ch 10, 12, 14) | MinMax, entropy (KL) and percentile calibration; fake quant and STE; PyTorch PT2E | "INT8 calibration" named in D4 | Thin | Must | Calibration methods, PTQ vs QAT, STE in D3; PT2E as the D3 build path |
| 3. Advanced PTQ and QAT (Ch 11, 13) | AdaRound, BRECQ, QDrop, LSQ, PACT, FX mode | Not covered | Missing | Skip | One sentence on AdaRound is enough |
| 4. Detection and segmentation quantization (Ch 15–16) | YOLO and RT-DETR INT8, sensitive layers | DeepStream YOLO INT8 build (W8–12) | Covered | Should | Add a "which layers broke INT8" note to the build |
| 4. LLM weight-only quantization (Ch 17) | GPTQ, AWQ, SmoothQuant | GPTQ and AWQ in D10 and the VLM project | Thin | Must | SmoothQuant and activation outliers (D10) |
| 4. LLM quantization ecosystem (Ch 18) | bitsandbytes NF4, GGUF K-quants, KV-cache quantization, FP8; QuIP#, AQLM, HQQ | NF4 via QLoRA; FP8 in the VLM project | Thin | Should | GGUF and KV-cache quantization (D10); skip QuIP#, AQLM and HQQ |
| 5. Fusion and debugging (Ch 19–20) | Conv-BN-ReLU fusion, requant arithmetic, per-layer error diff, partial quantization | Not covered | Missing | Must | D4 build: find the layer that breaks INT8 and keep it in FP16. It makes a strong interview story |
| 6. Knowledge distillation, core (Ch 21–22, 25) | Logit KD (temperature, T² scaling), DKD, FitNets, attention transfer, DeiT distillation token | One line in track E; a resume claim | Thin | Must | KD cheat sheet in Week 6, because your ViT bullet says distillation |
| 6. KD for LLMs and VLMs (Ch 29) | DistilBERT, TinyBERT, forward vs reverse KL, sequence-level KD, CLIP distillation | Track E item 6 | Thin | Must | Forward vs reverse KL and sequence KD (track E) |
| 6. KD advanced (Ch 23–24, 26–28, 30) | RKD, CRD, DML, self-distillation, detection KD, incremental learning (LwF, iCaRL), diffusion distillation | Not covered | Missing | Skip | Detection KD is a Should only if you target CV inference roles |
| 7. TensorRT core (Ch 31–34) | Builder, ONNX parser, trtexec, Python API | D4 | Covered | | |
| 7. TensorRT INT8 and shapes (Ch 35–36) | Implicit vs explicit (QDQ) INT8, Model Optimizer, dynamic shapes and optimization profiles | "FP16 vs INT8 calibration" in D4 | Thin | Must | QDQ vs implicit, optimization profiles (D4) |
| 7. Plugins and TRT-LLM (Ch 37, 39) | Custom plugins; TensorRT-LLM | TRT-LLM optional in the VLM project | Thin | Should | Know when a plugin is needed; don't write one |
| 8. Triton (Ch 40–44) | Repository, config.pbtxt, instance groups, dynamic and sequence batching, ensembles, BLS, perf\_analyzer, model\_analyzer, KServe | D4 covers the repository, dynamic batching, ensembles and perf\_analyzer; D7 covers KServe | Thin | Should | Instance groups, sequence batching, BLS, model\_analyzer (D4) |
| 9. DeepStream (Ch 45–54) | GStreamer, nvstreammux, nvinfer, probes, YOLO parser, nvtracker, DLA | Weekend builds W8–12 | Covered | | Skip DLA (Jetson only) |
| 10. Prefill vs decode, KV cache (Ch 55–56) | Phases, paged and prefix caching, KV quantization, offload | PagedAttention, KV math, prefix caching (D10, D11) | Thin | Must | Prefill vs decode anatomy and why each is compute- or memory-bound (D10) |
| 10. Scheduling (Ch 57–58) | Continuous batching, chunked prefill, prefill-decode disaggregation | Continuous batching only | Thin | Must | Chunked prefill (Must); PD disaggregation (Should) (D11) |
| 10. Speculative decoding (Ch 59) | Draft model, Medusa, EAGLE, acceptance rate math | Spec decoding in D11 | Thin | Should | Medusa and EAGLE, acceptance-rate speedup math (D11) |
| 10. Attention kernels (Ch 60) | FlashAttention 1–3, GQA, MQA, MLA | FlashAttention in track C | Thin | Must | GQA and MQA effect on KV-cache size (D10) |
| 10. Parallelism for serving (Ch 61) | TP, PP, EP, SP at inference | Training-only in W25–26 | Missing | Must | When to use TP vs more replicas (D11) |
| 10. Engines (Ch 62) | vLLM, TRT-LLM, TGI, SGLang (RadixAttention), llama.cpp | vLLM, Ollama | Thin | Should | One comparison table (D10) |
| 10. Metrics and cost (Ch 63–64) | TTFT, TPOT, ITL, goodput, latency-throughput Pareto, VLM serving, GPU choice and cost | Tokens per second, cost per 1,000 requests | Thin | Must | TTFT, TPOT, goodput and a Pareto plot in the benchmark (D10); GPU sizing is a key FDE question |
| 11. CUDA and profiling (Ch 65–69) | Execution model, memory hierarchy, coalescing, streams, Nsight Systems and Compute, cuBLAS, CUTLASS, OpenAI Triton | Not covered | Missing | Should | Light module: execution model, memory hierarchy, one Nsight Systems trace of the ViT, one OpenAI Triton fused-softmax kernel (D11). Skip CUTLASS and deep Nsight Compute |
| 12. Data parallel and ZeRO (Ch 70–72) | DDP, ring all-reduce, ZeRO 1–3, FSDP | W25–26 | Thin | Must | Ring all-reduce communication math |
| 12. Model parallel (Ch 73–76) | Megatron TP, GPipe and 1F1B, MoE and expert parallel, context parallel, 3D parallelism | TP and PP named | Thin | Should | 1F1B bubble, MoE and EP, 3D parallelism sketch |
| 12. Systems (Ch 77–79) | Activation checkpointing and offload, NCCL, DeepSpeed and Megatron, MFU, stragglers | Checkpointing named | Thin | Should | MFU math (Must for Databricks-type loops); skip DeepSpeed and Megatron configs and stragglers |
| 13. Benchmarking (Ch 80) | Warmup, CUDA sync, percentiles, coordinated omission | model-serving-bench | Thin | Must | Benchmark-method rules in D3 so every number holds up |
| 13. Jetson, edge debugging, serving infra (Ch 81–83) | Jetson, power modes, edge debugging | Not covered | Missing | Skip | Unless you target edge roles |

## Deep Learning syllabus vs plan

| Part | Syllabus chapters | Plan today | Status | Priority | What to add |
| --- | --- | --- | --- | --- | --- |
| 1. Linear algebra (Ch 1–3) | Norms, projection, eigen, SVD, PCA from SVD, low rank (to LoRA) | Not covered | Missing | Must | 2 Monday sessions in track A: SVD, PCA, eigen, low rank. Skip cross products and determinants |
| 1. Calculus (Ch 4) | Gradient, Jacobian, Hessian, matrix chain rule, autodiff | Manual backprop in ML coding | Thin | Must | Backprop in matrix form and autodiff (track A) |
| 2. Probability, regression, classical ML, practice (Ch 5–8) | | Track A | Covered | | |
| 2. Loss functions (Ch 9) | Huber, label smoothing, focal, triplet, InfoNCE, KL vs CE, JS, IoU/GIoU, Dice, ELBO, KD loss | MSE, CE, focal, contrastive, hinge | Thin | Should | One-page loss map (track A) |
| 2. Optimization (Ch 10) | Convexity, saddle points, Newton, momentum, Adam derivation, AdamW vs L2, warmup and cosine, clipping | "optimizers, learning rate effects" | Thin | Must | Adam and AdamW derivation, schedules, clipping (track A) |
| 3. NN foundations (Ch 11) | Activations, vanishing gradients, Xavier and He init, BN, LN, dropout, MC dropout, residuals | BN vs LN, manual MLP | Thin | Must | Init, vanishing gradients, activations (breadth questions) |
| 3. CNNs (Ch 12) | LeNet to MobileNet, receptive field | Track B | Covered | | |
| 4. Attention (Ch 13) | Tokenization, BPE, WordPiece, SentencePiece, Word2Vec, sinusoidal PE, RoPE, ALiBi | BPE, attention | Thin | Must | RoPE and ALiBi; WordPiece vs SentencePiece (track C) |
| 4. Transformer families (Ch 14–16) | Encoder-decoder, BERT (MLM, RoBERTa, DistilBERT), GPT, sampling | nanoGPT, top-k and top-p | Thin | Should | BERT and encoder-decoder, why decoder-only won (track C) |
| 4. Scaling (Ch 17) | Chinchilla | Track C | Covered | | |
| 4. Attention efficiency (Ch 18) | KV cache, FlashAttention, linear attention, GQA, MQA, sliding window | KV cache, FlashAttention | Thin | Must | GQA, MQA, sliding window (with D10) |
| 4. Perceiver, non-parametric transformers (Ch 19) | | Not covered | Missing | Skip | |
| 5. LM foundations (Ch 20) | Perplexity, beam search | Not covered | Missing | Should | Breadth questions |
| 5. Modern architectures (Ch 21) | LLaMA (RMSNorm, SwiGLU), Mistral, MoE (Mixtral), Mamba, RWKV, small LLMs | Not covered | Missing | Must | LLaMA parts and MoE (Must); Mamba at concept level (Should); skip RWKV |
| 5. Training LLMs (Ch 22) | SFT to RLVR, Constitutional AI, merging | Tracks C and E | Covered | | Add Constitutional AI as one line |
| 5. PEFT (Ch 23) | LoRA, QLoRA, adapters, prefix, prompt tuning, IA³ | LoRA, QLoRA, adapters | Thin | Should | One comparison table |
| 5. Efficient inference, RAG and prompting (Ch 24–25) | | D10, D11, G4 | Covered | | |
| 6. RL foundations and algorithms (Ch 26–27) | MDP, Bellman, Q-learning, DQN, REINFORCE, actor-critic, PPO, SAC | PPO only inside RLHF | Missing | Must | 2 sessions: MDP, policy gradient, advantage, PPO clip, why GRPO drops the critic. Skip DQN and SAC |
| 6. RL for DL and CV (Ch 28) | RLHF, DPO, reward models, robotics | Covered except robotics | Covered | | Skip robotics |
| Bridge. Agentic AI (Ch 29) | | Gap 2 | Covered | | |
| 7. SSL theory (Ch 30–33) | Representation quality, linear probe and k-NN, collapse, dense vs global features | MAE, JEPA, contrastive named | Thin | Should | Collapse and how DINO avoids it, linear probe eval (W16). Skip spectral and EBM views |
| 7. Vision encoders (Ch 34) | ViT, MAE, DINO to DINOv3, registers, MLP-Mixer | ViT, DINOv2 | Thin | Should | DINOv3 and registers (W16). Skip MLP-Mixer |
| 7. Contrastive (Ch 35) | CLIP, SigLIP, open-vocabulary detection | CLIP | Thin | Must | SigLIP, Grounding DINO and OWL-ViT (W16). Your LPS thesis is open-vocabulary, so expect it |
| 7. DINOv3 losses (Ch 36–37) | iBOT, KoLeo, Gram anchoring | Not covered | Missing | Skip | One sentence each |
| 7. VLMs (Ch 38) | Families, connectors (MLP, Q-Former, resampler), AnyRes tiling, LLaVA, BLIP-2, Flamingo, benchmarks | VLM project W18–21 | Thin | Must | Connector types, model lineage and benchmarks (W18 Learn) |
| 7. JEPA and world models (Ch 39–42) | | Optional V-JEPA stretch W29 | Covered | | Leave as is |
| 7. VLA (Ch 43) | RT-2, OpenVLA, π0 | Not covered | Missing | Skip | Unless robotics roles |
| 8. Classical CV, classification (Ch 44–45) | | Track B | Covered | | |
| 8. Detection (Ch 46) | Faster R-CNN, YOLO, FCOS, DETR, RF-DETR, NMS variants, mAP | Week 13 | Covered | Should | Add RF-DETR and NMS variants |
| 8. Segmentation and tracking (Ch 47) | Mask2Former, SAM 2, ByteTrack, re-ID, Kalman | Weeks 15–16 | Covered | | Add SAM 2 |
| 8. 3D (Ch 48) | | Weeks 17–18 | Covered | | |
| 9. Autoencoders and VAE (Ch 49) | AE, VAE, ELBO, reparameterization, VQ-VAE | Not covered | Missing | Should | 1 session; it is the base for latent diffusion and image tokenizers |
| 9. Diffusion (Ch 50) | DDPM, DDIM, CFG, latent diffusion, Stable Diffusion, ControlNet | Not covered | Missing | Should | 1 session, theory only (DDPM, DDIM, CFG, LDM). Skip ControlNet and the score-matching math |

## Proposed plan changes

All of these go into existing slots, so application dates stay the same.

| Where | Week | Add | Est. hours |
| --- | --- | --- | --- |
| Track A (Mon) | W2–W6 | Linear algebra (SVD, PCA, eigen, low rank), backprop in matrix form, optimization (Adam and AdamW, schedules, clipping), init and vanishing gradients, one-page loss map | 6 |
| D3 Torch inference | W5–6 | Number formats and roofline; scale and zero-point, symmetric vs asymmetric, granularity; calibration methods; PTQ vs QAT and STE; PT2E as the build path; benchmark-method rules | 4 |
| KD cheat sheet | W6 | Logit KD with temperature, feature KD, DeiT token; ties to your ViT resume bullet | 1.5 |
| D4 TensorRT and Triton | W8–9 | QDQ vs implicit INT8, optimization profiles, when to write a plugin; instance groups, BLS, model\_analyzer. Build: per-layer INT8 debugging | 3 |
| Track B | W13, W16 | RF-DETR and NMS variants; SigLIP, open-vocabulary detection, DINOv3 and registers, SSL collapse and linear probe; SAM 2 | 3 |
| VLM project Learn | W18 | VLM connector types, model lineage, benchmarks | 1 |
| Track C (Mon) | W19–W20 | RoPE and ALiBi, BERT and encoder-decoder, perplexity and beam search, LLaMA parts (RMSNorm, SwiGLU), GQA, MQA and sliding window, MoE, Mamba concept | 3 |
| Track C (Mon) | W20 | RL basics before RLHF: MDP, policy gradient, PPO clip, GRPO | 2 |
| D10 LLM serving | W22–23 | Prefill vs decode, TTFT, TPOT and goodput with a Pareto plot, SmoothQuant, KV-cache quant and GGUF, engine comparison table | 2 |
| D11 Inference internals | W24–25 | Chunked prefill and PD disaggregation, EAGLE and Medusa, TP vs replicas for serving; light CUDA module (execution model, memory hierarchy, Nsight Systems trace, one OpenAI Triton kernel) | 4 |
| Track C distributed | W25–26 | Ring all-reduce math, MFU, 1F1B bubble, MoE and expert parallel, 3D parallelism | 1.5 |
| Track E | W22–24 | LLM KD (forward vs reverse KL, sequence KD), PEFT comparison table, Constitutional AI | 1 |
| Generative models | W27 (Mon) | VAE and diffusion, theory only | 2 |

**Total:** about 34 hours, or roughly 1 to 1.5 extra hours in the weeks that get additions. Most of it replaces vague one-line items with specific subtopics. About 40 new questions also go into the ML breadth bank.

## Skip list (keep it in your notebooks, not the plan)

- Non-uniform quantization, HAQ, HAWQ, AdaRound, BRECQ, QDrop, LSQ, PACT, PyTorch FX quantization
- QuIP#, AQLM and HQQ beyond a one-line mention
- Advanced KD: RKD, CRD, DML, ReviewKD, incremental learning, diffusion distillation
- CUTLASS, deep Nsight Compute, writing TensorRT plugins, DeepSpeed and Megatron configuration, stragglers
- Jetson, DLA and edge debugging (unless you target edge roles)
- Cross product, determinants, Perceiver, non-parametric transformers, RWKV, MLP-Mixer
- DQN, SAC, RL for robotics, VLA (unless robotics roles)
- DINOv3 loss internals (iBOT, KoLeo, Gram anchoring) beyond one sentence each, spectral and EBM views of SSL
- ControlNet and score-matching math
