# Network v0.1 · Near-logarithmic coding advantage with binary messages

**13 December 2026 · Research draft for independent review**

The draft proposes an infinite family of undirected networks where binary linear coding achieves common rate one and beats fractional routing by a factor of at least order $\log n/(\log\log n)^{1/2+\varepsilon}$ for fixed $0<\varepsilon<1/2$. The networks are simple, connected, bipartite and of maximum degree three, with distinct leaf terminals and girth at least $n^\beta$ for fixed $0<\beta<1$.

This estimate uses the finite Fourier circuit bound of OpenAI. Direct interpolation gives order $\log n/\log\log n$ as a lower bound without that dependency. A separate theorem gives an asymptotically sublogarithmic upper bound for every fixed communication depth under the stated schedule assumptions. The full logarithmic separation remains open here.

The appendices include a five-stage whole-star protocol, a high-degree GF(529) example with advantage at least 1.4041 and a matching order upper bound for the whole-star coset family.

## Reading and checking the release

Start with **Network-summary.pdf** or the sixteen-page **Network.pdf**. **Network-source.zip** contains the LaTeX sources, vector figure, generator, build script and bibliography. **Network-supplement.zip** includes nine checks with expected transcripts and a replay script. **SHA256SUMS** covers the release files and repository documentation. Each archive includes its own manifest.

The [referee brief](Network-referee.md) and [internal review](Network-review.md) identify which claims depend on which arguments. The review clarified the fixed schedule, the role of unused ports, how the cycle count uses independence, and how to keep free local connections from creating shortcuts. It also added independent matrix elimination and route checks. The two main theorem statements retain their quantitative bounds. Proof objections, earlier results and reproduction reports are welcome through GitHub Issues.

ChatGPT 6.3 Astra led the research and drafted the proof. Further work in ChatGPT checked intermediate claims and prepared this release. The human coordinator has not independently verified the mathematics. No priority or finite record is claimed. Original material is offered under CC0 1.0 Universal.
