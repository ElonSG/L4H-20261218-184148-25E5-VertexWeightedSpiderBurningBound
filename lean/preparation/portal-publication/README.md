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

## Source attribution

Authors: Ali Abdoli Masinan, Ayda Ataiy, Hourieh Mehrabiun, Mohammad Reza Rahmani

Location: Section 5, first paragraph, final question on vertex-weighted spiders

Bonato and Lidbetter proved the bound for ordinary spider burning, as cited in Section 5. Tianxing Yu later observed that all his counterexamples to the general weighted bound have at least four vertices of degree at least three.

Previous manuscript commit: `f9750f5c921d4c8e90d0f229b7dd117b3ccca19c`

## 中文题名

顶点加权蜘蛛的燃烧上界

## 中文题面

设 \(T\) 是一棵有限简单树，即有限简单连通无环图。假设 \(T\) 恰有一个顶点的度至少为三。每个顶点 \(v\) 有正整数传播延迟 \(w(v)\)。记 \(n=|V(T)|\) 和 \(w_{\max}=\max_{v\in V(T)}w(v)\)。

对允许这种树存在的每个图阶和每种这样的延迟配置，是否都存在一份合法点火日历，使所有顶点在第
\[
\left\lceil\sqrt{n w_{\max}}\right\rceil
\]
轮结束时均已激活？等价地，若 \(b_w(T)\) 是合法点火日历的最早完成轮次，是否总有 \(b_w(T)\le\left\lceil\sqrt{n w_{\max}}\right\rceil\)？

## 中文假设

初始时所有顶点都未激活。从第 \(1\) 轮开始，每轮可以选一个在该轮开始时尚未激活的顶点为源点，也可以空过。选中的源点立即激活。同一轮的源点选择与传播同时发生。顶点 \(v\) 若在第 \(t\) 轮首次激活，就在第 \(t+w(v)\) 轮向所有邻点传播。未激活的顶点在收到火的当轮激活。顶点一经激活就持续保持激活，后来收到的火不会改变其传播轮次。当所有顶点都已激活时，日历完成。

## 中文来源说明

Ali Abdoli Masinan、Ayda Ataiy、Hourieh Mehrabiun 和 Mohammad Reza Rahmani，《顶点加权图燃烧的界与算法》，arXiv:2612.02839v1（2026），第 5 节首段末句。
