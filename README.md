<div align="center">

<!-- Full-Width Stanford Cardinal Red Banner -->
<img src="https://capsule-render.vercel.app/api?type=rect&color=8C1515&height=130&section=header&text=Quantifying%20Contextual%20Decay%20in%20Multi-Turn%20LLMs&fontSize=32&fontColor=FFFFFF&fontAlignY=50" width="100%" alt="Quantifying Contextual Decay in Multi-Turn LLMs" />

<br/>

<!-- Animated Stanford Red Typing Subtitle -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=8C1515&center=true&vCenter=true&width=760&lines=Multi-Turn+LLM+Inference+%7C+Interactive+Software+Engineering;Semantic+Decay+%7C+KV-Cache+Expansion+%7C+MCDA+OPI+Benchmark;ChatGPT+(OPI+83.94)+%7C+Claude+(76.51)+%7C+Gemini+(69.18)" alt="Typing SVG" />

<br/>

**End-to-End Quantitative Audit Framework · ChatGPT · Claude · Gemini**

<p>
  <a href="https://colab.research.google.com/drive/1QkwQfBJKK6J-WIR3rNYmbEVclH6b8Vmi">
    <img src="https://img.shields.io/badge/OPEN%20IN-COLAB-8C1515?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Open in Colab" />
  </a>
  <img src="https://img.shields.io/badge/PARETO%20RANK%201-CHATGPT%20(83.94)-FFFFFF?style=for-the-badge&labelColor=555555" alt="Pareto Rank 1" />
  <img src="https://img.shields.io/badge/MAX%20THROUGHPUT-45.8%20TOK%2FS-8C1515?style=for-the-badge&labelColor=555555" alt="Max Throughput" />
  <img src="https://img.shields.io/badge/PYTHON-3.9%2B-FFFFFF?style=for-the-badge&labelColor=2E2D29" alt="Python 3.9+" />
</p>

</div>

---

<img src="https://img.shields.io/badge/OVERVIEW-8C1515?style=for-the-badge" alt="Overview" />

An end-to-end quantitative audit framework designed to evaluate and profile multi-turn inference dynamics, semantic context degradation, Key-Value (KV) cache expansion, and computational throughput across frontier causal language decoders (**ChatGPT**, **Claude**, and **Gemini**) within iterative software engineering workflows.

Prevailing evaluation suites (`HumanEval`, `MBPP`) evaluate language models almost exclusively under static, memoryless, single-turn prompts. This repository operationalizes a multi-phase benchmarking harness that tracks the transition from high-level architectural specification (**Phase 1, T1**) to low-level algorithmic implementation and refactoring (**Phase 2, T2**). It formalizes an auditable, Pareto-optimal **Overall Performance Index (OPI)** via Multi-Criteria Decision Analysis (**MCDA**) backed by an auditable 4-tier concentric topological knowledge network.

---

<img src="https://img.shields.io/badge/KEY%20HIGHLIGHTS-8C1515?style=for-the-badge" alt="Key Highlights" />

- **Dynamic Multi-Turn Harness:** Tracks cumulative operational degradation and contextual drift across sequential prompt transitions (`T1 → T2`) rather than isolated single-turn prompts.
- **Multi-Dimensional Metrics:** Measures token expansion factors, dense cosine semantic retention, cross-entropy reference perplexity drift, and real hardware execution throughput.
- **Pareto-Optimal Decision Engine (OPI):** Unifies fragmented single-dimensional evaluations (speed vs. accuracy vs. memory) into an objective, normalized scalar index via Multi-Criteria Decision Analysis (**MCDA**).
- **Topological Provenance Graph:** Projects the decision Directed Acyclic Graph (**DAG**) into an auditable 4-tier concentric relational knowledge network to ensure transparent mathematical lineage for model selection.

---

<img src="https://img.shields.io/badge/SYSTEM%20ARCHITECTURE-8C1515?style=for-the-badge" alt="System Architecture" />

1. **Phase 1: Multi-Turn Conversation Sampling (T1 to T2)**  
   Simulates iterative developer interactions moving from architectural schema definitions (**T1**) to low-level algorithmic code synthesis and unit testing (**T2**).

2. **Phase 2: Contextual Drift and Computational Profiling**  
   Extracts token expansion rates, dense contextual cosine similarity, external cross-entropy reference perplexity drift, wall-clock latency, and token generation throughput.

3. **Phase 3: MCDA and Concentric Topological Mapping**  
   Synthesizes multidimensional attributes into the Overall Performance Index (**OPI**), mapping the computational DAG into an auditable concentric network for enterprise model deployment explainability.

---

<img src="https://img.shields.io/badge/BENCHMARK%20SUMMARY-8C1515?style=for-the-badge" alt="Benchmark Summary" />

### 1. Multi-Turn Inference Dynamics Across Frontier Decoders

| Model | Task Accuracy | Semantic Retention | Token Expansion | Ref. Perplexity | Latency | Throughput | OPI (/100) | Pareto Rank |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **ChatGPT** | **73.2%** | **93.0%** | **1.25×** | **62.2** | 14.21 s | 38.4 tok/s | **83.94** | **Rank 1** |
| **Claude** | 68.4% | 88.5% | 1.48× | 74.8 | **10.93 s** | 41.2 tok/s | 76.51 | Rank 2 |
| **Gemini** | 64.1% | 81.2% | 1.82× | 88.1 | 16.54 s | **45.8 tok/s** | 69.18 | Rank 3 |

### 2. Key Empirical Findings

- **The Pareto-Optimal Frontier:** While **Gemini** achieves the highest raw decoding speed (`45.8 tokens/s`) and **Claude** minimizes total execution time (`10.93 s`), **ChatGPT** defines the Pareto frontier (`OPI = 83.94`, **Rank 1**) by balancing high semantic fidelity (`93.0%`), bounded token expansion (`1.25×`), and minimal perplexity degradation (`62.2`).
- **KV-Cache Bloating:** Unconstrained continuation expansion in extended dialogues leads to disproportionate memory pressure on backend KV-caches, demonstrating that single-turn benchmarks fail to reflect operational serving costs in production developer environments.

---

<img src="https://img.shields.io/badge/GETTING%20STARTED-8C1515?style=for-the-badge" alt="Getting Started" />

### Prerequisites
- **Python 3.9+**
- API keys for target decoders (**OpenAI**, **Anthropic**, **Google Cloud Vertex / AI Studio**)

### Installation
Clone the repository and install required packages:

```bash
pip install -r requirements.txt
```

### Interactive Reproduction
Run directly in Google Colab: [Open Notebook](https://colab.research.google.com/drive/1QkwQfBJKK6J-WIR3rNYmbEVclH6b8Vmi)
