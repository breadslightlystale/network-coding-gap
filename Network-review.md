# Network v0.1 · Adversarial review

**13 December 2026 · Internal AI-assisted assessment · Independent review invited**

I found no counterexample or unresolved proof gap that requires withdrawing either theorem. The public draft spells out the schedule, local wiring and price projection needed by the argument. The numerical bounds are unchanged. This assessment is internal. It neither certifies priority nor constitutes a formal verification.

[Paper](Network.pdf) · [Referee questions](Network-referee.md) · [Checks](Network-supplement.zip) · [Sources](CITATIONS.md)

## Which findings depend on each other?

| Result | Essential steps | What remains if a step fails |
|---|---|---|
| Both lower bounds, pages 2–8 | High girth, invertible mixed basis with low-degree inverse, causal extension, edge accounting and binary conversion | A defect in shared reconstruction could affect both. The depth theorem is independent. |
| Stronger bound, pages 5–8 | Uniform Fourier upper bound, fixed circuits, random ports, local lemma | The direct interpolation proof needs none of these. |
| Depth restriction, pages 9–11 | Fixed schedule, moving cut, localisation and integration over all distances | Both lower-bound constructions stand separately. |
| Appendix A | Degree bound on the composite change of point coordinates | The original seven-stage schedule uses two helper exchanges. |
| Appendix B | One exchange, odd characteristic, path prices | The general theorem uses a different family. |
| Appendix C | Partial-coordinate action, block symmetry, transcript inequality | This upper bound is confined to the achieved rate in the whole-star coset construction. |

## 1. Can the inverse change of coordinates have unexpectedly high degree?

A matrix with low-degree entries need not have a low-degree inverse. The proof needs the descending monomial conversion on page 3. Order the exponent vectors from the last coordinate backward. Raising a translated coordinate to a power introduces only earlier variables in the non-leading terms. Reduction by the field equation cannot increase a reduced exponent. Extracted mixed factors are kept as basis factors. Expanding those factors a second time would invalidate the degree accounting.

In Appendix A, following a branch of the expansion costs at most $h-j$ degrees to retain $j$ copies of a basis factor and at most $j$ more to evaluate them at the new point. Their sum is at most $s-1$ per coordinate. This is the step that allows one fewer helper exchange.

**Independent calculation.** The new mixed_degree.py forms full 256 by 256 matrices directly from both incidence equations, inverts them by elimination and interpolates every entry over GF(16). It uses all 16 varying labels with a fixed point label 7, line label 11 and second point label 13. The forward, inverse and composite maximum degrees were all six, exactly the bound. Changing one entry at one label raised the detected degree to 15. These parameters test the algebra alone. They fail the network requirement $D<a$.

## 2. Does the hub receive enough data?

Hold the reported coefficients fixed and change the unreported low part by a vector $L$. Since $\deg L<a-D$, the product $VL$ still has degree below $a$. Its interpolant is itself. Applying $T$ changes the result by precisely $L$, so the correction is unchanged. All grid data and changes of coordinates used by the hub are public except for the reports.

At an early star, the top coefficients of $PG=(w^{q-1}-1)R_*$ depend only on the transmitted top coefficients of $G$ and public $P$. At a requested output outside the grid, differentiating $PW=w^{q-1}-1$ gives $P(u)uW'(u)=1$ in characteristic two. The input and output slot banks can therefore remain fixed. Surplus samples use zero masks. The GF(64) simulations recover 1,048,576 symbols per schedule. They share arithmetic routines and one seed.

## 3. Could a route escape the cycle argument?

A short simple path cannot traverse a length-$L$ helper path. Restoring the missing edge to the projected trail gives a closed trail. The first repeated star determines a simple cycle, possibly excluding the restored edge. The anchor can be any repeated star. The transition at the anchor is left uncharged. A cycle using the restored edge charges the actual sink socket. Of the 4,977 test trails in the small complete bipartite example, 4,896 omit the restored edge in the extracted cycle. Restricting attention to cycles containing it would be unsafe.

There are two distinct estimates on exits. With the entrance fixed, any particular other exit has point mass at most $4/q$ because its index determines the shift. Summing probabilities over possible exits instead uses the number of distinct sockets in a ball. The latter needs no independence between exits at one star.

