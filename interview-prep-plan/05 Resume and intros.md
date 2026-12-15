# Resume and intros

Use one CARL card per project. The resume bullet is the short Context, Action and Result line; the Learning is what you add out loud in interviews. Fill every \[bracket\] with a real number before you send a resume.

MHP is a Bosch client, so Bosch stays your employer on every resume. Show the MHP work as a client engagement under your Bosch role, and say "about 6 years" of experience from December 2026.

## Resume from scratch (Weeks 1 to 3)

You rebuild all three resumes from the ground up in 6 sessions of about 75 minutes: the first hour of the Saturday and Sunday build blocks in Weeks 1 to 3. In each session you explain 2 projects from the ground up, by voice note or typed answers in this thread, and I turn your answers into the CARL cards and numbered bullets below.

| Session | Projects |
| --- | --- |
| 1 | IntelliCoreNext Graph RAG with legal NER (MHP); Agentic RAG for AUTOSAR |
| 2 | Multi-agent travel system; Cura.AI |
| 3 | Smart store; JKFenner visual search |
| 4 | LPS thesis (with Viper supervision); ViT optimization |
| 5 | ADNOC digital twin; Databricks MLOps |
| 6 | Fintech pipeline; your side-project repos; then the three resumes assembled |

**Answer these for every project** (estimates are fine; say "about")

1. Problem: who had it, what did it cost them before?
2. Scale: data volume, documents, images, cameras or assets; requests or users per day
3. Your role: what you personally designed, built or decided; team size
4. Stack and architecture, one sentence each
5. Performance: latency (p50/p95), throughput, accuracy or retrieval metric, before and after
6. Business result: time, money or effort saved; adoption; who uses it now
7. Deployment: where it runs, how it ships, how you monitor it
8. Hardest problem and how you solved it
9. What you would do differently (your Learning)

Week 4 milestone: GenAI, CV and FDE resumes v2 with a number in every bullet, checked against the facts list below.

## Fix these facts

Interviewers notice inconsistencies between resume versions, so fix these first.

- [ ] Add the MHP work as a client engagement under your Bosch role (MHP is a Bosch client, so Bosch stays the employer)
- [ ] Experience: 4.5+ years on both resumes vs 5.9+ on the MHP profile. Use "about 6 years" everywhere from December 2026
- [ ] Downtime: summary says 35%, the ADNOC bullet says 20%. Pick the true number
- [ ] Patent year: 2019 on the CV resume, 2023 on the GenAI one; "filed" vs "under filing"
- [ ] Travel hackathon: "runner up" on the CV resume, "winner" on the GenAI one
- [ ] IISc: remove "Expected", mark it 2024 to 2026 completed, and add your thesis title
- [ ] Forge Accelerator says Jan 2019 to Present; give it an end date
- [ ] CV resume email has a stray dot before the @
- [ ] The Kafka and Spark fintech pipeline sits under your Bosch associate role; if it was a personal project, move it to a Projects section
- [ ] ViT numbers: use the repo's figures (-49% latency, -29% FLOPs, accuracy 80.4% to 80.8%)

## Add the missing projects

| Project | Which resume | Why it matters |
| --- | --- | --- |
| IISc thesis (LPS), supervised by Bosch's Viper team: open-vocabulary LiDAR panoptic segmentation without manual labels | CV (lead bullet), GenAI, FDE | Rare, research-grade, with a clear business cost behind it |
| IntelliCoreNext: enterprise Graph RAG with a legal NER model, +25% cross-document retrieval | GenAI (lead bullet), FDE | Covers Graph RAG and NER in one story |
| Cura.AI: multimodal data curation, AI-assisted labeling, synthetic data, LLM evals | GenAI, CV | Shows data-centric AI and evaluation |
| JKFenner: image retrieval over 1,800 classes, product search 40% faster | CV, FDE | A ready system design story |
| MHP ML inference service | All three | Your newest work; add numbers once it ships |

## Reframe for depth

- LPS thesis: lead with the business result (manual 3D labeling at about $40 a scene replaced by a 34-minute automated pipeline; refined PQ 0.455 to 0.510; novel-class PQ 0.35)
- ViT optimization: lead with the measured numbers (49% lower latency and 29% fewer FLOPs, accuracy up from 80.4% to 80.8%) and name the GPU
- Smart store: add scale (cameras, FPS, edge hardware, how it was deployed). The DeepStream rebuild gives you fresh numbers
- Databricks MLOps: say how many models, retraining frequency, serving latency, and how rollback worked
- Agentic RAG: name the eval method (RAGAS, judge LLM), document volume and users
- Travel agent: keep the MCP claim only once you can explain the protocol deeply (Gap 2, G2)
- Cut the SAP ABAP bullet from the GenAI and CV resumes; keep one line on the FDE resume, where enterprise ERP work helps
- Skills: add Triton, TensorRT, ONNX, Ray Serve, KServe and vLLM only after you have built with them

