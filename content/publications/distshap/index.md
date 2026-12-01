---
title: "DistShap: Scalable GNN Explanations with Distributed Shapley Values"
date: 2025-06-27
tags: ["graph neural networks","explainability","Shapley values","distributed-memory","GPU programming"]
author: ["Selahattin Akkas","Aditya Devarakonda","Ariful Azad"]
description: "This paper presents DistShap, a distributed, multi-GPU algorithm for computing Shapley value-based explanations of GNN predictions"
summary: "We propose DistShap, a parallel algorithm that distributes Shapley value-based explanations of graph neural network predictions across multiple GPUs. DistShap samples subgraphs in a distributed setting, executes GNN inference in parallel across GPUs, and solves a distributed least squares problem to compute edge importance scores, scaling to GNN models with millions of features on up to 128 GPUs."
hiddenInList: true
cover:
    image: "splash.png"
    alt: "DistShap distributed Shapley value explanation pipeline"
    relative: true
editPost:
    URL: "https://arxiv.org/abs/2506.22668"
    Text: "52nd International Conference on Very Large Data Bases (VLDB'26)"

---

##### Download

+ [Paper](https://www.vldb.org/pvldb/vol19/p1731-azad.pdf)
+ [Preprint](https://arxiv.org/abs/2506.22668)

---

##### Abstract

With the growing adoption of graph neural networks (GNNs), explaining their predictions has become increasingly important. However, attributing predictions to specific edges or features remains computationally expensive. For example, classifying a node with 100 neighbors using a 3-layer GNN may involve identifying important edges from millions of candidates contributing to the prediction. To address this challenge, we propose DistShap, a parallel algorithm that distributes Shapley value-based explanations across multiple GPUs. DistShap operates by sampling subgraphs in a distributed setting, executing GNN inference in parallel across GPUs, and solving a distributed least squares problem to compute edge importance scores. DistShap outperforms most existing GNN explanation methods in accuracy and is the first to scale to GNN models with millions of features by using up to 128 GPUs on the NERSC Perlmutter supercomputer.

---

##### Figure 9: Scalability of DistShap across GPUs

![](figure.png)

---

##### Citation

Selahattin Akkas, Aditya Devarakonda and Ariful Azad, "DistShap: Scalable GNN Explanations with Distributed Shapley Values", *Proceedings of the VLDB Endowment*, 19(8): 1731-1739, 2026. https://doi.org/10.14778/3811243.3811247

```latex
@article{akkas2026distshap,
      title={DistShap: Scalable GNN Explanations with Distributed Shapley Values},
      author={Selahattin Akkas and Aditya Devarakonda and Ariful Azad},
      journal={Proceedings of the VLDB Endowment},
      volume={19},
      number={8},
      pages={1731--1739},
      year={2026},
      doi={10.14778/3811243.3811247},
}
```

---
