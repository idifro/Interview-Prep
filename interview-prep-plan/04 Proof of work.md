# Proof of work

The goal is 6 to 8 pinned repos that each pass the software craft repo checklist (Curriculum, track D), with one LinkedIn post per repo. I reviewed 6 of your 7 repos on Nov 20 (finance-dashboard was rate-limited by GitHub, so I'll check it next). Honda\_Voice\_Agent is already the most production-shaped: it has uv, tests, evals, docker-compose, .env.example and docs. The others are mostly research or POC code with no Dockerfile, tests or CI.

## Fix before you post anything

- [ ] You: rewrite the LPS\_Model README from your final deck (the current one is the older OpenScene log with an HPC path)
- [ ] You: add a "My contribution" section to the AI-FraudCall-Detector README

## Profile (Week 1)

- [ ] Replace the bio ("Tech-Enthusiast with passion in IOT, Analytics/Product domain") with "GenAI and ML engineer: RAG, agents, CV, production ML"
- [ ] Add a profile README with a one-paragraph intro and links to the pinned repos and LinkedIn
- [ ] Pin the repos below and unpin or archive the old college projects (blogApp, BrinkGYM\_App, UrbanDictionary)

## Your repos, in the order to work on them

| # | Repo | Today | Upgrade to production grade | Weeks |
| --- | --- | --- | --- | --- |
| 1 | [LPS\_Model](https://github.com/idifro/LPS_Model) (thesis; flagship with DeepStream) | Research code, PyTorch 1.7 with MinkowskiEngine on HPC, Apache-2.0 | New README from the final deck (problem, $40 a scene, pipeline diagram, results tables, demo GIF); a Dockerfile or pinned conda env; a single-scene inference script; weights on Hugging Face; link the thesis report | 1 to 3; deep-dive sheet in Week 12; thesis revision in Week 18 |
| 2 | [Honda\_Voice\_Agent](https://github.com/idifro/Honda_Voice_Agent) (flagship, in progress) | LiveKit, Sarvam STT and TTS, Azure OpenAI, Supabase; tests, evals, docker-compose | Dockerfile for the worker; GitHub Actions running tests and evals on every push; LICENSE; deploy on Azure Container Apps; traces and a per-turn latency table; CRM through MCP; stateful service on Kubernetes; a 2-minute demo video | 1 to 4, v2 in 15 to 18, then G10 to G12 (22 to 27) |
| 3 | [finance-dashboard](https://github.com/idifro/finance-dashboard) (in progress) | Not reviewed yet | Tests, types, Docker, CI; a categorization model in MLflow; an MCP server; exposed over A2A; deployed with a public link | 3 to 6 |
| 4 | [OCR\_LLM\_invoice](https://github.com/idifro/OCR_LLM_invoice) | GPT-4.1 vision extraction, CLI and FastAPI, .env.example | Week 5 light pass: Pydantic schema validation with retries, a Dockerfile that pins Poppler, tests on synthetic invoices. This repo then becomes the baseline for the VLM project below (Weeks 18 to 21). A strong FDE story: document AI for operations | 5, then baseline in 18 |
| 5 | [Optimizing\_Vision\_Transformers](https://github.com/idifro/Optimizing_Vision_Transformers) | Notebooks and an Excel file, no requirements | Light pass: requirements or pyproject, tests, and the ONNX and TensorRT path. The serving work itself lives in model-serving-bench | 13 |
| 6 | [AI-FraudCall-Detector](https://github.com/idifro/AI-FraudCall-Detector) (team fork) | BERT, Gemma LoRA, Qdrant, FastAPI, Streamlit, live demo; two backends | Optional v2: one FastAPI backend, docker-compose, cleanup, tests and CI. Only if time allows after G11 | Optional |
| 7 | [breaking\_data\_fintech\_app](https://github.com/idifro/breaking_data_fintech_app) | One commit, local paths, no license | Lowest priority. Decide in Week 6: archive it or fold it into the finance dashboard | Decide in Week 6 |

## New repos from this plan

Three flagship repos carry the interview story: **model-serving-bench** (Gap 1, all 30 weeks, README and deep-dive sheet in Week 21), **Honda\_Voice\_Agent** (Gap 2, deep-dive sheet in Week 27), and **deepstream-smart-store** with LPS\_Model (CV, Weeks 8 to 12). Go deep on these three rather than wide on all of them.

Other new repos: rag-eval-harness (G4, Weeks 8 to 9), agent-harness (G6 and G8, Weeks 12 to 18), legal-reference-llm (Weeks 22 to 25), and one small repo per timed build (Weeks 6, 11, 16, 20 and 29). The habit app stays deferred until after an offer. The MHP inference service is worth more than any side project if you can share numbers from it (without client code).

### VLM project: vlm-invoice-bench (Weeks 18 to 21)

The next step after your ViT optimization work: the same question (how much accuracy do you keep as you make the model cheaper and faster?) asked of a vision-language model on a real task. It builds on OCR\_LLM\_invoice and uses only public invoice and receipt data, never client documents.

1. Week 18, data and baseline: map a public set (SROIE, CORD or DocILE) to one JSON schema; score zero-shot Qwen2.5-VL-3B and your OCR plus LLM pipeline on field-level F1.
2. Week 19, fine-tune: LoRA on Qwen2.5-VL-3B (PaliGemma 2 as the fallback) with PEFT and TRL; same eval.
3. Week 20, quantize: AWQ or GPTQ INT4, plus FP8 or INT8; accuracy for each format.
4. Week 21, serve and ship: vLLM for every variant (TensorRT-LLM as an extra row if time allows); a table of accuracy vs latency (p50 and p95), GPU memory, throughput and cost per 1,000 pages; README, Gradio demo, and the rows added to model-serving-bench. LinkedIn post in Week 22.

The resume line in CARL form: context (document extraction costs and errors), action (fine-tuned, quantized and served a 3B VLM), result (field F1 and cost per 1,000 pages vs the GPT-4.1 and OCR baselines), learning (where quantization hurts dense text).

### Optional stretch: V-JEPA for robotics (Week 29, only after the VLM project ships)

Scoped down on purpose: frozen V-JEPA video features plus a small action head that predicts robot joint angles, trained on public demonstrations and evaluated in MuJoCo (Isaac Sim if you have the GPU). Skip it if the VLM project or the Legal LLM is behind. It is a research-flavoured talking point for CV and world-model roles, not a flagship.

## LinkedIn: 2 posts a month, one per shipped repo

| When | Post |
| --- | --- |
| Week 2 | Finished M.Tech at IISc: open-vocabulary LiDAR panoptic segmentation without manual labels, with a results table and a demo GIF |
| Week 4 | A multilingual voice agent for a two-wheeler showroom: architecture and per-turn latency |
| Week 6 | Invoice extraction with GPT-4.1 vision: schema validation, retries and field accuracy |
| Week 9 | Finance dashboard with an MCP server: ask Claude where your money went |
| Week 12 | DeepStream smart store on a 6 GB laptop GPU: FPS per camera stream |
| Week 15 | RAG evaluation harness on public legal text: chunking and rerankers measured |
| Week 22 | VLM invoice benchmark: fine-tuned and quantized Qwen2.5-VL-3B vs OCR plus LLM, accuracy vs latency, memory and cost; plus the serving benchmark (eager vs ONNX vs TensorRT vs Triton vs Ray vs KServe) |
| Week 25 | Fine-tuned 1.5B LLM vs an NER model for legal references |
| Week 29 | The Honda voice agent in production: evals in CI, guardrails, dashboards |

Each post follows one shape: the problem in one line, what you built, one table or chart, one lesson, the repo link. Keep client work generic, with no MHP or Bosch internals. Comment on 3 posts a week from engineers at your target companies to build the referral list for Week 5.
