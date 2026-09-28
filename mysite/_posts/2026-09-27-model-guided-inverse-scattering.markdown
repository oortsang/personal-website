---
layout: post
title: "A Model-Guided Neural Network Method for Inverse Scattering"
date: 2026-09-27
---

{% comment %}
![Diagram]({{"assets/research-projects/hpscnn_architecture_top.svg" | relative_url}})
{:.main-diagram style="width: 90%"}

![Diagram]({{"assets/research-projects/hpscnn_architecture_bottom.svg" | relative_url}})
{:.main-diagram style="width: 90%"}

![Diagram]({{"assets/research-projects/hpscnn_architecture_both.svg" | relative_url}})
{:.main-diagram style="width: 90%"}
{% endcomment %}

![Diagram]({{"assets/research-projects/hpscnn_architecture_both.svg" | relative_url}})
{:.main-diagram .zoomable style="width: 100%"}

Architecture of the proposed method. The top row depicts the overall structure, while the bottom row is a zoomed-in view of each refinement block. FYNet (from [Fan and Ying, 2022](http://dx.doi.org/10.4310/AMSA.2022.v7.n1.a2)) is a neural network architecture that takes in single-frequency measurements.
At step $$t$$, $$k_t$$ indicates the wave frequency, $$d_{k_t}$$ represents the scattered wave measurements for $$k_t$$, $$\hat q_{k_{t-1}}$$ is the incoming estimate of the scattering object, and $$\hat q_{k_t}$$ is the estimate of the scattering object to be produced. The forward model is $$\mathcal{F}_{k_t}[\cdot]$$ (i.e., sends scattering objects to wave measurements), while the adjoint of its Jacobian is $$\mathrm{D}\mathcal{F}_{k_t}[\cdot]^*$$.
{:.caption}


_Note: this work has been accepted by the Journal of Computational Physics._

The inverse scattering problem is a computationally challenging reconstruction task in wave-based imaging. In addition to enabling real-world applications---like medical imaging, remote sensing, and non-destructive testing---the inverse scattering problem is interesting to study as a classic example of an ill-posed, nonlinear inverse problem. The goal is to image the interior of an object based on how waves traveling through the object get scattered.

In [our previous work]({{ site.baseurl }}{% link _posts/2025-04-15-MFISNets.markdown %}), we designed a neural network that performs the reconstruction task in a sequence of "progressive refinement" steps, each using wave scattering measurements of a higher frequency.

In this project, we design a neural network with access to physical knowledge, in the form of a numerical partial differential equation (PDE) solver (i.e., a physical simulator).
As in our previous work, this method starts at low frequencies and progressively refines an estimate of the scattering object using measurements of increasing frequencies. The introduction of a PDE solver enables much more accurate reconstructions and improved data efficiency, since the neural components no longer need to re-learn the known physics from data.

At refinement step $$t$$, the method first uses a PDE solver to compare the incoming estimate of the scattering object (i.e., it sends $$\hat{q}_{k_{t-1}} \mapsto \mathcal F_{k_t}[\hat{q}_{k_{t-1}}]$$) with wave scattering measurements of a given frequency ($$d_{k_t}$$).
Next, the method differentiates through this PDE solve to find the negative gradient of the estimate's error in measurement space with respect to $$d_{k_t}$$ (in the diagram, this is indicated by $$\mathrm{D}\mathcal F_{k_t}[\hat{q}_{k_{t-1}}]^* (d_{k_t}-\mathcal{F}_{k_{t}}[\hat{q}_{k_{t-1}}])$$).

The gradient contains information about how to improve the incoming estimate, but it still requires additional processing for effective use.
In classical optimization-based methods to inverse scattering, the gradient information may be incorporated by solving an expensive linear system (such as in the Gauss-Newton algorithm). Our method bypasses this step by applying a convolutional neural network (the choice is loosely motivated by the linear operator from Gauss-Newton). In addition to being fast, the neural network incorporates prior information about the scattering objects expected in the dataset; for example, our experiments suggest improved robustness to noise as compared with the classical methods.

Please see our pre-print on arXiv for the full set of experiments. Our code is available on GitHub, and data used for the training and experiments is on Zenodo.

- Pre-print: [Read on arXiv](https://arxiv.org/pdf/2512.10123)
- Code: [View on GitHub](https://github.com/oortsang/Model-Guided-ISP)
- Data: [Download from Zenodo](https://doi.org/10.5281/zenodo.21939522)