## What leads each resume

| Resume | Summary angle | Top 3 bullets |
| --- | --- | --- |
| GenAI | Builds and ships agentic and RAG systems with evals | IntelliCoreNext Graph RAG, Agentic RAG for AUTOSAR, multi-agent travel system |
| CV | Takes vision models from research to optimized deployment | LPS thesis (open-vocabulary LiDAR panoptic), smart store (patented), ViT optimization |
| FDE | Ships AI onsite with customers, end to end | ADNOC onsite digital twin, travel system (hackathon), JKFenner retrieval |

## CARL cards

### 1. IntelliCoreNext: Graph RAG for legal documents (client: MHP, in progress)

- **Context:** Legal answers depend on references such as "as defined in section 4.2 of another act". Vector search misses them, both inside a document and across documents.
- **Action:** Built an NER model that predicts legal reference spans, intra- and inter-document, in ingested XHTML. Converted them into nodes and edges and stored the corpus as an RDF knowledge graph so retrieval can follow references.
- **Result:** About 25% better cross-document retrieval quality (from your MHP profile; confirm the metric). Still in progress, so add \[documents processed\] and \[latency\] when you have them.
- **Learning:** \[e.g. annotation guidelines and entity linking mattered more than model size; design the ontology before the pipeline\]
- **Resume bullet (GenAI, FDE):** Building a Graph RAG system for client MHP's legal corpus: trained an NER model for intra- and inter-document legal references in XHTML, mapped them to an RDF knowledge graph, and enabled reference-following retrieval, improving cross-document retrieval quality by 25%.

Confirmed: this is the IntelliCoreNext project on your profile, and this NER model is the "NLP head model" from your list. Session 1 of Resume from scratch fills in its numbers.

### 2. Agentic RAG over the AUTOSAR knowledge base

- **Context:** Engineers searched thousands of AUTOSAR PDFs and spreadsheets by hand; baseline RAG gave weak answers on tables and long specs.
- **Action:** Designed three parsing tiers (fast, medium, high accuracy), layout-aware chunking, hybrid retrieval with a reranker, and agents for context checks, query expansion, judge-LLM validation and memory.
- **Result:** 15% better retrieval quality than baseline RAG; \[users\], \[documents\], \[p95 latency\].
- **Learning:** \[e.g. parsing quality capped answer quality more than the LLM did\]
- **Resume bullet (GenAI):** Architected an agentic RAG system over \[N\] AUTOSAR documents with tiered parsing, layout-aware chunking, hybrid retrieval and judge-LLM validation, improving retrieval quality 15% over baseline for \[N\] engineers.

### 3. Multi-agent travel automation (hackathon winner)

- **Context:** Corporate travel needed planning, policy checks, approvals and bookings across HR, finance and vendor systems.
- **Action:** Built a LangGraph planner with specialized agents for itinerary, policy, approvals and booking, connected to internal and external systems through MCP servers and tools.
- **Result:** Cut manual effort by 25%; won the Digital AI Hackathon (confirm winner vs runner-up).
- **Learning:** \[e.g. human approval steps and clear agent boundaries made it trustworthy\]
- **Resume bullet (GenAI, FDE):** Built a LangGraph multi-agent travel system (planner plus policy, approval and booking agents over MCP tools) that cut manual effort 25% and won the Bosch Digital AI Hackathon.

### 5. Smart store (patented)

- **Context:** A cashierless store needed to know who picked what, from ordinary RTSP cameras.
- **Action:** Built person detection, tracking, re-identification and custom action recognition over RTSP streams, linked to billing and personalized offers.
- **Result:** Patent filed; \[cameras\], \[FPS per stream\], \[hardware\]. The DeepStream rebuild will give you fresh numbers.
- **Learning:** \[e.g. re-identification across cameras was the hardest part\]
- **Resume bullet (CV):** Built and deployed a patented smart-store vision system (detection, tracking, re-ID, action recognition) over \[N\] RTSP cameras at \[x\] FPS, driving automatic billing.

### 6. IISc thesis: annotation-free open-vocabulary LiDAR panoptic segmentation (LPS model, supervised by Bosch's Viper team)

