# Near-logarithmic coding advantage with binary messages

**AI-generated research draft for independent review · Network v0.1 · 13 December 2026**

**How large can the network coding gap be in undirected multiple-unicast networks?**

Theorem 1 proposes a near-logarithmic gap between causal binary linear network coding and fractional multicommodity flow in the setting of the Li–Li conjecture. On a family of undirected bipartite networks of maximum degree three, the coding rate is one. The ratio to routing grows at least as fast as log n / log log n. A finite Fourier circuit estimate sharpens the denominator to (log log n)^(1/2 + ε) for fixed 0 < ε < 1/2. The full logarithmic gap remains open here.

**Full proof text** · [Network.tex](Network.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/network-coding-gap/main/Network.tex))

[Versioned release](https://github.com/breadslightlystale/network-coding-gap/releases/tag/v0.1) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Paper · 16 pages](Network.pdf) · [One-page summary](Network-summary.pdf) · [LaTeX and BibTeX](Network-source.zip) · [Reproducible checks](Network-supplement.zip)

[Referee brief](Network-referee.md) · [Adversarial review](Network-review.md) · [References](CITATIONS.md) · [Release notes](RELEASE-v0.1.md)

Each sender has an independent message for its own receiver. Routing can split messages across paths. Coding also lets intermediate vertices combine bits from different messages.

## Main result

Each edge carries at most one bit per step across both directions. The schedule is fixed independently of the messages. A vertex can transmit a linear combination of local bits and bits received in earlier steps. Every sink must recover its message exactly. Write $R_{\rm code}$ for the supremal common rate with causal binary linear coding and $R_{\rm flow}$ for the maximum common fractional multicommodity flow rate.

For every fixed $0<\varepsilon<1/2$ and $0<\beta<1$, Theorem 1 proposes an infinite family with

$$
R_{\rm code}=1,\qquad
\frac{R_{\rm code}}{R_{\rm flow}}
=\Omega_{\varepsilon,\beta}\left(\frac{\log n}{(\log\log n)^{1/2+\varepsilon}}\right).
$$

The networks are connected, simple, bipartite and undirected. They have maximum degree three, girth at least $n^\beta$ and distinct leaf terminals. The size $n$ counts all vertices, including relays.

The stronger bound uses the uniform finite Fourier circuit bound in [reference 4](CITATIONS.md#4-finite-fourier-circuits). Direct interpolation gives $\Omega_\beta(\log n/\log\log n)$ without that dependency under the same graph restrictions. **The full logarithmic lower bound remains open here.**

## How the construction works

Remove an entire block of links from a graph with long cycles. Give each missing link its own message and ask the network to deliver it to the other endpoint. Polynomial interpolation lets groups of vertices coordinate by exchanging a short list of coefficients. The proof then assigns the surviving links to circuit ports so that no sender has a cheap route to its receiver.

Pages 2–5 describe the code. Pages 6–8 bound routing and convert the construction into a binary network. Appendix A reduces the protocol to one helper exchange. It counts five stages when whole stars are vertices, private relay paths are contracted and terminal attachments are omitted. The expanded degree-three network has additional stages.

## Communication depth and finite examples

Theorem 2 on pages 9–11 concerns $m$ distinct endpoints and $h$ communication stages per batch. Under a fixed schedule, the congestion needed to route the achieved rates is at most $80\log_2 m/\ell_h(m)$ when the $h$-fold base-two logarithm $\ell_h(m)$ is at least 16. For every fixed depth this is $o(\log m)$. The size threshold is enormous. Whether two stages suffice for order $\log m/\log\log m$ remains open here.

Appendix B gives a separate high-degree example over GF(529) with 6,960,857 vertices. Its advantage is at least 1.4041 by a routing price argument. A seeded run recovered all 33,860,761 messages. Appendix C proves the order of the direct interpolation gap is tight for the achieved unit rate with whole stars and additive cosets. The expanded circuits have different routing constraints.

## Independent review

The [referee brief](Network-referee.md) identifies the proof steps most worth checking. The [adversarial review](Network-review.md) records the objections tested, the corresponding proof arguments and the limits of the computational evidence. Please report corrections, related work or reproduction failures through **Issues**. Include the version, page and disputed step or the command and software versions.

## Reproduce the checks

Extract [Network-supplement.zip](Network-supplement.zip) and run these commands inside the extracted folder with Python 3.10 or later, NumPy 1.24 or later and a POSIX shell with diff.

~~~sh
sha256sum -c SHA256SUMS
sh verify.sh
~~~

On macOS use `shasum -a 256 -c SHA256SUMS`. The two schedules each recovered 1,048,576 field symbols in a small example. All nine checks compare their output with stored transcripts. They cover interpolation, mixed-basis degrees, conditional port probabilities, cycle extraction, routing prices, moving cuts, coset symmetry and three recovery runs. Deliberately corrupted examples test the sensitivity of the checks. The asymptotic proof requires separate review.

To rebuild both PDFs, extract [Network-source.zip](Network-source.zip) and run `sh build.sh` inside its folder with pdfLaTeX installed. The [root manifest](SHA256SUMS) covers every other file in this directory. Each archive has its own manifest.

## Research and review

ChatGPT 6.3 Astra led the research and drafted the proof. Further work in ChatGPT checked intermediate claims and prepared this release. The human coordinator organised the work without independently verifying the mathematics.

The review and tests were AI-assisted. Independent specialist review is invited. No formal verification or priority is claimed. This independent project is not an OpenAI publication. Model names imply no endorsement.

## Reuse

The original paper, summary, figure, documentation, code and verification data are dedicated to the public domain under [CC0 1.0 Universal](LICENSE) to the extent permitted by law. Third-party work, dependencies and fonts retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.
