# Prescribing persistence with a fixed set of spectral atoms

**Zhouding Liu** · Research preprint · 4 pages

[Read the paper](Atomic_Persistence.pdf) · [LaTeX source](Atomic_Persistence.tex) · [Original question in Remarks 1–3](https://u.cs.biu.ac.il/~feldhen/Papers/FFM.pdf#page=2)

## A fixed spectrum of frequencies with variable weights

[Feldheim, Feldheim and Mukherjee](https://doi.org/10.1002/cpa.22255) discuss positivity of persistence exponents for purely singular spectra. Theorem 1.1 determines the range of zero-level persistence rates on one fixed countable frequency set. It does not classify all singular measures.

For every closed interval $[A,B]$ in the extended nonnegative real line, choose positive weights at precisely the frequencies $\pm j^{-4}$, $j\ge1$. The resulting centered stationary Gaussian process has variance one, entire sample paths, and spectral mass near zero smaller than every power of the radius. The set of subsequential limits of

$$
-\frac1T\log \mathbb P\{X(t)>0\ \text{for all }t\in E\cap[0,T]\}
$$

is exactly $[A,B]$, simultaneously for $E=\mathbb R$ and $E=\mathbb Z$. In particular every strictly positive finite exponent is possible. For the same process, all negative levels give exponent zero and all positive levels give exponent infinity.

## Method and scope

- Theorem 1.2 prescribes a whole cost curve up to an error of order $T^{4/5}\log(2+T)$.
- Section 2 uses the shortest interval on which a probability measure can annihilate the first $n$ frequencies.
- Section 3 transfers the deterministic obstruction to integer samples with a nonnegative band-limited kernel.
- Section 4 converts it into upper and lower Gaussian probability bounds by choosing the spectral weights.

The [companion paper on barrier exponents](https://github.com/ffxrqyzby954-create/Gaussian-Barrier-Exponents) treats a different regime. Here the density at zero is zero and the barrier touches zero. The proof is self-contained.

This is an AI-assisted, unrefereed proof. Independent checks of the sampling lemma and the two probability estimates are welcome.

Build with `latexmk -pdf Atomic_Persistence.tex` using TeX Live.

**Keywords** — Gaussian persistence, stationary processes, singular spectrum, pure point spectrum, almost periodic functions, sign changes, discrete sampling, spectral atoms, persistence exponent.
