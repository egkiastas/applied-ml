# Vangelis Gkiastas: ML Engineering & Data Science Portfolio

I'm an ML Engineer and Data Scientist. Most of my professional work lives in private company repos, so this
page collects what I build in my own time. Each project below is its own repository, with code, tests and
committed results. Each one sets out to answer a question, reports what it measured, and says where things
didn't work.

## Projects

### [tool-calling-grpo](https://github.com/egkiastas/tool-calling-grpo): RL fine-tuning of a small LLM for tool use

Can a 4B model get reliably better at multi-step tool use if it is rewarded on whether its tool calls actually
*worked*? I built a sandboxed 21-tool environment (also served over MCP), 3,150 tasks with execution-verified
gold answers, and an eval harness with paired statistics and an error taxonomy. I then trained Qwen3-4B with
SFT and GRPO.

- GRPO raises test success from **89.0% to 93.7%** (paired Δ +4.7 pts, 95% CI +1.0 to +8.7).
- On held-out templates it falls to 84.7%, so the gain doesn't generalise. The error analysis shows why.
- SFT on public function-calling data made the model *worse* (69.7%), and BFCL didn't notice.

`Qwen3` · `GRPO` · `SFT` · `transformers` · `MCP` · `FastAPI` · `Gradio` · `BFCL`

### [realtime-recsys-platform](https://github.com/egkiastas/realtime-recsys-platform): streaming music recommendations

Recommendations that react to what a listener is doing right now. Yambda-50M events are replayed into
Redpanda, turned into session features in Feast/Redis, and served by a FastAPI retrieve → rank → re-rank
pipeline. MLflow handles champion/challenger and shadow scoring, Prometheus/Grafana handle monitoring, and
Evidently runs drift checks.

- Full pipeline: **Recall@10 0.072 / NDCG@10 0.061**, vs 0.043 / 0.038 for the best single candidate source.
- **4.8 ms p50 / 8.9 ms p99** per request inside the API. A listen reaches the online store in 41 ms p50.
- A test checks offline/online feature parity against Feast's point-in-time join, and they match exactly.

`Redpanda` · `Feast` · `Redis` · `FastAPI` · `PyTorch two-tower` · `Faiss` · `LightGBM LambdaRank` · `MLflow` · `Grafana`

### [doc-extraction-vlm](https://github.com/egkiastas/doc-extraction-vlm): receipt extraction with vision-language models

Receipts in, validated JSON out. I compare OCR + LLM, a small VLM zero-shot, the same VLM fine-tuned with LoRA,
and Donut, on accuracy, latency, cost, image corruptions and an out-of-distribution set. The service adds
schema validation, arithmetic checks, calibrated confidence and a human review queue.

- Qwen3-VL-2B zero-shot: **F1 81.8** vs 73.0 for OCR + LLM, and far more robust to rotation (−5 vs −30 pts).
- LoRA on 800 receipts takes it to **F1 94.1** and stays general out of distribution. Donut scores 90.5
  in-domain and 13.7 outside it.
- Calibrated auto-accept handles **17% of receipts with every amount correct**.

`Qwen3-VL` · `LoRA / PEFT` · `docTR` · `Donut` · `Ollama` · `pydantic` · `calibration`

### [incrementality-lab](https://github.com/egkiastas/incrementality-lab): causal inference on a 14M-user ad experiment

Criteo's public randomized ad experiment, analysed the way I'd want before trusting a lift number. Is the
randomization clean? What is the real effect? When could the test have stopped? And who should see the ads
under a budget? ([write-up](https://egkiastas.github.io/incrementality-lab/))

- True lift is **+18.6% (95% CI 17.8–19.3)**, not the naive +27%. The randomization passes the usual checks
  and is still imbalanced.
- At a 10% budget, X-learner uplift targeting captures **79% of all incremental visits**.
- Peeking at a t-test 100 times gives 38% false positives in A/A tests, and an mSPRT keeps it at 3%.

`AIPW` · `CUPED / CUPAC` · `IV` · `mSPRT` · `X-learner (EconML)` · `LightGBM` · `polars` · `DuckDB`

## Earlier work

Earlier notebook case studies on classic DS problems, kept in [`earlier-work/`](earlier-work). The data is private, so they're for reading rather than re-running.

| Case study | Question |
|---|---|
| [Customer churn](earlier-work/customer-churn) | Which customers are likely to churn, and what drives it? |
| [Price optimization](earlier-work/price-optimization) | What price maximises revenue per product? |
| [User monetization](earlier-work/user-monetization) | Which users will buy a subscription? |
| [Profile ranking](earlier-work/profile-ranking) | How do you re-rank experts so outreach goes to those most likely to respond? |

## Contact

[LinkedIn](https://www.linkedin.com/in/vangelis-gkiastas/) is the easiest way to reach me.
