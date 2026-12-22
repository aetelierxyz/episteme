---
schema_version: 1
id: pu_2021_push_pull
type: article
title: Push–Pull Gradient Methods for Distributed Optimization in Networks
authors:
- Pu, Shi
- Shi, Wei
- Xu, Jinming
- Nedić, Angelia
year: 2021
venue: IEEE Transactions on Automatic Control
volume: '66'
issue: '1'
pages: 1-16
publisher: Institute of Electrical and Electronics Engineers
doi: 10.1109/TAC.2020.2972824
arxiv: '1810.06653'
isbn: null
url: https://doi.org/10.1109/TAC.2020.2972824
url_free: https://arxiv.org/abs/1810.06653
related: []
version: preprint
rights_tier: C
rights_license: LicenseRef-arXiv-nonexclusive-1.0
rights_license_url: https://arxiv.org/licenses/nonexclusive-distrib/1.0/
rights_basis: none
rights_commercial: false
rights_derivatives: false
rights_share_alike: false
rights_holder: null
rights_evidence: 'arXiv abstract page 1810.06653, license link: http://arxiv.org/licenses/nonexclusive-distrib/1.0/ The arXiv PDF (v4) carries no license statement. Crossref license array of the version of record: IEEE license.'
rights_verified: 2026-12-22
rights_attribution: null
rights_hold: false
rights_note: null
files: []
abstract_included: true
abstract_basis: arxiv-cc0
keywords:
- Distributed optimization
- Convex optimization
- Directed graph
- Network structure
- Linear convergence
- Random-gossip algorithm
- Spanning tree
topics:
- distributed-optimization
- consensus
summary_status: pending
---

# Push–Pull Gradient Methods for Distributed Optimization in Networks

Pu, Shi; Shi, Wei; Xu, Jinming; Nedić, Angelia (2021). IEEE Transactions on Automatic Control 66(1), 1-16.

## Abstract

> In this paper, we focus on solving a distributed convex optimization problem in a network, where each agent has its own convex cost function and the goal is to minimize the sum of the agents' cost functions while obeying the network connectivity structure. In order to minimize the sum of the cost functions, we consider new distributed gradient-based methods where each node maintains two estimates, namely, an estimate of the optimal decision variable and an estimate of the gradient for the average of the agents' objective functions. From the viewpoint of an agent, the information about the gradients is pushed to the neighbors, while the information about the decision variable is pulled from the neighbors hence giving the name "push-pull gradient methods". The methods utilize two different graphs for the information exchange among agents, and as such, unify the algorithms with different types of distributed architecture, including decentralized (peer-to-peer), centralized (master-slave), and semi-centralized (leader-follower) architecture. We show that the proposed algorithms and their many variants converge linearly for strongly convex and smooth objective functions over a network (possibly with unidirectional data links) in both synchronous and asynchronous random-gossip settings. In particular, under the random-gossip setting, "push-pull" is the first class of algorithms for distributed optimization over directed graphs. Moreover, we numerically evaluate our proposed algorithms in both scenarios, and show that they outperform other existing linearly convergent schemes, especially for ill-conditioned problems and networks that are not well balanced.

Source: arXiv record [1810.06653](https://arxiv.org/abs/1810.06653), metadata under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

## Scientific Summary

Not yet written.

## Engineering Summary

Not yet written.

## Application Summary

Not yet written.

## Card license

Summaries: © Convective Systems, L.L.C., [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Front matter: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The work keeps the license in `rights_license`.
