# Lyndon Carlson

**I lead AI strategy and build the open-source systems behind it.** Director of the AI Practice at [Trissential](https://www.trissential.com), founding CTO of ChatLPO, and founder of [Lautum.AI](https://lautum.ai) — turning the evaluation and governance control plane that every serious AI platform grows into a product.

I work at the seam between executive AI strategy and production systems engineering: defining how organizations move from fragile prompt pilots to governed, statistically evaluated, custom-model agent systems — and publishing the runnable code, post-mortems, and weights so other builders can verify every claim.

---

### Open-source repositories (organized by system boundary)

#### 1. Custom LLM Serving & Post-Training Systems
- **[vllm-scale-to-zero-gateway](https://github.com/lyncar98/vllm-scale-to-zero-gateway)** (`v0.4.0`) — Scale-to-zero EKS inference gateway in front of vLLM with Karpenter/KEDA GPU autoscaling, single-GPU NVIDIA Blackwell SM120 (`g7.2xlarge`) `W4A16_NVFP4` serving manifests (`1,300.5 tok/s`, `$0.538 / 1M` output tokens), `25s` S3-to-NVMe weight staging, and a `512`-token Hybrid GatedDeltaNet KV/prefix-cache sizer.
- **[hybrid-moe-posttraining](https://github.com/lyncar98/hybrid-moe-posttraining)** (`v0.4.0`) — Pre-training dataset mixture & contamination auditor (`mix_audit.py`), QLoRA & NLL-anchored DPO recipes, NVIDIA ModelOpt `0.49.0` mixed-precision `W4A16_NVFP4` + `FP8` quantization (`71.9 GB` &rarr; `21.8 GiB` with `-0.38 pp` drift), and powered McNemar/Wilson-CI statistical release gates (`eval_gate.py`).
- **Public Hugging Face Checkpoints:** [`ChatLPO/qwen36-chile-sft-v3-nvfp4`](https://huggingface.co/ChatLPO/qwen36-chile-sft-v3-nvfp4) (production Blackwell NVFP4 checkpoint + BF16 LoRA adapter + `n=310` hidden eval artifacts) · [`ChatLPO/qwen36-35b-a3b-travel-latam-mixed-qlora`](https://huggingface.co/ChatLPO/qwen36-35b-a3b-travel-latam-mixed-qlora) (Run 1 EOS failure post-mortem artifact).

#### 2. Agent Evaluation, Governance & Security
- **[agent-eval-harness](https://github.com/lyncar98/agent-eval-harness)** — Uniform code / calibrated-LLM-judge / human grader registry, `pass@1` / `pass@k` / `pass^k` consistency scoring, and an `org -> project -> agent` governance standards cascade.
- **[rag-injection-redteam](https://github.com/lyncar98/rag-injection-redteam)** — Canary-based indirect prompt-injection red-team harness for RAG and tool-using agents, with per-family vulnerability triage and a CLI release gate.

#### 3. Declarative Multimodal Systems
- **[brandforge](https://github.com/lyncar98/brandforge)** — Brand-as-Code: declare a brand's full visual and copy kit in one JSON spec; BrandForge diffs desired vs. live state, synthesizes assets on Luma `uni-1` + Anthropic Claude, and tracks cost like Terraform for creative assets.

#### 4. Software Architecture & Python Foundations
- **[aequum](https://github.com/lyncar98/aequum)** — Composable 12-package Python hexagonal (ports & adapters) toolkit (`core`, `di`, `fastapi`, `sqlalchemy`, `redis`, `s3`, `resilience`, and observability).
- **[hexagonal-python-reference](https://github.com/lyncar98/hexagonal-python-reference)** — Standalone, zero-framework multi-domain reference application demonstrating strict inward dependency rules enforced by automated architectural boundary tests.

---

### Featured engineering writing

- **Custom-Model Inference & Post-Training Series (`Qwen3.6-35B-A3B` on AWS EKS & Blackwell SM120):**
  1. [“Plan My Whole Year”: The Request That Made Us Build Our Own Model](https://medium.com/@lyndon.carlson/plan-my-whole-year-the-request-that-made-us-build-our-own-model-18d82c57751a)
  2. [Before Our First Token: Building Inference That's Safe to Turn On](https://medium.com/@lyndon.carlson/before-our-first-token-building-inference-thats-safe-to-turn-on-dfa3d7df6a40)
  3. [The Agent Is the Workload: Sizing Qwen3.6 for Real Agent Tasks](https://medium.com/@lyndon.carlson)
  4. [We fine-tuned a 35B model and it forgot how to stop talking](https://medium.com/@lyndon.carlson)
- **[The model is not your security boundary: red-teaming indirect prompt injection in RAG and agents](https://medium.com/@lyndon.carlson)** — why the most dangerous LLM vulnerability lives in retrieved data, and how to gate releases against it.
- **[Everyone Is Building AI Agents. Almost Nobody Is Evaluating Them Correctly.](https://medium.com/@lyndon.carlson)** — what production-grade evaluation, `pass^k` consistency, and release governance actually look like.
- **[The Forward Deployed Engineering Operating System: A Practitioner's Blueprint](https://medium.com/@lyndon.carlson)** — five architectural and operating decisions that separate a compounding FDE practice from bespoke consulting.
- **[The Regulation Showed Up in My Architecture Diagram Before It Showed Up in the Law](https://medium.com/@lyndon.carlson)** — how NIST AI RMF, ISO/IEC 42001, and the EU AI Act become a queryable control plane.

---

### Connect

[LinkedIn](https://www.linkedin.com/in/lyndon-carlson/) · [X / @LyndonCarlsonAI](https://x.com/LyndonCarlsonAI) · [Medium](https://medium.com/@lyndon.carlson) · [Hugging Face (`ChatLPO`)](https://huggingface.co/ChatLPO) · [YouTube](https://www.youtube.com/channel/UCuDDzWG6Ge7gv0jDRYyUU1Q) · [Trissential](https://www.trissential.com)

📍 Minneapolis, Minnesota

*I write, speak, and ship open-source infrastructure around applied AI systems, post-training, evaluation, and governance. Issues, benchmarks, and pull requests are always welcome.*
