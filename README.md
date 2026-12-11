# Hi there, I am Şefika Efeoglu 👋

**Research Scientist · Knowledge Graphs · Continual Learning · LLMs for Relation Extraction**

I build **trustworthy, continually learning AI systems that turn unstructured text into reliable knowledge graphs**, combining large language models with symbolic knowledge such as ontologies and SHACL constraints.

[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Profile-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=Go4pPI0AAAAJ&hl=en)
[![Blog](https://img.shields.io/badge/Website-sefeoglu.github.io-222222?logo=githubpages&logoColor=white)](https://sefeoglu.github.io/)
[![Email](https://img.shields.io/badge/Email-Contact%20me-D14836?logo=gmail&logoColor=white)](mailto:sefikaefeoglu@gmail.com)

> 🎓 **Open to postdoctoral positions** in knowledge graphs, neuro-symbolic AI, continual learning, and trustworthy LLMs. Feel free to [reach out](mailto:sefikaefeoglu@gmail.com).

---

## 👩‍🔬 About Me

I am a **Research Scientist** at the [Semantic Data Systems and Knowledge Engineering Group](https://www.senckenberg.de/en/collection/sdmc/) of the **Senckenberg Data Analysis and Modeling Center**, where I generate knowledge graphs, including taxonomies and multimodal KGs, from historical scientific literature.

My **PhD research at FU Berlin** focused on **continual learning and relation extraction for knowledge graph completeness**. Before that, I earned a **Master's degree in Data Science** from Universität Potsdam and a **Bachelor's degree in Computer Engineering** from Ege University, İzmir, where I specialized in the Semantic Web.

---

## 🧭 Research Agenda

My work connects three areas:

1. **LLM-based Relation Extraction:** retrieval-augmented and prompt-based methods that extract relations from text without task-specific training.
2. **Continual Learning:** models that learn new relations over time without catastrophically forgetting earlier ones, plus rigorous tools to evaluate them.
3. **Neuro-Symbolic Knowledge Engineering:** ontologies and SHACL-based symbolic memory that ground LLM outputs and reduce hallucinations.

**Research interests:** 🕸️ Knowledge Graphs · 💚 Ontology Engineering · 🧠 Continual Learning & Adversarial Training · 🛡️ Robustness in Machine Learning · 🧩 Cognitive Science

---

## ⭐ Highlights

- 🏆 My *Semantic Web Journal* article on RAG-based relation extraction was **selected as one of three impactful Semantic Web Journal articles of the past three years** for an **invited presentation at the ISWC 2026 main conference**.
- 📚 Journal publications in the **Semantic Web Journal**, **IEEE Access**, and the **Journal of Web Semantics**.
- 🛠️ Open-source author of [**CREvaluator**](https://github.com/sefeoglu/cre-evaluation-toolkit), a Python library for continual learning evaluation that is available on PyPI.

---

## 📢 News & Publications

- 🆕 **New Library** — [CREvaluator](https://github.com/sefeoglu/cre-evaluation-toolkit) v0.1.0 is out: continual learning evaluation metrics for Python. Install it with `pip install crevaluator`.

- 🎉 **Journal Article** — *"SHACL-Based Symbolic Memory for Continual Relation Extraction and Hallucination Resolution"* — [Journal of Web Semantics](https://www.sciencedirect.com/science/article/pii/S1570826826000181) (Special Issue on Knowledge Engineering Automation).

- 📰 **Journal Paper** — *"Large Language Models for Continual Relation Extraction"* — [IEEE Access](https://ieeexplore.ieee.org/document/11478401/).

- 🩷 **Journal Paper** — *"Retrieval-Augmented Generation-based Relation Extraction"* — [Semantic Web Journal](https://journals.sagepub.com/doi/full/10.1177/22104968251385519). Selected for an invited presentation at the ISWC 2026 main conference.

- 📖 **Book Chapter** — *Hybrid AI for Healthcare* is online!

- 📚 **Public Service** — Systematic literature review of my PhD thesis: [CRE4KGC_papers](https://github.com/sefeoglu/CRE4KGC_papers)

➡️ Full publication list: [Google Scholar](https://scholar.google.com/citations?user=Go4pPI0AAAAJ&hl=en)

---

## 🚀 Featured Projects

- **[Memory-based MCP for Local-to-Global KG Generation with AI Agents](https://github.com/sefeoglu/eu-ai-act-ontology/tree/v0.2)**
  An ontology- and agent-based approach for scalable knowledge graph construction.

- **[CREvaluator — Continual Learning Evaluation Metrics for Python](https://github.com/sefeoglu/cre-evaluation-toolkit)**
  ![Python 3.10+](https://img.shields.io/badge/Python-%3E%3D3.10-3776AB?logo=python&logoColor=white) ![MIT License](https://img.shields.io/badge/License-MIT-2A7A62.svg) ![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-426A8C.svg)

  A lightweight library for measuring performance across sequential learning tasks, with a unified API for:
  - 📈 **Accuracy trajectories:** average accuracy, learning accuracy, and normalized AUC
  - 🔁 **Transfer & forgetting:** backward transfer (BWT), forward transfer (FWT), and average forgetting
  - 🎯 **More metrics:** precision, recall, seen/unseen-class accuracy, RMSE, reward, and elapsed time
  - 📊 **Visualization:** accuracy-matrix heatmaps, learning curves, and summary plots

  ```bash
  pip install crevaluator
  ```

  ```python
  from CREvaluator.metrics import ContinualLearningMetrics

  report = ContinualLearningMetrics(accuracies, baseline_accuracies=baselines).summary()
  print(report["backward_transfer"], report["forward_transfer"])
  ```

  📖 [Documentation](https://crevaluator-continual-learning-evaluation-metrics-for-python.readthedocs.io/en/latest/)

---

## 🤝 Collaboration

I'm happy to collaborate on **knowledge graph construction, LLM-based information extraction, continual learning, and ontology engineering**. If you use any of my code, please cite or reference the relevant repository. Thanks! 🙂
