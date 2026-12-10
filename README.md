<h1 align="center">Gioia Zheng</h1>

<p align="center">
M.Sc. Computer Science · TU Darmstadt<br>
B.Sc. Applied Computer Science and Artificial Intelligence · Sapienza University of Rome
</p>

<p align="center">
<a href="https://gioiazheng.github.io">Website</a> ·
<a href="https://huggingface.co/GioiaZheng">Hugging Face</a> ·
<a href="https://www.linkedin.com/in/gioiazheng/">LinkedIn</a> ·
<a href="mailto:gioia.zheng.stud@gmail.com">Email</a> ·
<a href="https://gioiazheng.github.io/cv/Gioia_Zheng_CV.pdf">CV</a>
</p>

---

## About Me

Primary focus: Information Retrieval, RAG/LLM Evaluation, and Reproducible ML
Systems. Secondary direction: exact evaluation of reinforcement-learning agents.

I study information retrieval and retrieval-augmented generation, focusing on
when improvements in retrieval do—or do not—lead to more accurate and grounded
answers.

My work combines controlled retrieval and generation experiments with paired
evaluation, observability, failure analysis, versioned manifests, and
inspectable artifacts.

---

## Technical Report

**[Fixed Shrinkage for Predictive AI Evaluation with Few Observed Labels](https://openreview.net/forum?id=unVHJGkE8n)**

Gioia Zheng. Accepted technical report, Predictive AI Evaluation Competition
(PAIEC) at NeurIPS 2026 · November 2026. Selected for poster presentation.

[NeurIPS record](https://neurips.cc/virtual/2026/loc/sydney/183117) · [OpenReview](https://openreview.net/forum?id=unVHJGkE8n) · [Code and reproduction instructions](https://github.com/GioiaZheng/paiec-2026)

---

## Selected Work

| Project | Focus | Current scope |
| --- | --- | --- |
| [rag-observatory](https://github.com/GioiaZheng/rag-observatory) · [Live Space](https://huggingface.co/spaces/GioiaZheng/rag-observatory) · [Toy Dataset](https://huggingface.co/datasets/GioiaZheng/rag-observatory-toy-traces) | Trace-based analysis for RAG systems | Research prototype for inspecting retrieved evidence, generated answers, execution traces, and failure labels |
| [msmarco-genqa](https://github.com/GioiaZheng/msmarco-genqa) · [Benchmark Runs](https://huggingface.co/datasets/GioiaZheng/msmarco-genqa-benchmark-runs) | Retrieval-augmented generation on MS MARCO | Retrieval, reranking, generation, grounding analysis, paired statistical evaluation, and reproducible experiment reports |
| [q-learning-exploitability](https://github.com/GioiaZheng/q-learning-exploitability) · [Evidence Map](https://gioiazheng.github.io/projects/q-learning-exploitability/) | Exact agent evaluation and controlled failure analysis | Adversarial backups and D4 evidence pooling reduced force-loss policies from 6/6 to 0/6 under matched Q-update budgets |
| [Public research artifacts](https://huggingface.co/GioiaZheng) | Reusable evidence for evaluation work | Hugging Face datasets / Spaces, versioned reports, release archives, manifests, and trace examples connected back to the source repositories |

---

## Selected Open-Source Contributions

Only merged, publicly verifiable contributions are listed here.

| Ecosystem | Contributions and evidence |
| --- | --- |
| Open RAG Eval | Preserved input query order when loading RAG results and added a regression test. [vectara/open-rag-eval#162](https://github.com/vectara/open-rag-eval/pull/162) |
| MTEB | Fixed duplicate counting for symmetric STS pairs. [embeddings-benchmark/mteb#4958](https://github.com/embeddings-benchmark/mteb/pull/4958)<br/><br/>Updated GermanGovService retrieval to the v2 dataset. [embeddings-benchmark/mteb#5323](https://github.com/embeddings-benchmark/mteb/pull/5323)<br/><br/>Added checks requiring reproducible run settings for newly submitted results. [embeddings-benchmark/results#676](https://github.com/embeddings-benchmark/results/pull/676)<br/><br/>Added model language-scope display on leaderboard cards. [embeddings-benchmark/leaderboard-frontend#31](https://github.com/embeddings-benchmark/leaderboard-frontend/pull/31) |
| Pyserini | Fixed M-BEIR instruction lookup from cache-home paths. [castorini/pyserini#2655](https://github.com/castorini/pyserini/pull/2655) |

---

## Current Research

**Research question:** When does better retrieval improve grounded generation,
and when do conventional evaluation metrics hide the failure?

**Current study:** Cross-dataset retrieval and reranking evaluation on MS MARCO,
TREC-DL, SciFact, and NFCorpus, including retrieval-depth sensitivity,
candidate coverage, and query-level failure analysis.

**Secondary direction:** Exact evaluation of reinforcement-learning agents
under worst-case opponents.
