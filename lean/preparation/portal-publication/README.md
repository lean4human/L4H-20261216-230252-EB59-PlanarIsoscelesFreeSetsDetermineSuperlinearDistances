# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 657 on superlinear distinct distances in planar sets without isosceles triangles

## Original statement

    Let $D(A)$ be the number of distinct distances determined by the whole set.
    $$D(A)=\bigl|\{\lVert x-y\rVert_2:x,y\in A,\ x\ne y\}\bigr|.$$
    Each distance value is counted once, and both endpoints range over the whole set.
    
    Is there a function $f:\mathbb{N}\to\mathbb{R}$ with $f(n)\to+\infty$ as $n\to\infty$ such that every point set satisfying the assumptions has $D(A)\ge n f(n)$?

## Source or original work

    Erdős Problem 657. The Erdős–Davies growth question is recorded in Paul Erdős’s 1973 survey, p. 136. Erdős’s 1975 geometry paper, p. 101, asks for the minimum distance count under the planar no-isosceles condition.

## Definitions and assumptions

    Let $A$ be a finite subset of the Euclidean plane $\mathbb{R}^{2}$. Write $n=|A|$. For every three pairwise distinct points $x,y,z\in A$, require $\lVert x-y\rVert_2\ne\lVert x-z\rVert_2$. Since every ordering of the triple is included, its three distances must be pairwise distinct. This also excludes equilateral triples and collinear triples in which one point is the midpoint of the other two.
