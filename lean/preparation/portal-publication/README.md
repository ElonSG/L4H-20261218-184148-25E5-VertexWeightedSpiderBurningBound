# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Vertex-weighted spider burning bound

## Original statement

    Let \(T\) be a finite simple tree, meaning a connected acyclic graph. Suppose exactly one vertex of \(T\) has degree at least three. Give each vertex \(v\) a positive integer transmission delay \(w(v)\). Write \(n=|V(T)|\) and \(w_{\max}=\max_{v\in V(T)} w(v)\).
    
    For every order for which such a tree exists and every such assignment of delays, does \(T\) admit a legal burning schedule that activates all vertices by the end of round
    \[
    \left\lceil\sqrt{n w_{\max}}\right\rceil?
    \]
    Equivalently, does \(b_w(T)\le \left\lceil\sqrt{n w_{\max}}\right\rceil\) always hold, where \(b_w(T)\) is the earliest legal completion round?

## Source or original work

    Ali Abdoli Masinan, Ayda Ataiy, Hourieh Mehrabiun and Mohammad Reza Rahmani. Vertex-Weighted Graph Burning: Bounds and Algorithms, arXiv:2612.02839v1 (2026), Section 5, last sentence of the first paragraph.

## Definitions and assumptions

    All vertices start inactive. In each round, starting with round \(1\), the schedule may select one vertex that is inactive at the start of that round, or leave the round without a source. The chosen vertex activates immediately. Source selection and transmission in the same round occur concurrently. A vertex first activated in round \(t\) transmits to all its neighbors in round \(t+w(v)\). An inactive vertex that receives fire activates in that round. Activation persists, and later arrivals leave the transmission time unchanged. The schedule completes when all vertices are active.