For each **fixed simple cycle** multiply probabilities across distinct stars. A simple prefix leaves at most one completion by $h$ edges because $2h$ is below the girth. Of the $h$ closing transitions at least $h-1$ are constrained. If the extra free transition is in the prefix, summing over its exits costs at most $q$ instead. Either case leaves $q^{1-h}$ before the initial edge is counted. Enlarging the sum after factorisation does not assume independence along a repeated walk.

With the chosen constant, $(4C^2)^L\le q^{k/32}$. As $h\ge k/4$ eventually, the sum per star decays faster than $1/L$. Neighbour weights sum to less than one half. The resampling application assumes given circuits and independent charts. Polynomial detection searches bounded-degree walks of length at most $2L+1$, ignoring hubs. No actual large placement or fast circuit was built.

**Negative control.** The new ports_and_prices.py enumerates all 537,824 independent choices at five sites of a six-cycle. The cost distribution agrees with the product computation. Forcing all sites to use the same chart changes it. The example also checks 2,880 unique two-edge paths and 36,288 entrance and radius cases.

## 4. Can an extra wire make routing cheaper?

The field code uses a wire at most once per batch. Topological offsets allow successive batches to start in successive slots. Replacing each field symbol by independent bits multiplies both the price budget and session count by the same factor. Every priced crossing maps to one old edge and every zero-price edge stays inside one old vertex. Local changes of bit index are harmless under this map. Extra trees that join different old vertices would break it.

The test compared all 9,216 ordered vertex pairs before and after a three-lane expansion with free local switching. It then detected a deliberate zero-price shortcut between two old vertices. The final even subdivision preserves the summed price and permits pipelining. The leaf edge bounds the exact common bit rate by one under the fixed schedule.

**External input.** I checked the [Fourier statement, quantifiers and gate model](CITATIONS.md#4-finite-fourier-circuits) for a single cyclic group of order $q-1$. The constant is uniform over the relevant fields. I did not independently rebuild the external Lean proof. Direct interpolation has its own edge count and distance proof.

## 5. Can a pipeline or a few far demands defeat Theorem 2?

At a threshold an outside vertex was outside at every earlier stage. The decoder can simulate all such vertices by receiving the crossing transmissions and fixing unseparated inputs. The fixed schedule excludes information embedded in data-dependent choices of sender, time or length. The entropy correction for small error is useful only when its factor is positive.

Integrating over all scales charges a demand exactly its rate times its distance. A transmission is charged over an interval of length $p_e\log_2 m/C_i$. The choice $C_i=u2^{S_{i-1}}$ cancels the growing factor. At the induction boundary $x=16$, the left side of the comparison is $8+7.2\cdot256<2^{15}$, with both relative terms decreasing thereafter. The endpoint threshold is enormous even at depth two. Pipelining does not reduce within-batch dependencies.

The supplement checks 15,625 nested cuts, 96 pseudometrics and 30 charge identities. These examples leave the general argument to proof review.

## 6. Do the finite example and symmetry argument overreach?

The GF(529) test uses one seeded batch with shared endpoints and high degree. It omits the zero-slope hub. A route through a helper needs three ordinary crossings and at least two complete helper paths. An ordinary route of length three would create a four-cycle. The total price is 120,576,028 and five times the demand count is 169,303,805. The ratio exceeds 1.4041 by integer comparison. The script checks integral matrix products, counts and recovery of 33,860,761 messages. The route proof supplies the lower bound. No optimum or finite record is claimed.

For Appendix C, the truncated coefficients needed by left multiplication occur no later than the output coefficient, including at a partial diagonal pair. Completing a point first gives consistent lifts for all edges sharing it, and likewise for a line. Subgroup shifts preserve each label block. The GF(8) test exercises 6,240 paired incidences at 13 truncation lengths.

Distance is concave in edge prices. Averaging therefore raises the minimum to at least the original mean under demand transitivity. After cutting each helper once, the remaining dependencies span at most three ordinary links. A retained source cannot influence any retained sink without the exposed transcript. The decoder recovers all retained inputs jointly, so that transcript is charged once. The ball ratios telescope after applying Jensen's inequality. The conclusion compares routing with the achieved unit rate on the stated symmetric networks only.

## Review status

The nine checks run with the commands in the [README](README.md). The new tests use different calculations within the same AI-assisted project. We welcome outside scrutiny, especially of the random-placement argument, binary projection and localisation over all distance scales. Please give the page and first disputed implication in a GitHub Issue.
