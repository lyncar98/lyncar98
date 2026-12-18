# Lyndon Carlson

**I lead AI strategy and build the open-source systems behind it.** Director of the AI Practice at [Trissential](https://www.trissential.com), founding CTO of ChatLPO, and founder of [Lautum.AI](https://lautum.ai) — turning the evaluation and governance control plane that every serious AI platform grows into a product.

I work at the seam between executive AI strategy and production systems engineering: defining how organizations move from fragile prompt pilots to governed, statistically evaluated, custom-model agent systems — and publishing the runnable code, post-mortems, and weights so other builders can verify every claim.

---

### Open-source repositories (organized by system boundary)

#### 1. Custom LLM Serving & Post-Training Systems
- **[vllm-scale-to-zero-gateway](https://github.com/lyncar98/vllm-scale-to-zero-gateway)** (`v0.4.0`) — Scale-to-zero EKS inference gateway in front of vLLM with Karpenter/KEDA GPU autoscaling, single-GPU NVIDIA Blackwell SM120 (`g7.2xlarge`) `W4A16_NVFP4` serving manifests (`1,300.5 tok/s`, `$0.538 / 1M` output tokens), `25s` S3-to-NVMe weight staging, and a `512`-token Hybrid GatedDeltaNet KV/prefix-cache sizer.
- **[hybrid-moe-posttraining](https://github.com/lyncar98/hybrid-moe-posttraining)** (`v0.4.0`) — Pre-training dataset mixture, 13-gram contamination & Modulo-11 RUT/PII auditor (`mix_audit.py`), QLoRA & NLL-anchored DPO recipes, NVIDIA ModelOpt `0.49.0` mixed-precision `W4A16_NVFP4` + `FP8` quantization (`71.9 GB` &rarr; `21.8 GiB`), and closed-world statutory + powered McNemar/Wilson-CI release gates (`eval_gate.py`: `50%` &rarr; `100%` clean EOS, `44.7%` &rarr; `91.5%` decree-verified delivery).
- **Public Hugging Face Checkpoints:** [`ChatLPO/qwen36-chile-sft-v3-nvfp4`](https://huggingface.co/ChatLPO/qwen36-chile-sft-v3-nvfp4) (production Blackwell NVFP4 checkpoint + BF16 LoRA adapter + `n=310` hidden eval artifacts) · [`ChatLPO/qwen36-35b-a3b-travel-latam-mixed-qlora`](https://huggingface.co/ChatLPO/qwen36-35b-a3b-travel-latam-mixed-qlora) (Run 1 EOS failure post-mortem artifact).

#### 2. Agent Evaluation, Governance & Security
- **[agent-eval-harness](https://github.com/lyncar98/agent-eval-harness)** — Uniform code / calibrated-LLM-judge / human grader registry, `pass@1` / `pass@k` / `pass^k` consistency scoring, and an `org -> project -> agent` governance standards cascade.
- **[rag-injection-redteam](https://github.com/lyncar98/rag-injection-redteam)** — Canary-based indirect prompt-injection red-team harness for RAG and tool-using agents, with per-family vulnerability triage and a CLI release gate.

#### 3. Declarative Multimodal Systems
- **[brandforge](https://github.com/lyncar98/brandforge)** — Brand-as-Code: declare a brand's full visual and copy kit in one JSON spec; BrandForge diffs desired vs. live state, synthesizes assets on Luma `uni-1` + Anthropic Claude, and tracks cost like Terraform for creative assets.

#### 4. Software Architecture & Python Foundations
- **[production-agent-loop](https://github.com/lyncar98/production-agent-loop)** (`week-01`) — *1% Better Systems Engineering* weekly series: starting from a ~90-line pure-Python agent loop (`typing.Protocol` seam, `MappingProxyType` frozen frames, 1-to-1 `tool_call_id` invariant) and layering one production invariant every week (monotonic budgets, $O(1)$ `deque` rate limits, pause/resume continuations, queue-decoupled streaming, short-transaction CAS leases + crash repair, DNS-pinned SSRF egress, and zero-downtime keyring rotation).
- **[aequum](https://github.com/lyncar98/aequum)** — Composable 12-package Python hexagonal (ports & adapters) toolkit (`core`, `di`, `fastapi`, `sqlalchemy`, `redis`, `s3`, `resilience`, and observability).
- **[hexagonal-python-reference](https://github.com/lyncar98/hexagonal-python-reference)** — Standalone, zero-framework multi-domain reference application demonstrating strict inward dependency rules enforced by automated architectural boundary tests.

---

### Technical writing ([Medium `@lyndon.carlson`](https://medium.com/@lyndon.carlson))

#### 1% Better Systems Engineering (`production-agent-loop`)
1. **[Week 1: The 35-Line Agent Loop Is a Lie (Seams and the Transcript Invariant)](https://github.com/lyncar98/production-agent-loop/blob/main/docs/week-01-seams-and-transcript-invariant.md)** *(Dec 2026)* — decoupling loop state machines via `typing.Protocol` + `ScriptedModel`, enforcing real value immutability (`MappingProxyType`), and preventing mid-batch `HTTP 400` session corruption ([`production-agent-loop` `tag: week-01`](https://github.com/lyncar98/production-agent-loop/tree/week-01)).

#### Custom-Model Inference, Post-Training & Cloud Infrastructure (`Qwen3.6-35B-A3B` on AWS EKS & Blackwell SM120)
1. **[“Plan My Whole Year”: The Request That Made Us Build Our Own Model](https://medium.com/@lyndon.carlson/plan-my-whole-year-the-request-that-made-us-build-our-own-model-18d82c57751a)** *(Nov 2026)* — why chained curriculum planning broke frontier API unit economics and pushed us to own our model stack.
2. **[Before Our First Token: Building Inference That’s Safe to Turn On](https://medium.com/@lyndon.carlson/before-our-first-token-building-inference-thats-safe-to-turn-on-dfa3d7df6a40)** *(Nov 2026)* — scale-to-zero vLLM on EKS, the private auth/metering gateway in front of it, and safe GPU startup controls.
3. **[The Agent Is the Workload: Sizing Qwen3.6 for Real Agent Tasks](https://medium.com/@lyndon.carlson/the-agent-is-the-workload-sizing-qwen3-6-for-real-agent-tasks-93b70093c886)** *(Nov 2026)* — sizing hybrid GatedDeltaNet + GQA KV memory and concurrency around multi-step agent trajectories.
4. **[We fine-tuned a 35B model and it forgot how to stop talking](https://medium.com/@lyndon.carlson/we-fine-tuned-a-35b-model-and-it-forgot-how-to-stop-talking-990a0e2edcc4)** *(Nov 2026)* — how our first 35B MoE fine-tune passed `0.999` FP8 cosine parity while failing clean EOS termination on 3 of 4 prompts.
5. **[Part 5 (Open-Source Technical Writeup): Stopping on a Dime, Refusing Fake Laws, and Running in 4-Bit on One $2.52/hr Blackwell GPU](https://github.com/lyncar98/hybrid-moe-posttraining/blob/main/docs/part5-blackwell-nvfp4-curriculum-engine.md)** *(Dec 2026)* — closed-world statutory grading, `3.07×` ModelOpt `W4A16_NVFP4` on Blackwell `g7.2xlarge`, `512`-token GatedDeltaNet prefix alignment, and `193s` cold-boot scaling math.
6. **[Migrate First, Optimize Second: How Our AWS Migration Paid Off Early](https://medium.com/@lyndon.carlson/migrate-first-optimize-second-how-our-aws-migration-paid-off-early-63403bc57c4d)** *(Oct 2026)* — cloud migration sequencing and FinOps lessons setting up the AWS foundation underneath our inference stack.

#### Agent Evaluation, AI Security & Continuous Governance
- **[Everyone Is Building AI Agents. Almost Nobody Is Evaluating Them Correctly.](https://medium.com/@lyndon.carlson/everyone-is-building-ai-agents-almost-nobody-is-evaluating-them-correctly-2e6e0e3a426d)** *(May 2026)* — what production-grade evaluation, `pass@1` / `pass@k` / `pass^k` consistency, calibrated judges, and release governance actually look like ([`agent-eval-harness`](https://github.com/lyncar98/agent-eval-harness)).
- **[The model is not your security boundary: red-teaming indirect prompt injection in RAG and agents](https://medium.com/@lyndon.carlson/the-model-is-not-your-security-boundary-red-teaming-indirect-prompt-injection-in-rag-and-agents-e6dd378d5e59)** *(Jun 2026)* — why the most dangerous LLM vulnerability lives in retrieved data, and how to gate releases against it ([`rag-injection-redteam`](https://github.com/lyncar98/rag-injection-redteam)).
- **[The Regulation Showed Up in My Architecture Diagram Before It Showed Up in the Law](https://medium.com/@lyndon.carlson/the-regulation-showed-up-in-my-architecture-diagram-before-it-showed-up-in-the-law-8a4c6887fa6b)** *(May 2026)* — how NIST AI RMF, ISO/IEC 42001, and the EU AI Act stop being static binders and become a queryable control plane.
- **[Who Owns AI After It Ships?](https://medium.com/@lyndon.carlson/who-owns-ai-after-it-ships-9e17c58cee8f)** *(Jul 2026)* — why approval is point-in-time, accountability persists, and every material model or prompt change creates an evidence delta.
- **[When the Auditor Becomes the Attacker](https://medium.com/@lyndon.carlson/when-the-auditor-becomes-the-attacker-b51aafa025dd)** *(Jul 2026)* — what third-party AI security incidents mean for enterprise assurance, supply-chain trust boundaries, and responsible AI governance.

#### Forward Deployed Engineering & Frontier AI Strategy
- **[The Forward Deployed Engineer, Explained](https://medium.com/@lyndon.carlson/the-forward-deployed-engineer-explained-86af15eae737)** *(May 2026)* — what Anthropic, OpenAI, and Google are actually hiring for at the seam of product engineering and enterprise deployment.
- **[The Forward Deployed Engineering Operating System: A Practitioner’s Blueprint](https://medium.com/@lyndon.carlson/the-forward-deployed-engineering-operating-system-a-practitioners-blueprint-449b8cd571e9)** *(Jun 2026)* — five architectural and operating decisions that separate a compounding FDE capability from bespoke consulting.
- **[Kimi K3 is not the story. China is rewriting the economics of frontier AI](https://medium.com/@lyndon.carlson/kimi-k3-is-not-the-story-china-is-rewriting-the-economics-of-frontier-ai-ce59d8f3c69e)** *(Jul 2026)* — why open-weight MoE efficiency and collapsing token economics shift durable moats toward domain data, evaluation harnesses, and workflow integration.

---

### Connect

[LinkedIn](https://www.linkedin.com/in/lyndon-carlson/) · [X / @LyndonCarlsonAI](https://x.com/LyndonCarlsonAI) · [Medium](https://medium.com/@lyndon.carlson) · [Hugging Face (`ChatLPO`)](https://huggingface.co/ChatLPO) · [YouTube](https://www.youtube.com/channel/UCuDDzWG6Ge7gv0jDRYyUU1Q) · [Trissential](https://www.trissential.com)

📍 Minneapolis, Minnesota

*I write, speak, and ship open-source infrastructure around applied AI systems, post-training, evaluation, and governance. Issues, benchmarks, and pull requests are always welcome.*
