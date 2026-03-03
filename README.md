# Github-profile<div align="center">

# Aryan Verma
### ML Infrastructure Engineer · LLM Systems · Distributed Training · Inference Optimization

*I build the systems that make models run at scale — from distributed training to sub-millisecond inference.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/yourhandle)
[![X](https://img.shields.io/badge/X-000000?style=flat&logo=x&logoColor=white)](https://x.com/yourhandle)
[![Blog](https://img.shields.io/badge/Blog-FF5722?style=flat&logo=hashnode&logoColor=white)](https://yourblog.dev)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:you@domain.com)

</div>

---

## About Me

I'm an ML Infrastructure Engineer focused on the gap between research and production — the part most teams get wrong.

My work spans designing distributed training pipelines that scale across hundreds of GPUs, building low-latency inference servers for LLMs, and writing the tooling that makes ML teams move faster. I write systems-level code in Rust and Go when Python can't cut it, and I care deeply about correctness, throughput, and observability at every layer of the stack.

I don't just deploy models. I build the infrastructure that makes deploying models a non-event.

- 🔧 Currently focused on LLM serving infrastructure and inference-time compute optimization
- 📄 Implement research papers from scratch to understand them completely before productionizing
- 🛠️ Strong preference for building over adopting — I know when a custom solution beats off-the-shelf
- 📍 Open to roles at AI labs, infrastructure-focused startups, and frontier model companies

---

## Core Expertise

**ML & LLM Systems**
Distributed training (DDP, FSDP, pipeline/tensor parallelism), LLM fine-tuning at scale, RLHF pipelines (PPO, GRPO, DPO), model quantization (GPTQ, AWQ, SmoothQuant), speculative decoding, KV-cache optimization, mixture-of-experts routing.

**Inference Engineering**
Low-latency serving with continuous batching, PagedAttention, dynamic batching strategies, FlashAttention integration, ONNX/TensorRT export pipelines, custom CUDA kernel profiling, model compilation with `torch.compile`, quantization-aware inference.

**Distributed Systems**
Fault-tolerant training orchestration, gradient checkpointing strategies, all-reduce communication optimization (NCCL), asynchronous pipeline execution, checkpoint sharding, elastic training with job preemption handling.

**MLOps & LLMOps**
Experiment tracking, model versioning, dataset versioning, reproducible training pipelines, A/B evaluation frameworks, shadow deployment, canary rollouts for model updates, cost-aware serving decisions.

**Systems Programming**
High-performance CLI tooling in Go and Rust, lock-free data structures, async I/O, memory-mapped file I/O, zero-copy networking, custom serialization formats for tensor data.

**Infrastructure**
Kubernetes-native ML workloads (GPU scheduling, fractional GPU, topology-aware placement), Helm chart authoring, service mesh for model serving, Redis-backed feature stores, Kafka-driven streaming ingestion, gRPC service design, IaC with Terraform.

---

## Tech Stack

```
Languages       Python · Go · Rust · C++ (reading) · CUDA (profiling + kernels)
ML Frameworks   PyTorch · Hugging Face (Transformers, PEFT, Accelerate, TRL)
Inference       vLLM · TGI · TensorRT-LLM · ONNX Runtime · Triton Inference Server
Distributed     NCCL · DeepSpeed · Megatron-LM · Ray · Dask
Infra           Kubernetes · Docker · Helm · Terraform · Argo Workflows
Streaming       Kafka · Redis Streams · Faust
Databases       PostgreSQL · Redis · Qdrant · Weaviate · ChromaDB
Observability   Prometheus · Grafana · OpenTelemetry · Jaeger
CI/CD           GitHub Actions · ArgoCD · MLflow · DVC · Weights & Biases
Systems         Linux · gRPC · Protocol Buffers · AsyncIO · Tokio (Rust)
```

---

## Flagship Projects

### A · End-to-End ML Systems

#### `nexus-train` — Production Distributed Training Framework
> *Kubernetes-native distributed training orchestration for PyTorch workloads*

A full-stack training framework built on top of PyTorch FSDP and Kubernetes, designed for teams running multi-node GPU jobs in cloud environments. Supports elastic scaling, automatic checkpoint recovery on preemption, and topology-aware pod scheduling to minimize cross-node communication overhead.

**Stack:** Python · PyTorch · Go · Kubernetes · Argo Workflows · gRPC · Redis  
**Problem it solves:** Teams lose GPU-hours when jobs fail mid-run with no recovery. Most frameworks treat fault tolerance as an afterthought.  
**Architecture:** Custom controller in Go watches job state via K8s informers. Training processes communicate health via gRPC heartbeats. Checkpoints are sharded and streamed to object storage without halting the training loop. On node failure, surviving workers checkpoint, Argo reschedules, and training resumes from the last consistent state.  
**Impact:** Reduced GPU-hour waste from preemptions by ~70% in simulation. Supports jobs from single-node to 64-node clusters without code changes.

---

#### `streamforge` — Real-Time Feature Pipeline for Online ML
> *Kafka + Redis-backed streaming feature store with sub-10ms p99 serving latency*

An end-to-end feature engineering pipeline that ingests raw events via Kafka, computes features in a streaming fashion, and serves them at inference time with strict latency guarantees. Designed for recommendation and fraud detection workloads where freshness and speed both matter.

**Stack:** Python · Go · Kafka · Redis · PostgreSQL · gRPC · Docker  
**Problem it solves:** Most feature stores bolt streaming on top of batch systems, creating stale features and complex dual-path logic.  
**Architecture:** Stream processors written in Go consume Kafka partitions, apply windowed aggregations, and write to Redis with TTL. An offline reconciliation job syncs to PostgreSQL for consistency. The serving layer is a thin gRPC service in Go with connection pooling and circuit breaking.  
**Impact:** Achieved 6ms p99 feature retrieval at 80k RPS in load testing. Zero-downtime schema evolution via versioned feature namespaces.

---

### B · LLM & Inference Systems

#### `tensorgrid` — High-Throughput LLM Inference Server
> *Production LLM serving engine with continuous batching, PagedAttention, and speculative decoding*

A from-scratch LLM inference server supporting the LLaMA and Mistral model families. Implements continuous batching to maximize GPU utilization, PagedAttention for efficient KV-cache management, and draft-model speculative decoding for latency-sensitive endpoints.

**Stack:** Python · C++ (CUDA extensions) · Rust (HTTP layer) · gRPC · Redis · Docker  
**Problem it solves:** vLLM works, but treating it as a black box means you can't tune it for your traffic patterns. This project exists to understand and control every bottleneck.  
**Architecture:** Scheduler written in Python manages request queues and batching policy. CUDA kernels for attention are compiled via Triton. The HTTP frontend is a Rust service (Axum) that handles auth, rate limiting, and request fan-out. Redis tracks session state for multi-turn conversations.  
**Impact:** Reached 94% of vLLM throughput on LLaMA-3-8B while supporting custom batching policies and a fully observable request lifecycle.

---

#### `quant-bench` — Model Quantization & Inference Optimization Toolkit
> *Unified toolkit for quantizing, benchmarking, and profiling transformer inference*

A CLI-first toolkit for quantizing transformer models (INT8, INT4, GPTQ, AWQ) and benchmarking the accuracy/latency/memory tradeoff across backends. Integrates with `torch.compile`, TensorRT, and ONNX Runtime. Produces structured benchmark reports comparing backends across batch sizes and sequence lengths.

**Stack:** Python · PyTorch · TensorRT · ONNX Runtime · Rust (CLI)  
**Problem it solves:** Quantization tooling is fragmented. Teams end up with five scripts that don't talk to each other and benchmark results they can't reproduce.  
**Architecture:** Core quantization logic in Python with a Rust CLI frontend for ergonomics. Benchmark harness runs each configuration in isolated subprocesses to prevent GPU state contamination. Reports are emitted as structured JSON and rendered as terminal tables or HTML.  
**Impact:** Used to cut inference cost by 3x on a 7B model deployment by identifying the optimal quantization scheme for a given latency target.

---

### C · Distributed ML Projects

#### `torchwave` — Custom Distributed Training Engine
> *A minimal but serious distributed training engine built from first principles in Go + Python*

A research-grade distributed training engine implementing data parallelism, pipeline parallelism, and basic tensor parallelism from scratch. The communication backend is written in Go and wraps NCCL via CGo. The Python interface is a thin PyTorch-compatible layer.

**Stack:** Go · Python · PyTorch · NCCL (via CGo) · gRPC · Protocol Buffers  
**Problem it solves:** Understanding what frameworks like DeepSpeed actually do under the hood. Also: a minimal engine you can modify without reading a million lines of existing code.  
**Architecture:** Each worker process is managed by a Go supervisor that handles rendezvous, barrier synchronization, and graceful degradation on failure. AllReduce is implemented with ring-reduce logic before delegating to NCCL for production runs. Pipeline stages communicate via gRPC with backpressure.  
**Impact:** Trains GPT-2 (117M) on 8 GPUs at 91% scaling efficiency. Primarily a learning and research tool — but a rigorous one.

---

#### `raft-ps` — Fault-Tolerant Parameter Server
> *A parameter server with Raft-based consensus for consistent gradient aggregation*

A distributed parameter server that uses the Raft consensus algorithm to guarantee consistent gradient updates even under worker failures. Designed for async-SGD training workloads where stragglers are common and consistency matters.

**Stack:** Go · gRPC · Protocol Buffers · Raft (etcd/raft library) · Redis  
**Problem it solves:** Vanilla async parameter servers drop updates during failures silently. This makes training curves non-reproducible and hard to debug.  
**Architecture:** Parameter shards are managed by a Raft group. Workers push gradient deltas via gRPC. The leader applies updates and replicates to followers before acknowledging. Stale gradient filtering uses a bounded staleness window configurable per experiment.  
**Impact:** Zero lost gradient updates under simulated node failure in 8-worker experiments. Raft adds ~3ms latency per step on LAN, acceptable for large-batch training.

---

### D · Rust / Go Infrastructure Projects

#### `helix-db` — Vector Database Built from Scratch in Rust
> *An embeddable, HNSW-based vector database with a gRPC interface and persistence layer*

A vector database implemented in Rust, built around a custom HNSW (Hierarchical Navigable Small World) graph with a write-ahead log for durability. Designed to be embeddable in Rust services or deployed as a standalone gRPC server.

**Stack:** Rust · Tokio · gRPC (tonic) · RocksDB (for WAL/persistence) · Protocol Buffers  
**Problem it solves:** Existing vector DBs are either opaque hosted services or Python-first libraries that don't embed cleanly in systems code.  
**Architecture:** HNSW graph lives in memory with a mmap-backed persistence layer for fast cold starts. Writes go through a WAL before the graph is updated. Search is fully concurrent via `tokio::spawn` across graph layers. The gRPC server exposes insert, search, and delete with optional metadata filtering.  
**Impact:** 2.1M vectors indexed in under 40 seconds on a single core. 1ms median search latency at 95% recall@10 on ANN benchmarks.

---

#### `kestrel` — ML Artifact Registry CLI in Go
> *A fast, Git-like CLI for versioning ML artifacts: models, datasets, and configs*

A command-line artifact registry that tracks ML models, datasets, and evaluation results with content-addressed storage. Think Git for ML artifacts — with diff, tag, push, and pull semantics — but without the overhead of DVC or the opinionation of MLflow.

**Stack:** Go · PostgreSQL · S3-compatible storage · gRPC  
**Problem it solves:** DVC is slow and leaks into your Git history. MLflow's UI hides the registry behind a web server. Sometimes you just need a fast CLI that works offline.  
**Architecture:** Artifacts are chunked, hashed (BLAKE3), and stored in a content-addressed backend. The local cache avoids re-downloading unchanged chunks. Metadata (lineage, tags, metrics) lives in PostgreSQL. The CLI is a single static binary with no runtime dependencies.  
**Impact:** `kestrel pull model@v42` runs in 800ms for a 2GB model with a warm local cache. Used internally to manage 200+ model versions across three projects.

---

### E · Research Paper Implementations

#### `rlhf-lab` — PPO and GRPO from Scratch for LLM Alignment
> *Clean, well-documented implementations of PPO and GRPO for language model fine-tuning*

From-scratch implementations of Proximal Policy Optimization (PPO) and Group Relative Policy Optimization (GRPO) applied to language model alignment. Not wrappers around TRL — actual implementations of the algorithms with annotated code tracing each step back to the paper.

**Stack:** Python · PyTorch · Hugging Face Transformers · Accelerate · W&B  
**Papers:** [Schulman et al., 2017 — PPO](https://arxiv.org/abs/1707.06347) · [Shao et al., 2024 — DeepSeekMath/GRPO](https://arxiv.org/abs/2402.03300)  
**What makes it serious:** Reward model training, reference model KL penalty, advantage normalization, GAE — all implemented and tested. GRPO variant removes the critic and uses group-normalized rewards. Both match reported benchmark numbers on GSM8K.  
**Impact:** Training a 1.5B model with GRPO on math reasoning improved pass@1 by 11 points over SFT baseline.

---

#### `flashformer` — FlashAttention-2 in Pure Triton
> *A Triton implementation of FlashAttention-2 with causal masking and ALiBi positional bias*

A ground-up Triton implementation of the FlashAttention-2 algorithm, including the forward and backward passes, causal masking, and ALiBi positional bias support. Written to understand the tiling logic and memory access patterns — not as a production replacement for the official implementation.

**Stack:** Python · PyTorch · Triton  
**Paper:** [Dao, 2023 — FlashAttention-2](https://arxiv.org/abs/2307.08691)  
**Architecture:** Implements the block-tiling algorithm over Q/K/V matrices with online softmax normalization. The backward pass correctly handles the log-sum-exp recomputation trick. Benchmarked against `F.scaled_dot_product_attention` as a correctness and performance reference.  
**Impact:** Reaches 85% of official FlashAttention-2 TFLOP/s on A100. More importantly: I can explain every line of it.

---

#### `moe-core` — Sparse Mixture-of-Experts Routing
> *Implementation of Switch Transformer and Expert Choice routing from paper*

Clean implementations of Switch Transformer's top-1 routing and the Expert Choice routing strategy from "Mixture-of-Experts with Expert Choice Routing." Includes load balancing loss, expert capacity buffers, and auxiliary loss scheduling.

**Stack:** Python · PyTorch  
**Papers:** [Fedus et al., 2021 — Switch Transformer](https://arxiv.org/abs/2101.03961) · [Zhou et al., 2022 — Expert Choice](https://arxiv.org/abs/2202.09368)  
**Impact:** Verified expert collapse behavior under different auxiliary loss weights. Expert Choice routing shows measurably better load balance at the same model capacity.

---

### F · CLI Tools for ML Engineers

#### `mlx` — Experiment Tracker CLI (Lightweight W&B Alternative)
> *A terminal-first experiment tracker that stores runs locally and syncs optionally to a backend*

A no-dependency Python CLI for tracking ML experiments. Logs metrics, hyperparameters, artifacts, and system stats. Stores everything locally as structured JSON. Optional sync to a PostgreSQL backend for team sharing. Renders live training curves in the terminal via `rich`.

**Stack:** Python · Rust (optional TUI backend) · PostgreSQL · SQLite  
**Problem it solves:** W&B is great but requires internet, has privacy implications for sensitive models, and is overkill for solo research. MLflow requires a server. `mlx` is one binary.  
**Architecture:** `mlx run train.py` wraps your script, intercepts stdout for metric parsing, and writes to a local SQLite store. `mlx ui` renders a live table. `mlx diff run_42 run_43` shows what changed.  
**Impact:** Runs fully offline. 0ms logging overhead. Used across 5 active research projects.

---

#### `gpuwatch` — GPU Cluster Health Monitor
> *A terminal dashboard for monitoring multi-node GPU health, utilization, and job status*

A real-time terminal dashboard that aggregates GPU utilization, memory usage, temperature, power draw, and running job metadata across a multi-node cluster. Collects data via SSH + `nvidia-smi`, with optional Prometheus exporter mode.

**Stack:** Go · SSH · Prometheus · Grafana (optional) · Bubble Tea (TUI)  
**Problem it solves:** `nvidia-smi` requires SSH-ing into every node. Grafana dashboards need setup. Sometimes you just want one command that shows everything.  
**Impact:** Shows full 32-GPU cluster health in a single terminal view. Used daily during distributed training runs.

---

## Research Interests

- **Inference-time compute scaling** — test-time search, best-of-N sampling, process reward models
- **Efficient fine-tuning** — LoRA variants, sparse updates, mixture-of-experts adaptation
- **LLM alignment at scale** — online RLHF, reward model robustness, constitutional methods
- **Speculative decoding** — draft model selection, multi-token prediction, tree-structured drafts
- **Memory-efficient training** — activation checkpointing strategies, optimizer state sharding, ZeRO variants
- **Systems for long-context** — KV cache compression, sliding window attention, retrieval-augmented context

---

## What I'm Building Now

- **`tensorgrid` v2** — Adding multi-GPU speculative decoding and disaggregated prefill/decode (following the DistServe paper)
- **`helix-db` clustering** — Distributed HNSW with consistent hashing across nodes and cross-node graph edges
- **GRPO for code** — Applying GRPO to code generation with execution-based reward signals (no human labels)
- **Custom tokenizer benchmarker** — Profiling BPE vs Unigram vs WordPiece throughput at inference time

---

## Engineering Philosophy

**Understand before abstracting.** I implement papers and build systems from scratch not because it's always practical, but because it's the only way to know what's actually happening inside the abstraction. When something breaks at 3am, that knowledge is the difference between a 10-minute fix and a 3-hour debugging session.

**Observability is a first-class concern.** A training run with no metrics is a black box. A serving system with no traces is a liability. I treat instrumentation as part of the implementation, not a follow-up task.

**Performance claims require benchmarks.** "It's faster" means nothing without a number, a workload, and a baseline. I benchmark against real conditions, report p99 not just mean, and document what I didn't test.

**Simplicity over cleverness.** The best infrastructure is the kind that a new teammate can understand in 20 minutes. I write code for the engineer who has to debug it at 2am — often that engineer is me.

---

## Contact

I'm open to conversations about hard ML infrastructure problems, research engineering roles, and early-stage AI infrastructure companies.

**Email:** you@domain.com  
**LinkedIn:** [linkedin.com/in/yourhandle](https://linkedin.com/in/yourhandle)  
**X/Twitter:** [@yourhandle](https://x.com/yourhandle)  
**Blog:** [yourblog.dev](https://yourblog.dev) — I write about systems, inference, and paper implementations

---

<div align="center">
<sub>This profile is a working document. Projects are in active development. Stars and issues welcome.</sub>
</div>
