# Interviewer review

This tab reviews the plan the way a senior interviewer would, for 6-year GenAI engineer, FDE and CV roles at product companies. You chose option A on Nov 20, so the tracker, Curriculum, Hub, Proof of work and Job search tabs now follow the 30-week plan below. The "24 weeks" and week numbers in this review describe the old plan.

## Verdict in one paragraph

The plan covers the right ground and is stronger than most candidates bring, especially on serving, agents, evals and proof of work. It has three weaknesses an interviewer would find: it is broad but often only one week deep on hard topics; it lacks a few rounds that senior loops always include (low-level design, a deep RAG module, distributed training, and an FDE customer case); and the weekly load is about 60% more than the time you have. Fix it by adding the missing rounds, cutting low-value breadth, and stretching the window to 30 weeks with buffer weeks, while keeping the application dates.

## What is already strong

| Area | Why an interviewer cares |
| --- | --- |
| Both gaps run all 24 weeks, learn then build | You can answer "have you actually done this?" with a repo, not a course |
| model-serving-bench with one benchmark table | Latency, throughput and GPU memory trade-offs are the core of Gap 1 rounds, and you will have your own numbers |
| LLM path down to KV cache, vLLM and a small engine | Rare at 6 years; it sets you apart in GenAI infrastructure rounds |
| Harness, evals, guardrails, sandboxing | Exactly what 2026 GenAI loops probe after "build a RAG chatbot" |
| Fine-tuning project on legal references vs your NER | A real, domain-grounded comparison you can defend for 45 minutes |
| Distributed systems mapped to Azure | Answers "how would you run this in production" with specific services |
| Resume rebuilt early with numbers; applications from Week 5 | Interviews become practice early, and recruiters see real metrics |
| Mocks from Week 7, 2 a week from Week 15 | Enough reps to fix delivery, not just knowledge |

## What is missing, for all three roles

| Gap | What the round looks like | Add |
| --- | --- | --- |
| Low-level design and object-oriented coding | Atlassian, Thoughtworks and many product firms ask you to design classes for a parking lot, rate limiter or LRU cache, then extend it live | 30 minutes a week from Week 3: SOLID, common patterns, 12 LLD problems in Python with tests |
| Python depth and concurrency | "Why is this asyncio code slow?", GIL, threads vs processes, generators, memory | Fold into software craft: one deep-dive topic a fortnight, Weeks 1 to 12 |
| Senior behavioral | 6-year loops test ownership, conflict, influence, mentoring and failure, often against company values | Grow 8 STAR stories to 14, mapped to leadership themes; add a values drill before each onsite |
| Project deep dive | Interviewers grill one project for 45 minutes: architecture, trade-offs, failures, what you would change | One-page deep-dive sheet for each of 3 flagship projects, rehearsed in mocks |
| ML breadth questions | Rapid-fire: bias and variance, regularization, metrics, calibration, imbalance, leakage | Use the daily question-set skill, 10 questions a day from Week 3 |
| Company-specific prep | Databricks, Atlassian and Thoughtworks each run different loops | A 2-hour prep block in the week before every onsite |

## What is missing for GenAI engineer roles

- **RAG systems as their own module.** Chunking, embedding choice and fine-tuning, hybrid search, rerankers, vector index internals (HNSW, IVF-PQ), RAG evaluation (faithfulness, context recall) and Graph RAG vs vector RAG. You have built this at work, which is exactly why interviewers will go deep. Today it is only a slice of G3.
- **Distributed training.** Data parallel, DDP, FSDP and ZeRO, tensor and pipeline parallelism, mixed precision, gradient checkpointing. Databricks and NVIDIA ask this even of applied roles.
- **Cost and capacity math.** Tokens per second per GPU, cost per 1,000 requests, when to fine-tune vs prompt vs route to a smaller model, semantic caching.
- **Multimodal models.** VLMs for document understanding (Qwen-VL or similar). Your OCR invoice repo is the natural place: compare OCR plus LLM with a VLM.

## What is missing for FDE roles

- **The customer case round.** "A bank wants an agent for X; you have 45 minutes." Practise discovery questions, scoping, a phased plan, risks and ROI. Do one written case every 2 weeks from Week 8.
- **Timed builds.** Many FDE loops include a 2 to 4 hour take-home or live build of a working demo. Do one timed build a month on a weekend.
- **Data engineering basics.** Spark and Delta Lake, Airflow or Databricks jobs, and advanced SQL. Needed for Databricks and most data-heavy customers.
- **Enterprise plumbing.** OAuth and SSO, Azure networking (VNets, private endpoints), secrets, and integrating with a CRM or SharePoint. Your Bosch and MHP client work gives you stories here; write them down.
- **Live debugging.** "This service is slow in production; find out why." Practise with your own repos: break something, then diagnose it with logs, traces and metrics.

