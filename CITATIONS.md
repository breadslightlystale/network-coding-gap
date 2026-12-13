# Network v0.1 · References and proof dependencies

The numbering follows [the paper](Network.pdf). The [source archive](Network-source.zip) includes BibTeX entries. Please use Issues to flag earlier bounds, especially equivalents expressed using terminal counts or communication rounds.

## 1. Deleted links and local codes

Mark Braverman and Zhongtian He, [The Multiple Unicast Conjecture is False](https://arxiv.org/abs/2610.10108). The deleted-edge approach and local coding are precedents for the construction.

## 2. Undirected networks and graph restrictions

Xindan Zhang, Baochun Li and Zongpeng Li, [Network Coding Can Beat Routing in Undirected Multiple-Unicast Networks](https://arxiv.org/abs/2610.09367). See the introduction for the general upper bound. The paper provides a polylogarithmic separation under graph restrictions and motivates the subdivision argument on page 8. The proposed advance in Theorem 1 is quantitative.

## 3. High girth

F. Lazebnik, V. A. Ustimenko and A. J. Woldar, [A new series of dense graphs of high girth](https://arxiv.org/pdf/math/9501231#page=4), Bulletin of the American Mathematical Society 32 (1995), 73–79. Equations (2.1)–(2.2) and Proposition 2.1(iii) supply the incidence equations and girth bound for odd $k$.

## 4. Finite Fourier circuits

OpenAI, [The logarithmic exponent of finite Fourier transforms](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-logarithmic-exponent-of-finite-Fourier-transforms-November-24-2026/README.md), 24 November 2026. Page 5 invokes the uniform upper bounds of Theorem 1.1 for both cyclic transforms of order $q-1$ over the field of size $q$.

- [Theorem statement and quantifiers](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/LinearAlgebra/FiniteFourier/FourierTheorem.lean#L20-L35)
- [Proof entry point](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/OAI/LinearAlgebra/FiniteFourier/Main.lean#L15-L18)
- [Comparator specification of the circuit model](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/lean/ComparatorChallenges/ExactFourier.lean#L65-L113)

These links pin the inspected revision. In [Theorem 1.1](https://github.com/openai/math/blob/0a7d702ba75db81ba09de7600adeefcd637588c1/preprints/The-logarithmic-exponent-of-finite-Fourier-transforms-November-24-2026/paper.pdf) take one cyclic group of order $q-1$. Its order is odd and therefore invertible in characteristic two. A generator of the multiplicative group supplies the required root. The upper constant may depend on $\varepsilon$ alone. The comparator specifies the model. The proof entry point is a separate file. We have not rebuilt the upstream Lean proof. The direct interpolation bound, depth theorem, finite example and coset argument do not use this source.

## 5. Resampling

Robin A. Moser and Gábor Tardos, [A constructive proof of the general Lovász Local Lemma](https://arxiv.org/abs/0903.0544), Theorem 1.2. Used for the expected number of resamplings on page 7, given the circuits.

## 6. Another counterexample

Baochun Li, Zongpeng Li and Sirui Liu, [Undirected Multiple-Unicast Network Coding and Faster External-Memory Integer Sorting](https://arxiv.org/abs/2610.20079). Related work on separation and sorting. We make no claim to the first separation.

## 7. Moving cuts and metric partitions

Bernhard Haeupler, David Wajc and Goran Zuzic, [Network Coding Gaps for Completion Times of Multiple Unicasts](https://www.cs.cmu.edu/~dwajc/pdfs/haeupler19.pdf). See Lemma 1.6 on moving cuts and the padded decomposition argument around Lemma 2.7. Pages 9–11 apply a moving cut under a total per-edge budget, integrate over distance scales and choose stage-dependent thresholds.

## 8. Region growing

Naveen Garg, Vijay V. Vazirani and Mihalis Yannakakis, [Approximate Max-Flow Min-(Multi)Cut Theorems and Their Applications](https://doi.org/10.1137/S0097539793243016). See also Vijay V. Vazirani, [Approximation Algorithms, Chapter 20](https://ics.uci.edu/~vazirani/book.pdf#page=189). These are background for the region-growing argument on page 14. The ball ratio estimate is proved in the text.
