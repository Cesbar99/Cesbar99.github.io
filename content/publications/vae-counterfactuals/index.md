---
reading_time: false
title: "Interpretable and Efficient Counterfactual Generation with Disentangled Variational Autoencoders"
authors:
  - me
  - Andrea Passerini
date: "2026-05-09T00:00:00Z"
publication_types: ["paper-conference"]
publication:
  name: "Machine Learning and Principles and Practice of Knowledge Discovery in Databases (ECML PKDD 2024 Workshops), Springer, CCIS 2559, pp. 147–173"
  short_name: "ECML PKDD 2024 Workshop"
peer_reviewed: true
featured: false
---

## Abstract

Among the various forms of post-hoc explanations for black box models, counterfactuals are among the most appealing for their intuitiveness and effectiveness. 
Long-standing issues in the field of counterfactual explanations regard the efficiency of the counterfactual search process, 
the likelihood of generated instances or their interpretability and in some cases even the validity of the explanations. 
In this work we present a generative framework capable of addressing all these issues. 
Our method leverages disentangled variational autoencoders to achieve two complementary objectives, 
namely generating high-quality instances and encouraging label disentanglement to gain full control over the decision boundary. 
This allows the model to sidestep expensive gradient based optimization to generate counterfactuals, which are instead directly generated according to the adversarial distribution. 
Preliminary results assess the effectiveness of the training procedure, the efficiency of the explanatory pipeline and the quality and interpretability of the explanations.

[Read the paper](https://doi.org/10.1007/978-3-032-25305-7_12)
