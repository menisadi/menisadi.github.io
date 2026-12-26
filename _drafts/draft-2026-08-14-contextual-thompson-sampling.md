---
layout: single
title: "Thompson Sampling: Picking a Workout Without a Coach"
description: A from-scratch walkthrough of contextual Thompson Sampling — the core idea, the disjoint linear-Gaussian model, the Sherman-Morrison update, the Cholesky sampling trick, and what the exploration knob actually does.
toc: true
toc_sticky: true
date: 2026-08-14
collection: posts
mathjax: true
tags:
  - thompson sampling
  - contextual bandits
  - bayesian statistics
  - machine learning
  - exploration vs exploitation
---

<!-- note: one-line italic subtitle, like the other posts. Running joke: "the world's laziest personal trainer" -->

## Background

<!-- note: open with the toy problem, maybe tie it to why I got into this -->

- Toy setup: an app suggests a workout every morning: **easy** / **moderate** / **hard**
- Context: how tired you feel, 0 to 1
- Reward: completed = win, skipped / gave up = no win
- No ground truth: you only see the outcome of the action that was picked → **bandit problem**
- Why the naive approaches fall short:
  - **Has to be contextual**: right intensity when exhausted ≠ when fresh; "always moderate" ignores the input
  - **Has to keep exploring**: greedy can lock onto "easy" after a few lucky wins; "moderate" never gets a fair shot
- Thompson Sampling = contextual + explores by itself
- Roadmap: the idea → the model → implementation → the one knob

## The core idea of Thompson Sampling

- Keep a posterior over each action's true reward
- To pick an action:
  1. Draw **one sample** from each posterior
  2. Pick the highest sample (**greedy** on the samples)
- No exploration bonus, no exploration rate
- Exploration comes from step 1: uncertain action → wide posterior → its sample sometimes wins even when its mean is behind
- More evidence → narrower posterior → stops winning unless it's actually competitive
- AKA **probability matching**: win rate of action $i$ → $P(\text{action } i \text{ is optimal} \mid \text{evidence so far})$, without ever computing it (computed later, only for analysis)
- Compared to:
  - **LinUCB**: deterministic optimism, confidence bonus, no randomness
  - **Epsilon-greedy**: with probability $\varepsilon$ pick at random; blind to uncertainty
- TS sits in between: random like ε-greedy, shaped by uncertainty like LinUCB

## The model: disjoint linear-Gaussian TS

- Per action $a$: reward = $\theta_a \cdot x$ + noise
- Posterior over $\theta_a$ = Bayesian linear regression with Gaussian prior → stays Gaussian (conjugacy)
- Whole posterior = vector $b_a$ + matrix $A_a^{-1}$:

$$\text{mean}_a = A_a^{-1} b_a, \qquad \text{cov}_a = \text{scale}^2 \cdot A_a^{-1}.$$

- "Disjoint": each $\theta_a$ is estimated separately
  - an observation on "easy" says nothing about "moderate", even though they're ordered on one scale
  - real limitation; joint model as a fix is out of scope (follow-up?)
- Toy: context = `tiredness` in $[0, 1]$ + bias → $\theta_a$ is 2-D (weight on tiredness, baseline)

## Implementation walkthrough

- ~30 lines, NumPy only

```python
import numpy as np

def sherman_morrison_update(a_inv: np.ndarray, x: np.ndarray) -> None:
    """In-place rank-one update: A_inv <- (A + x x^T)^{-1}, given A_inv."""
    a_inv_x = a_inv @ x
    denom = 1.0 + x @ a_inv_x
    a_inv -= np.outer(a_inv_x, a_inv_x) / denom

class ContextualTS:
    def __init__(self, actions, dim, sampling_scale=1.0, seed=0):
        self.actions = actions
        self.sampling_scale = sampling_scale
        self.a_inv = {a: np.eye(dim) for a in actions}
        self.b = {a: np.zeros(dim) for a in actions}
        self.rng = np.random.default_rng(seed)

    def update(self, action, x, reward):
        sherman_morrison_update(self.a_inv[action], x)
        self.b[action] += reward * x

    def sample_theta(self, action):
        mean = self.a_inv[action] @ self.b[action]
        cov = self.sampling_scale**2 * self.a_inv[action]
        lower = np.linalg.cholesky(cov)
        noise = self.rng.standard_normal(mean.shape)
        return mean + lower @ noise

    def select_action(self, x):
        scores = {a: float(self.sample_theta(a) @ x) for a in self.actions}
        return max(scores, key=scores.get)
```

- Two parts worth slowing down on: `update` (no full inverse) and `sample_theta` (covariance → random draw)

### `update()` - the Sherman-Morrison rank-one update

- Each observation updates one action's $(A^{-1}, b)$
- Rank-one inverse update:

$$A^{-1}_{\text{new}} = A^{-1} - \frac{A^{-1} x x^\top A^{-1}}{1 + x^\top A^{-1} x}$$

- In place, $O(d^2)$ instead of $O(d^3)$ re-inversion
- Matters online: rows arrive one at a time, cost per row must stay small
- Sanity check vs brute force:

```python
a_inv_before = model.a_inv["moderate"].copy()
x_new = np.array([0.42, 1.0])

a_inv_after_incremental = a_inv_before.copy()
sherman_morrison_update(a_inv_after_incremental, x_new)

a_before = np.linalg.inv(a_inv_before)
a_after_bruteforce = a_before + np.outer(x_new, x_new)
a_inv_after_bruteforce = np.linalg.inv(a_after_bruteforce)

np.allclose(a_inv_after_incremental, a_inv_after_bruteforce)  # True
```