## What is missing for CV roles

- **Detection and segmentation depth.** YOLO internals, anchor-free heads, NMS and mAP by hand, IoU losses, Mask R-CNN, U-Net and Mask2Former. Today this is one week (Week 12).
- **3D perception for your thesis.** PointNet and PointNet++, sparse convolutions, BEV, LiDAR panoptic segmentation, the PQ metric, and open-vocabulary 3D (CLIP features lifted to points). Any CV interviewer will pick your thesis, so this needs a 2-week revision block.
- **Tracking and video.** SORT, DeepSORT, ByteTrack and multi-camera re-identification; this also feeds the DeepStream repo.
- **CV coding.** Implement IoU, NMS, conv2d and bilinear resize in NumPy; add them to the Deep-ML slot.
- **Edge trade-offs.** Pruning and distillation alongside INT8, and Jetson-style limits. The ViT and DeepStream work already gives you most of this.

## Difficulty: is the plan realistic?

Your budget is about 14 hours a week: 75 minutes on 5 weekdays plus two 3-hour weekend blocks and a short Sunday review. Here is what the tracker actually asks for, using realistic times (estimates):

| Track | Planned | Realistic |
| --- | --- | --- |
| DSA, SQL and ML coding (7 + 5 + 1) | 2.5 h | 5 h |
| Mon to Thu topics | 3.3 h | 5 h |
| Fri design problem and drill | 1 h | 1.5 h |
| Mock interviews (with prep) | 1 h | 1.5 to 3 h |
| Weekend build | 6 h | 6 to 8 h |
| Book chapter and paper | not budgeted | 2.5 h |
| Job search | not budgeted | 1.5 h |
| Sunday review | 1 h | 1 h |
| **Total** | **about 14 h** | **about 22 to 27 h** |

From Week 6 you will also have real interviews, at 3 to 6 hours each with preparation. Next to a full-time Bosch job, gym 4 times a week and an 11:30 PM bedtime, the plan as written is 60 to 90% over budget. The most likely failure is not missing one topic. It is falling behind in Week 4, then dropping the tracker.

## Recommendation: 30 weeks, buffers, and a trimmed scope

1. **Extend to 30 weeks, Dec 13, 2026 to Jul 11, 2027.** Add a buffer week after every 6 weeks (Weeks 7, 14, 21 and 28) with no new topics: catch up, revise, rest. Use the other 2 weeks for the new modules below.
2. **Keep the application dates.** Wave 1 still starts in Week 5 and Wave 2 in Week 10; hiring processes take 3 to 6 weeks, so learning and interviewing overlap anyway. An offer in Weeks 16 to 24 is still the target. The extra weeks protect the plan; they do not delay the job search.
3. **Tier every task.** Mark tracker rows Must, Should or Optional. When a week overruns, drop Optional first, never the Sunday review.
4. **Narrow proof of work to 3 flagship repos,** done deeply: model-serving-bench (Gap 1), the Honda voice agent in production shape (GenAI and FDE), and DeepStream with the LPS thesis (CV). The others get a light README and test pass. Interviewers open 2 or 3 repos at most.

**Cut or make optional**

- D10 mini inference engine build: read nano-vllm, skip building your own
- G4 ADK port: read ADK and A2A, skip the port
- Recommendation systems (Weeks 19 to 20): optional unless you target recsys teams
- Weight-space programming and deletion tuning: one evening each, as reading
- Fraud detector v2 and a second OCR weekend: optional
- Papers: one every 2 weeks instead of every week
- DSA: 5 NeetCode a week instead of 7 (NeetCode 150 core still fits in 30 weeks); keep 2 SQL and 1 ML coding
- Applications: 3 well-targeted applications a week plus referrals, not 5

**Add**

- RAG systems and vector search internals (2 weeks, Gap 2)
- Distributed training: DDP, FSDP, ZeRO, mixed precision (1 to 2 weeks, Monday track)
- Low-level design and Python concurrency (30 minutes a week, Weeks 3 to 20)
- CV depth: detection, segmentation, tracking and 3D perception for the thesis (2 weeks)
- FDE customer case every 2 weeks from Week 8, and one timed build a month
- Spark and Delta Lake basics (1 week; only if Databricks stays a target)
- Behavioral: 14 stories, a values drill, and a deep-dive sheet per flagship project
- Company-specific prep before every onsite

With these changes the weekly load comes to about 15 to 16 hours, which fits your routine with some slack.

## Your decision

**Chosen: A. 30 weeks, trimmed, with the additions.** Everything in the Cut and Add lists above is now in the 30-week tracker and the Curriculum. Options B (24 weeks, trimmed hard) and C (24 weeks with everything added) were not taken.