- **Context:** Manual 3D LiDAR annotation took hours to days per scene, at about $40 a scene, and could not cover rare classes.
- **Action:** Pillar 1: a pseudo-labeling pipeline that projects SAM 3 masks from surround-view cameras onto LiDAR and refines them (fast, SLIC and raw modes) on nuScenes. Pillar 2: a LiDAR panoptic model (frozen CLIP-distilled backbone plus a Mask2Former-style decoder), extended with a CLIP token head and a 3-stage training pipeline for text queries. Built a voxel-margin diagnostic to find where CLIP alignment collapses.
- **Result:** About 34 minutes per scene for automated labels on an A100, and about 10 seconds per scene for model inference. The zero-shot pipeline beat the supervised PASTEL baseline (refined PQ 0.455 to 0.510). The closed-set model reached PQ 0.476, about 89% of MaskPLS with a frozen backbone. The open-vocabulary model reached base PQ 0.43 and novel PQ 0.35.
- **Learning:** Dense CLIP targets are not automatically good teachers, and inference-only tricks fail when the feature margin collapses. Diagnosing where the margin collapses, before adding losses, is what made the final design work.
- **Resume bullet (CV lead, also GenAI):** M.Tech thesis, supervised by Bosch's Viper team: replaced manual 3D LiDAR labeling (about $40 a scene) with a foundation-model pseudo-labeling pipeline (34 min a scene, PQ 0.455 to 0.510 over the supervised baseline), and trained an open-vocabulary LiDAR panoptic model reaching 0.43 base and 0.35 novel-class PQ.

### 6b. Optimizing vision transformers (IISc project)

- **Context:** Vision transformers are too heavy for edge deployment.
- **Action:** Structured pruning (20, 30 and 40%), knowledge distillation and a compact student ViT on CIFAR-10.
- **Result:** 40% pruning plus KD cut latency 49% and FLOPs 29%, with accuracy up from 80.4% to 80.8%. The student model has 1.66M parameters and 0.10 GFLOPs at 76.5% accuracy.
- **Learning:** \[e.g. which technique gave the most speed per accuracy point lost\]
- **Resume bullet (CV, GenAI):** Compressed a ViT with 40% structured pruning and knowledge distillation, cutting latency 49% and FLOPs 29% while raising accuracy from 80.4% to 80.8%.

### 7. ADNOC digital twin (onsite)

- **Context:** Unplanned downtime on 20 industrial assets such as gas turbines and pumps.
- **Action:** Built first-principles hybrid models with signal processing and ML, worked onsite with the customer, deployed in a cloud-agnostic pipeline.
- **Result:** 20% less unplanned maintenance (pick one figure: 20% or 35%).
- **Learning:** \[e.g. domain physics beat pure ML on scarce failure data\]
- **Resume bullet (FDE, CV):** Worked onsite with ADNOC to build hybrid physics and ML models for 20 assets, reducing unplanned maintenance 20%.

### 8. Databricks MLOps

- **Context:** Models were retrained and deployed by hand.
- **Action:** Set up retraining pipelines, model registry, serving endpoints and Azure DevOps CI/CD with rollback.
- **Result:** \[N models\], \[retraining cadence\], \[deploy time before and after\].
- **Learning:** \[e.g. rollback design matters more than deploy speed\]
- **Resume bullet (all):** Built MLOps on Databricks and Azure DevOps (retraining, registry, endpoints, automated rollback) for \[N\] models, cutting deploy time from \[x\] to \[y\].

### 9. JKFenner visual product search

- **Context:** Staff searched over 1,800 product image classes by hand.
- **Action:** Built and deployed a scalable similar-image retrieval system.
- **Result:** Product search 40% faster.
- **Learning:** \[e.g. embedding choice vs index choice\]
- **Resume bullet (CV, FDE):** Deployed an image retrieval system across 1,800 product classes for JK Fenner, making product search 40% faster.

### 10. Cura.AI data curation platform

- **Context:** Enterprise teams spent weeks turning messy images, video, text and time series into training data.
- **Action:** Built AI-assisted labeling, synthetic data generation and LLM-based evaluation.
- **Result:** \[x\]% less data preparation time.
- **Learning:** \[your learning\]
- **Resume bullet (GenAI, CV):** Built a multimodal data curation platform with AI-assisted labeling, synthetic data and LLM evaluation, cutting dataset preparation time by \[x\]%.

### 11. Real-time fintech forecasting (move to Projects if personal)

- **Resume bullet (GenAI):** Built a Kafka, Spark Streaming and Delta Lake pipeline with LLM news sentiment features and an MLflow-tracked GBT model served through FastAPI.

## 3-minute intros

Each intro is about 380 words, which takes about 3 minutes at a calm pace. Every one follows the same shape: who you are (20 s), two flagship projects (90 s), what ties them together (30 s), and why this role (30 s). Record yourself once a week, on Fridays, and cut any sentence you stumble on.

### GenAI version

Hi, I'm Harshavardhan. I'm a Senior AI Engineer at Bosch Global Software Solutions with about six years in machine learning, and for the last two years most of my work has been generative AI in production. I also recently finished my M.Tech in AI at IISc Bangalore.