### `sample_theta()` - the Cholesky trick

- $A^{-1}$ is symmetric positive-definite → Cholesky $A^{-1} = LL^\top$
- $z \sim \mathcal{N}(0, I)$, then $\text{Cov}(Lz) = LL^\top = A^{-1}$
- Intuition: circle → stretched/rotated cloud on the posterior's axes, no eigenvectors needed
- Demo histories (fabricated):
  - `easy`: 40 obs, consistently high reward
  - `moderate`: 4 obs, mixed
  - `hard`: 40 obs, consistently low

![Per-action posterior ellipses]({{ '/assets/cmab-ts/01_posterior_ellipses.png' | relative_url }})

- `easy`, `hard` tight; `moderate` wide even though its mean is in between
- White noise → ellipse for `moderate`:

![White noise to posterior draw]({{ '/assets/cmab-ts/02_cholesky_transform.png' | relative_url }})

### `select_action()` - sample, score, argmax

```python
for action in self.actions:
    theta_sample = self.sample_theta(action)
    score = float(theta_sample @ x)
    # keep the action with the highest score
```

- One sample per action · context → argmax
- One draw at `tiredness = 0.6`:

![One select_action draw]({{ '/assets/cmab-ts/03_one_draw.png' | relative_url }})

- `easy` wins this one; run again and it may not (that's the point)

## Reasoning about exploration analytically

- Useful beyond the toy: why does an under-explored action rarely win? what traffic split will this state give? → compute from $(A^{-1}, b)$, no simulation
- Fixed $x$ → each score is Gaussian:

$$S_i \sim \mathcal{N}(m_i, v_i), \qquad m_i = (A_i^{-1} b_i) \cdot x, \qquad v_i = \text{scale}^2 \cdot x^\top A_i^{-1} x$$

- Win rate of $i$ = $P(S_i > S_j\ \forall j \neq i)$, largest of $K$ independent Gaussians
- $K = 2$: closed form, $P_A = \Phi\left(\frac{m_A - m_B}{\sqrt{v_A + v_B}}\right)$
- $K \ge 3$: no closed form (orthant probability); 1-D grid integration is fine for small $K$

```python
def exact_win_probabilities(means, variances, n_grid=20_000):
    actions = list(means)
    stds = {a: np.sqrt(variances[a]) for a in actions}
    lo = min(means[a] - 6 * stds[a] for a in actions)
    hi = max(means[a] + 6 * stds[a] for a in actions)
    grid = np.linspace(lo, hi, n_grid)
    win_probs = {}
    for a in actions:
        density_a = stats.norm.pdf(grid, means[a], stds[a])
        prob_all_others_below = np.ones_like(grid)
        for other in actions:
            if other != a:
                prob_all_others_below *= stats.norm.cdf(grid, means[other], stds[other])
        win_probs[a] = float(np.trapezoid(density_a * prob_all_others_below, grid))
    return win_probs
```

- vs. 1000 × `select_action()` and counting:

![Exact vs Monte Carlo win probability]({{ '/assets/cmab-ts/04_exact_vs_monte_carlo.png' | relative_url }})

- They agree (MC estimates the same quantity)
- Analysis tool, not a faster decision rule: a decision = one draw per action + argmax; the integral scans a grid
- Good for offline monitoring of the traffic split
- Larger $K$: `scipy.stats.multivariate_normal.cdf`, Gauss-Hermite; but in my experiments the biggest win was just not oversizing the grid

### What does the exploration knob actually do?

- `sampling_scale` multiplies each posterior's std before sampling
- Win-probability only depends on it through the variances → sweep = rescale + rerun, no simulation

![Effect of sampling_scale on win rate]({{ '/assets/cmab-ts/05_sampling_scale_sweep.png' | relative_url }})

- Small scale → posteriors collapse to means → greedy → `easy` wins ~always
- Larger scale → mean differences matter less → `moderate`, then even `hard`, win a real share
- The explore/exploit dial as a curve

## Takeaway

- TS = simplest exploration-aware policy for contextual, incremental decisions
- Disjoint linear-Gaussian: conjugate updates, closed-form sampling, analyzable without simulation
- Main weakness: actions don't share information; matters for ordered actions like these

| Parameter | Effect of increasing | Effect of decreasing |
|---|---|---|
| `sampling_scale` | More exploration; slower convergence to the best-known action | More exploitative; faster convergence, but more risk of committing early to a noisy estimate |
| context dimension $d$ | Richer context, but posterior sampling cost grows (cubic in $d$ from the Cholesky step) | Cheaper sampling, but coarser context discrimination |

## References

- Chapelle, O. & Li, L. (2011). [An Empirical Evaluation of Thompson Sampling.](https://papers.nips.cc/paper/2011/hash/e53a0a2978c28872a4505bdb51db06dc-Abstract.html) NeurIPS.
- Russo, D. et al. (2018). [A Tutorial on Thompson Sampling.](https://arxiv.org/abs/1707.02038) Foundations and Trends in Machine Learning.
- Agrawal, S. & Goyal, N. (2013). [Thompson Sampling for Contextual Bandits with Linear Payoffs.](https://arxiv.org/abs/1209.3352) ICML.
