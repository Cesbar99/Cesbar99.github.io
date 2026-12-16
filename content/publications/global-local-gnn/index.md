---
reading_time: false
title: "On the Global and Local Calibration of Graph Neural Networks"
authors:
  - Francesco Ferrini
  - Veronica Lachi
  - Antonio Longa
  - me
  - Andrea Pugnana
  - Andrea Passerini
  - Manfred Jaeger
date: "2026-05-05T00:00:00Z"
publication_types: ["paper-conference"]
publication:
  name: "Towards Trustworthy Predictions: Theory and Applications of Calibration for Modern AI (AISTATS 2026 Workshop)"
  short_name: "AISTATS 2026 Workshop"
peer_reviewed: false
featured: false
---

## Abstract

Recent work on calibration of Graph Neural Networks (GNNs) has largely concluded
that GNNs are miscalibrated and typically under-confident on standard node classifica
tion benchmarks, motivating the development of graph-specific calibration methods
evaluated in terms of Expected Calibration Error (ECE) on citation datasets such as
Cora, Citeseer, and Pubmed. We revisit these conclusions and show that much
of the reported miscalibration is explained by hyperparameter choices rather than intrin
sic limitations of GNN architectures. Properly tuned classical GNNs achieve compa
rable ECE with respect to existing calibration methods. We further provide the first
study of local calibration in graph neural networks by computing Local Calibration Error
(LCE) ongraphdata. In particular, we adapt LCE to the graph setting by defining local
ity through distances in the node embedding space learned by the GNN. While global cali
bration errors are small, we observe higher local miscalibration. As future direction, cali
bration of GNNs should be further studied locally and on larger graph benchmarks rather
than relying solely on global metrics on small datasets.

[Read the paper](https://openreview.net/pdf?id=FHsEi0qz7t)
