# Network v0.1 · Referee brief

Please evaluate the quantitative bounds in [the paper](Network.pdf) separately. A defect in the fast circuit construction on pages 5–7 could leave the direct interpolation argument on page 8 intact. A defect in the shared algebra on pages 2–4 could affect both.

## Where to start

1. **Distance under random placement, pages 6–7.** Fix the wiring before sampling. Conditional on the first port, does the second port have point mass at most $4/q$? Check the distinction between summing over possible exits on the prefix and prescribing each exit on the closing segment. Try to find a short path that revisits a star and escapes every bad event. The extracted cycle may omit the restored edge.
2. **Uniform transform bound, page 5.** Check [reference 4](CITATIONS.md#4-finite-fourier-circuits) for both transforms over the specified fields as $q$ grows. Account for fanout, unused sockets and any dependence of circuit topology on masks. Is every required change of coordinates possible within the stated wire count?
3. **Binary conversion, page 8.** Trace a path that changes bit indices inside several local circuits. Does it project to a walk paying the original lower bound? Check that every zero-price connection stays local, that each leaf represents an independent demand and that the pipeline never uses a shared edge twice in one slot.
4. **Mixed basis and messages, pages 2–4.** Check the reversed coordinate order and reduction modulo $y_t^q-y_t$ or $b_t^q-b_t$ in each inverse. Can a hub compute its response from the reported coefficients and public data alone? Test the proof against variables introduced at earlier coordinate indices.
5. **Optional simplification, page 12.** In each branch of the monomial expansion, can evaluation and inversion together cost more than $s-1$ degrees per coordinate? The two-exchange proof avoids this step. The finite example relies on the single-exchange version.
6. **Fixed depth, pages 9–11.** Check outside simulation at every threshold, integration for unequal demand distances and the tower induction for $S_i$. Does the entropy loss for small decoding error have the correct sign and normalisation? This theorem stands independently of the Fourier bound.
7. **Finite instance, page 13.** Try to connect a demand with price below five using the two-edge helper paths. Check the exception at slope zero, the odd-characteristic substitutions and the absence of separate terminal leaves.
8. **Tightness, pages 14–15.** Verify that left multiplication descends for every partial coordinate prefix and preserves the two vertex fibres. Check the direction of concavity under averaging and why one exposed transcript suffices for every retained demand.

## Review boundaries

Please distinguish an error in the proof, an earlier result with equal or stronger parameters and a failure of an implementation check. For an earlier theorem, include its size parameter, terminal conventions and allowed codes. For a mathematical objection, identify the first unsupported implication and which bound it affects. Reports are welcome through **Issues**.

[Internal review](Network-review.md) · [Sources](CITATIONS.md) · [Check archive](Network-supplement.zip)
