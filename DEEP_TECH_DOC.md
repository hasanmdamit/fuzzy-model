Deep Technical Documentation — Paper Format
=========================================

Authors: [Your Name]

Affiliation: [Department / Institution]

Date: June 2, 2026

## Abstract

This paper-style document presents a self-contained, browser-based Mamdani fuzzy PD controller demo implemented in `fuzzy_logic_controller.html`. The controller uses five triangular membership functions per variable, a 5×5 rule base, min–max Mamdani inference, and centroid defuzzification. We provide mathematical formulation, implementation details, reproducibility instructions, example rule tables, and figure placeholders suitable for inclusion in lecture slides or a short paper.

## Keywords

Fuzzy logic; Mamdani inference; centroid defuzzification; PD controller; membership functions; rule base.

## 1. Introduction

Fuzzy controllers map linguistic rules to control actions, producing smooth, interpretable control laws. This demo is pedagogical, intended for teaching and experimentation.

## 2. Problem statement

Inputs and output (normalized to [-1,1]):

- $e(t)$ — error
- $\dot{e}(t)$ — derivative of error
- $u(t)$ — control output

Goal: implement $u = F(e,\dot{e})$ via fuzzy inference.

## 3. Fuzzy model and methods

### 3.1 Membership functions

Five triangular terms: NB, NS, ZE, PS, PB with centers

$$C = [-1.0, -0.5, 0.0, 0.5, 1.0], \quad w = 0.5$$

$$\mu_i(x) = \max\left(0, 1 - \frac{|x - c_i|}{w}\right).$$

### 3.2 Rule base

Rule matrix $R\in\{0,1,2,3,4\}^{5\times5}$ (0=NB ... 4=PB). Rule: "If $e$ is $A_i$ and $\dot{e}$ is $B_j$ then $u$ is $C_{R_{ij}}$."

Example label table (Table 1) follows.

### 3.3 Inference and defuzzification

Firing strengths:

$$\alpha_{ij} = \min(\mu_e(i), \mu_{\dot{e}}(j)).$$

Clipping and aggregation:

$$\mu_k^{clipped}(u) = \max_{(i,j): R_{ij}=k} \min(\mu_k(u), \alpha_{ij}),$$

$$\mu_{agg}(u) = \max_k \mu_k^{clipped}(u).$$

Centroid defuzzification:

$$u^* = \frac{\int_{-1}^{1} u\,\mu_{agg}(u)\,du}{\int_{-1}^{1} \mu_{agg}(u)\,du},$$

numerically sampled with $\Delta u = 0.02$.

## 4. Implementation notes

- Single-file HTML + JS + SVG implementation.
- Key functions: `mu(idx,x)`, `infer(e,de)`, `aggMu(u)`, `computeSurface()`.
- Presets populate the 5×5 `rules` matrix for quick experiments.

## 5. Demo and visual outputs

Run the `Demo` mode to animate inputs (sinusoids) and observe time-series of $e,\dot{e},u^*$. Visual outputs:

- Figure 1: control surface $u(e,\dot{e})$ (color map).
- Figure 2: input membership functions with markers.
- Figure 3: output aggregation and centroid.

Placeholders (export SVG from demo into `figures/`):

![Figure 1: Control surface](figures/figure1.png)

![Figure 2: Input MFs](figures/figure2.png)

![Figure 3: Output aggregation and centroid](figures/figure3.png)

## 6. Example tables

Table 1 — Example rule labels

| $e \backslash \dot{e}$ | NB | NS | ZE | PS | PB |
|------------------------:|:--:|:--:|:--:|:--:|:--:|
| NB | NB | NB | NB | NS | PS |
| NS | NB | NB | NS | PS | PB |
| ZE | NB | NS | ZE | PS | PB |
| PS | NS | PS | PB | PB | PB |
| PB | PS | PB | PB | PB | PB |

Table 2 — Membership centers and width

| Term | Center | Width |
|:----:|:------:|:-----:|
| NB | -1.0 | 0.5 |
| NS | -0.5 | 0.5 |
| ZE | 0.0 | 0.5 |
| PS | 0.5 | 0.5 |
| PB | 1.0 | 0.5 |

## 7. Preset matrices (exact)

Mapping: `0=NB`, `1=NS`, `2=ZE`, `3=PS`, `4=PB`.

**Standard PD**

```
[[0,0,0,1,3],
 [0,0,1,3,4],
 [0,1,2,3,4],
 [1,3,4,4,4],
 [3,4,4,4,4]]
```

**Aggressive**

```
[[0,0,1,3,4],
 [0,1,3,4,4],
 [1,3,2,4,4],
 [3,4,4,4,4],
 [4,4,4,4,4]]
```

**Soft**

```
[[0,0,0,1,2],
 [0,1,1,2,3],
 [0,1,2,2,3],
 [1,2,3,3,3],
 [2,3,3,3,3]]
```

**Clear (neutral)**

```
[[2,2,2,2,2],
 [2,2,2,2,2],
 [2,2,2,2,2],
 [2,2,2,2,2],
 [2,2,2,2,2]]
```

## 8. Reproducibility

Serve the directory and open the demo:

```powershell
python -m http.server 8000
# then open http://localhost:8000/fuzzy_logic_controller.html
```

## 9. Conclusion

This document is a compact paper-style description suitable for lecture notes and quick reproducible experiments. Replace author/affiliation and add exported figures for publication.

---

Document prepared June 2, 2026.