Right now I'm working with our client MHP on a Graph RAG system for legal documents. Legal answers often depend on references, like "as defined in section 4.2 of another act", and plain vector search misses them. I built an NER model that tags those references, both inside a document and across documents, in the XHTML source. We turn them into nodes and edges in an RDF knowledge graph, so retrieval can follow the references. That has improved cross-document retrieval quality by about 25 percent.

Before that, I architected an agentic RAG system over our AUTOSAR knowledge base. It had three parsing tiers for different document types, layout-aware chunking, hybrid retrieval with a reranker, and agents that check context quality and validate answers with a judge LLM. It beat our baseline RAG by 15 percent. I also built a LangGraph multi-agent travel system, with a planner and agents for policy, approvals and booking, connected to internal systems through MCP. It won an internal hackathon and cut manual effort by 25 percent.

What ties my work together is that I care about everything around the model: ingestion, retrieval quality, evaluation, and getting it deployed through MLOps pipelines on Azure and Databricks. Because I started in computer vision and predictive maintenance, I'm comfortable with classical ML and deep learning, not only prompting.

Lately I've been going deeper into agent harnesses, MCP and LLM serving with vLLM, because I think the hard problems now are reliability, evaluation and cost at scale. That is why this role at \[company\] interests me: \[one specific line about their product or problem\]. I'd like to bring production GenAI experience to a team where those problems are the core of the product.

### CV version

Hi, I'm Harshavardhan. I'm a Senior AI Engineer at Bosch Global Software Solutions with about six years in machine learning, and computer vision is where I started and where I've built my most distinctive work. I recently finished my M.Tech in AI at IISc Bangalore, where my thesis was on open-vocabulary LiDAR panoptic segmentation without manual 3D labels.

My flagship project is a smart-store vision system, which we patented. From ordinary RTSP cameras, it detects and tracks people, re-identifies them across cameras, and recognizes actions such as picking up a product, then links that to billing and personalized offers. Getting re-identification and action recognition to work reliably in a real store, with occlusions and crowds, taught me most of what I know about production CV.

My thesis, supervised by Bosch's Viper team, started from a real cost: manual 3D annotation took hours to days per scene, at about 40 dollars a scene. I built a pipeline that projects SAM 3 masks from surround-view cameras onto LiDAR and refines them. It labels a scene in about 34 minutes and beat the supervised baseline, raising refined PQ from 0.455 to 0.510. I then trained a LiDAR panoptic model on those labels that also answers text queries, reaching 0.43 PQ on known classes and 0.35 on held-out novel classes. A diagnostic I designed showed exactly where CLIP alignment collapses, and that is what made the final design work.

On the optimization side, I compressed a vision transformer with structured pruning, knowledge distillation and a compact student model, cutting latency by 49 percent and FLOPs by 29 percent while slightly improving accuracy. I also deployed a visual search system for JK Fenner across 1,800 product classes, which made product search 40 percent faster.

What ties these together is taking a model from research to something that runs on real cameras and real hardware, with the latency and accuracy trade-offs measured. I've also built GenAI systems, so I'm comfortable with multimodal models like CLIP and SAM and with vision-language pipelines.

I'm now rebuilding the smart store on NVIDIA DeepStream with TensorRT INT8, to push multi-stream throughput further. That's why this role at \[company\] interests me: \[one specific line about their vision product\]. I'd like to work where vision models ship to real users at scale.

### FDE version

Hi, I'm Harshavardhan. I'm a Senior AI Engineer at Bosch Global Software Solutions with about six years in machine learning. Most of my career has been building AI directly with customers, often onsite, and taking it from a vague problem to a working system. I recently finished my M.Tech in AI at IISc Bangalore.

A good example is ADNOC. I worked onsite with their engineers on 20 industrial assets, such as gas turbines and pumps, that were failing without warning. I spent the first weeks learning how the plant ran, then built hybrid models that combine physics with machine learning, and deployed them in a cloud-agnostic pipeline. Unplanned maintenance fell by 20 percent.

Today I'm embedded with our client MHP, building a Graph RAG system for legal documents. Their lawyers needed answers that follow references across documents, so I scoped the problem with them, built an NER model to find those references, and turned the corpus into a knowledge graph. Cross-document retrieval quality has improved by about 25 percent.

I've delivered across very different domains: a patented smart-store vision system, an agentic RAG assistant for automotive engineers, and a multi-agent travel system that won an internal hackathon and cut manual effort by 25 percent. That range is the point. I can sit with a customer, understand the workflow, pick the right approach, whether that's classical ML, computer vision or agents, and ship it with proper MLOps.

What I enjoy most is the moment a customer's team starts relying on something we built together. I also know the job isn't only code: it's scoping, managing expectations, writing things up clearly and handing over a system the customer can own.

That's why this forward deployed role at \[company\] fits me: \[one specific line about their customers or product\]. I'd like to bring that mix of hands-on engineering and customer work to a team that puts engineers in front of customers.
