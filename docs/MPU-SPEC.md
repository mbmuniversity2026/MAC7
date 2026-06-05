# MPU Spec: MBM Processing Unit

MPU is the MAC7 heterogeneous compute runtime.

## Definition

MPU is a software scheduler that sees all available compute as a capability graph:

- CPU
- RAM
- disk
- GPU
- TPU/NPU
- local model runtimes
- campus worker PCs
- online inference providers when policy allows

It maps jobs onto the best available compute while respecting privacy, role, budget, latency, and hardware fit.

## Job Types

- LLM chat completion
- LLM prompt prefill
- token generation stream
- embeddings
- reranking
- RAG indexing
- STT/TTS
- OCR
- code compile
- code test
- notebook execution
- web search/fetch
- file transform

## Scheduling Inputs

- user id and role
- data class
- workspace id
- job type
- model requirements
- compiler/runtime requirements
- max tokens
- max seconds
- max memory
- network permission
- locality requirement
- available devices
- queue depth
- health and heartbeat age

## Scheduling Output

```json
{
  "job_id": "uuid",
  "route": "local|campus|worker|online",
  "target": "device-or-worker-id",
  "backend": "cpu|cuda|rocm|metal|directml|vllm|ollama|docker|provider",
  "policy": {
    "max_seconds": 60,
    "max_tokens": 4096,
    "network": false,
    "audit": true
  }
}
```

## Hard Rules

- Prefer local execution for private files when local compute can finish within budget.
- Never send restricted campus data to online providers unless policy explicitly permits it.
- Never run untrusted student code directly on a host worker.
- Never route jobs to stale workers.
- Never let a model/tool loop continue after repeated identical action hashes or budget exhaustion.
- Never schedule unbounded work; every job must have a queue, lease, timeout, cancellation path, and audit id.

## First Scheduler Score

Start simple:

```text
score =
  latency_weight * estimated_latency_ms
  + load_weight * normalized_queue_depth
  + fit_penalty
  + privacy_penalty
  + cost_penalty
  + stale_penalty
```

Then add learned estimates from real telemetry.

## Fastest Practical MPU

Use speed strategies in this order:

1. Route to the smallest local model or local CPU task when it meets quality and privacy requirements.
2. Use prompt prefix caching and RAG chunk caching before calling a larger model.
3. Keep likely models warm before scheduled classes/labs.
4. Batch embeddings and low-priority requests.
5. Use speculative decoding where the backend supports it.
6. Use tensor/pipeline parallelism only when the model backend explicitly supports it.
7. Fall back to online providers only when policy and data class permit.

## MPU UI

Expose MPU through two views:

- Compact table for real operations: job, user role, route, worker, queue time, token/sec, status.
- Optional animated graph for understanding: local CPU, GPU, worker PCs, online provider, and job flow.

The animated graph must be pausable and lazy-loaded.
