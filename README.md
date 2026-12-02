# Total-Variation Mode Decomposition

Code repository for **["Total-Variation Mode Decomposition"](https://link.springer.com/chapter/10.1007/978-3-030-75549-2_5)**
by [Ido Cohen](https://idocohen.co.il/), [Tom Berkov](https://www.vision-and-sensing.com/copy-of-jonathan-brokman) and [Guy Gilboa](https://guygilboa.net.technion.ac.il/),
Technion – Israel Institute of Technology. Published in *Scale Space and Variational Methods in Computer Vision* (SSVM 2021), pp. 52–64,
and on [arXiv:2105.10044](https://arxiv.org/abs/2105.10044).
[Download](https://github.com/IdoCohenPhD/Total-Variation-Mode-Decomposition/archive/refs/heads/main.zip)

In this work we analyze the Total Variation (TV) flow applied to one-dimensional signals. We formulate a relation between
Dynamic Mode Decomposition (DMD), a dimensionality reduction method based on the Koopman operator, and the spectral TV decomposition.
DMD is adapted by time rescaling to fit linearly decaying processes, such as the TV flow. For the flow with finite subgradient
transitions, a closed-form solution of the rescaled DMD is formulated. In addition, a solution to the TV flow is presented,
which relies only on the initial condition and its corresponding subgradient. A very fast numerical algorithm is obtained,
which solves the entire flow by elementary subgradient updates.

<p align="center"><img src="images/time_reparametrization.png" width="800" /></p>

TV flow decomposed into nonlinear modes (using time-rescaled DMD):

<p align="center"><img src="images/dmd_modes.png" width="800" /></p>

Comparison of the original TV flow and the time-rescaled TV flow:

<p align="center"><img src="images/tv_vs_rescaled_flow.gif" width="800" /></p>

---

## Method

**1. TV flow.** For a signal $`f`$ with zero mean, the TV flow is the gradient flow of the total-variation functional $`J`$:

```math
\psi_t = -p(t), \qquad p(t) \in \partial J\bigl(\psi(t)\bigr), \qquad \psi(0) = f .
```

Between subgradient transitions $`p`$ is constant, so the flow decays **piecewise linearly** in time.

**2. Spectral TV decomposition.** The spectral components and the spectrum are

```math
\phi(t) = t\, \psi_{tt}(t), \qquad S(t) = \lVert \phi(t) \rVert_{1}, \qquad f = \int_0^{T} \phi(t)\, dt + f_r ,
```

where $`f_r`$ is the residual at the final time $`T`$, and a band of scales $`[t_1, t_2)`$ is filtered by $`f_{[t_1,t_2)} = \int_{t_1}^{t_2} \phi(t)\, dt`$.
This is the reference decomposition, computed by `ss_freq_tv_evolve.m` with Chambolle's projection algorithm.

**3. Fast TV flow by subgradient updates.** Since $`\psi`$ changes linearly between transitions, the next transition time
is the first time two neighbouring values meet:

```math
\Delta t_k = \min \Bigl\{ \frac{\nabla \psi_k}{\nabla p_k} > 0 \Bigr\}, \qquad
\psi_{k+1} = \psi_k - \Delta t_k\, p_k ,
```

after which the subgradient is averaged over the merged flat regions. The whole flow is obtained from $`f`$ and its
subgradient alone (`subgradient.m`), and $`\psi_{tt}`$ is a sum of impulses at the transition times $`t_k`$,
so $`\phi`$ is computed directly from the jumps of $`p`$.

**4. Time rescaling.** DMD captures exponential decay, not linear decay. The flow is therefore re-parametrized with the time step

```math
\Delta \tau_k = -\frac{\lVert \psi_{k+1} - \psi_k \rVert^2}{\langle \psi_{k+1} - \psi_k,\, \psi_k \rangle},
```

which turns each linear segment into an exponentially decaying one (the R-TV flow, Fig. 1).
The rescaled flow is then resampled uniformly in $`\tau`$.

**5. Time-rescaled DMD.** For each segment between transitions, the snapshots $`V_1 = [\psi_j, \dots, \psi_{m-1}]`$ and
$`V_2 = [\psi_{j+1}, \dots, \psi_m]`$ are projected onto the leading $`r = 2`$ left singular vectors $`U_r`$ of $`V_1`$,
$`X = U_r^{\top} V_1`$, $`Y = U_r^{\top} V_2`$, and a symmetric operator is fitted by solving

```math
X X^{\top} F + F\, X X^{\top} = X Y^{\top} + Y X^{\top}, \qquad F = W \Lambda W^{\top}, \qquad \Xi = U_r W .
```

The two modes are a constant one $`\xi_1^k`$ and an exponentially decaying one $`\xi_2^k`$ (Fig. 2).
The decaying modes reconstruct the TV decomposition band by band, matching the reference decomposition of step 2.

---

## Requirements

- MATLAB. The code was implemented with MATLAB R2018b.
- Image Processing Toolbox, for `bwconncomp` and the zebra image functions.
- Signal Processing Toolbox, for `resample`.

## Data & directory tree

```
Total-Variation-Mode-Decomposition
├── fast_experiment1D_final.m         # full experiment for the toy example (three pulses)
├── fast_experiment1D_zebra_final.m   # full experiment for a harder example (a row of the zebra image)
├── subgradient.m                     # fast computation of the TV subgradient of a 1D signal
├── ss_freq_tv_evolve.m               # reference engine: TV flow and spectral TV decomposition
├── proj_tvl2.m                       # helper for ss_freq_tv_evolve (Chambolle's projection)
├── write_pdf_New_Image.m             # helper that saves figures as PDF
├── TV_data1D.mat                     # precomputed data for the toy example
├── TV_ZebraLine.mat                  # precomputed data for the zebra experiment
├── zebra_media_gmu.jpg               # image from which the zebra input row is taken
└── images/                           # figures used in this README
```

## Run algorithm

Run the scripts from the repository root:

```matlab
% Toy example (three pulses)
fast_experiment1D_final

% Row of the zebra image
fast_experiment1D_zebra_final

% Fast subgradient of a 1D signal f
p = subgradient(f);
```

By default both experiments load the precomputed reference flow from the `.mat` files. To compute everything from scratch,
set the flag on line 3 of the script to 0:

```matlab
loadData = 0;   % 1 = load saved TV data; 0 = compute from scratch
```

The scripts save some figures as PDF files via `write_pdf_New_Image`, which builds the path with a Windows separator (`\`).
On Linux or macOS, comment out those calls or change the separator to `filesep`.

## Runtime

Running in full computational mode (without loading data) depends on the machine. The times below are for an
8th-generation Core i7 laptop with 16 GB of RAM:

- A full run of the toy example takes about 8.5 minutes.
- A full run of the zebra-row experiment takes about 2 hours.

These long times come from the standard iterative method for computing subgradients, which is the method we compare to.
All other run modes take less than 1 minute.

## Citation

If you find our work useful, please cite our paper:

```bibtex
@InProceedings{cohen2021tvmd,
  author    = {Cohen, Ido and Berkov, Tom and Gilboa, Guy},
  editor    = {Elmoataz, Abderrahim and Fadili, Jalal and Qu{\'e}au, Yvain and Rabin, Julien and Simon, Lo{\"i}c},
  title     = {Total-Variation Mode Decomposition},
  booktitle = {Scale Space and Variational Methods in Computer Vision},
  year      = {2021},
  publisher = {Springer International Publishing},
  address   = {Cham},
  pages     = {52--64},
  isbn      = {978-3-030-75549-2},
  doi       = {10.1007/978-3-030-75549-2_5}
}

@article{cohen2021total,
  title   = {Total-Variation Mode Decomposition},
  author  = {Cohen, Ido and Berkov, Tom and Gilboa, Guy},
  journal = {arXiv preprint arXiv:2105.10044},
  year    = {2021}
}
```

Feel free to open issues here or contact me via the e-mail on my personal page.
