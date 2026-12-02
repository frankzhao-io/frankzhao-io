# Hi, I'm Frank (`frankzhao-io`)

AI for Science, Multimodal Systems & Software Engineering Portfolio.

## Research & Engineering Projects

| Project | Domain | Status | Highlights |
| :--- | :--- | :--- | :--- |
| [grounded-chart-audit](https://github.com/frankzhao-io/grounded-chart-audit) | AI4Science / VLM | Active | Two-stage Bidirectional Grounded Hybrid chart–text statistical auditor (`F1 = 0.9899`, local `Qwen2.5-VL-7B` vs. `Gemini 3.5 Flash-Lite`, 78 open-access papers audited) |
| [quant-factor-engine](https://github.com/frankzhao-io/quant-factor-engine) | Quant AI / Backend | Done | Production-style market sentiment NLP, causal alpha factor evaluation (`RankIC`, 5-quantile, IS/OOS split), zero look-ahead backtester (`equal`/`inverse_vol`), FastAPI + SQLite + `/metrics` P95 telemetry, Docker & CI (`14` pytest invariants) |
| [async-market-pipeline](https://github.com/frankzhao-io/async-market-pipeline) | High-Concurrency Data Pipeline | Done | Asyncio market tick & financial news ingestion pipeline with bounded backpressure queue, token-bucket rate limiter, exponential backoff retries, Dead-Letter Queue (DLQ) replay, SQLite WAL batch persistence, P50/P95 telemetry, Docker & CI (`7` pytest tests) |
| [orderbook-sim](https://github.com/frankzhao-io/orderbook-sim) | Market Microstructure / Execution | Done | Price-Time Priority (FIFO) Limit Order Book matching engine & `Market Sweep` vs `TWAP` vs `VWAP` execution simulator, HiDPI L2 depth chart, FastAPI, Docker & CI (`5` pytest tests) |
| [agent-handoff-gate](https://github.com/frankzhao-io/agent-handoff-gate) | Multi-Agent Reliability | Active | Bidirectional epistemic handoff gating (`Pass@1 = 89.58%` local 7B / `100%` Gemini, `FCR = 0.00`, validated on `InfiAgent-DABench`) |
| [ai-ops-gateway](https://github.com/frankzhao-io/ai-ops-gateway) | LLMOps / AI Gateway | Active | OpenAI-compatible 3-tier router (`AST -> local 7B -> Gemini`) with semantic difficulty routing, true SSE streaming, multi-turn guardrails, per-tenant RPM/USD quotas & Docker (`95.0% Pass@1`, `-87.7%` cost on N=60 dev; `87.5% Pass@1`, `-97.9%` cost on N=24 held-out) |
| [neuro-evo-cars](https://github.com/frankzhao-io/neuro-evo-cars) | Neuroevolution / Simulation | Done | Zero-dependency 2D autonomous racing sandbox trained in real time via neuroevolution + 5-ray LiDAR sensors (`5` NN architectures, `7` spline tracks, Web Worker benchmark, `EN / 繁中` UI) — [Live Demo](https://frankzhao-io.github.io/neuro-evo-cars/) |
| [rubiks-cube-solver](https://github.com/frankzhao-io/rubiks-cube-solver) | Interactive 3D / Algorithms | Done | Zero-dependency 3D Canvas Rubik's Cube solver & trainer (`LBL`, `CFOP`, `Kociemba Two-Phase`, smart drag & 2D net paint) — [Live Demo](https://frankzhao-io.github.io/rubiks-cube-solver/) |
| [pathfinding-arena](https://github.com/frankzhao-io/pathfinding-arena) | Pathfinding / Algorithms | Done | Zero-dependency 2D grid pathfinding visualizer & 9-algorithm race sandbox (`A*`, `Bi-A*`, `JPS`, `IDA*`, `D* Lite`, 8 preset maps, `EN / 繁中` UI & Algorithm Guide) — [Live Demo](https://frankzhao-io.github.io/pathfinding-arena/) |
| [eco-boids](https://github.com/frankzhao-io/eco-boids) | Swarm Intelligence / Spatial Hash | Done | Zero-dependency Boids swarm sandbox (`Fish`, `Drone Mesh`, `Crowd Evacuation`, `Velocity Heatmap`) & `O(N²)` vs `Spatial Hash O(N)` multi-scale benchmark |
| [looped-transformer-lab](https://github.com/frankzhao-io/looped-transformer-lab) | Mechanistic Interpretability / Test-Time Compute | Done | Zero-dependency weight-tied Looped Transformer visualizer in pure JS `Float64Array` (`Pointer`, `Graph BFS`, `Carry-Ripple`, `Consensus`, Step Decision Trace, Early-Exit `ε`, `N=8/12` scaling, `EN / 繁中`) — [Live Demo](https://frankzhao-io.github.io/looped-transformer-lab/) |

<!-- Add new research repositories as rows above as your portfolio grows -->
