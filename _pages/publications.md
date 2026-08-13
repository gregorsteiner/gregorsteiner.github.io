---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

## Working Papers

* **Inference on Counterfactual Distributions using Martingale Posteriors**  
  **Gregor Steiner**, Mark Steel  
  [[arXiv](https://arxiv.org/abs/2607.24143)] [[Code](https://github.com/gregorsteiner/CausalMP)]   
* **Scalable Multivariate Martingale Posteriors**  
  **Gregor Steiner**, David Huk, Mark Steel  
  Accepted at *The 9th Workshop on Tractable Probabilistic Modeling @ UAI 2026*  

## Peer-reviewed Publications

* **Possibilistic Instrumental Variable Regression with Potentially Invalid Instruments**  
  **Gregor Steiner**, Jeremie Houssineau, Mark Steel  
  *Proceedings of the 42nd Conference on Uncertainty in Artificial Intelligence*, PMLR 337:6537–6553, 2026  
  [[Proceedings](https://proceedings.mlr.press/v337/steiner26a.html)] [[arXiv](https://arxiv.org/abs/2511.16029)] [[Code](https://github.com/gregorsteiner/PossibilisticIV)]  
* **Bayesian Model Averaging in Causal Instrumental Variable Models**  
  **Gregor Steiner**, Mark Steel  
  *Journal of Applied Econometrics*, 41(5):669–683, 2026  
  [[Journal](https://doi.org/10.1002/jae.70070)] [[arXiv](https://arxiv.org/abs/2504.13520)] [[Code](https://github.com/gregorsteiner/gIVBMA-Code)] [[Julia package](https://github.com/gregorsteiner/gIVBMA.jl)]

## Discussion Contributions

* **Contribution to the Discussion of ‘Parameterizing and Simulating from Causal Models’ by Evans and Didelez**  
  **Gregor Steiner**, Mark Steel  
  *Journal of the Royal Statistical Society Series B*, 86(3):580–582, 2024  
  [[Journal](https://doi.org/10.1093/jrsssb/qkae021)] [[Code](https://github.com/gregorsteiner/Evans_Didelez_2023)]

<script>
  // Open all external links in the page content in a new tab.
  document.querySelectorAll('.archive a[href^="http"]').forEach(function (a) {
    if (a.hostname !== window.location.hostname) {
      a.setAttribute('target', '_blank');
      a.setAttribute('rel', 'noopener');
    }
  });
</script>
