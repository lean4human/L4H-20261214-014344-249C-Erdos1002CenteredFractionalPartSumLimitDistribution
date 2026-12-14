# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős Problem 1002 on the Limiting Distribution of Centered Fractional-Part Sums

## Original statement

    For each $n$, put
    $$
    F_n(\alpha)=\frac{1}{\log n}\sum_{k=1}^{n}\left(\{k\alpha\}-\frac12\right).
    $$
    
    Does there exist a nondecreasing function $g\colon\mathbb R\to\mathbb R$ with $\lim_{c\to-\infty}g(c)=0$ and $\lim_{c\to+\infty}g(c)=1$ such that, for every real threshold $c$,
    $$
    \lim_{n\to\infty}\operatorname{Leb}\{\alpha\in(0,1):F_n(\alpha)\le c\}=g(c)
    $$
    along the full sequence of integers?
    
    The formal statement uses the opposite sign in the sum. For irrational $\alpha$, $F_n(1-\alpha)=-F_n(\alpha)$. Reflection preserves Lebesgue measure and the rational points have measure zero, so both sums have the same distribution at every $n$.

## Source or original work

    Paul Erdős, Problems and results on diophantine approximations, Compositio Mathematica 16 (1964), pp. 52–65, Section II, item 3, p. 62.

## Definitions and assumptions

    Let $\alpha$ be uniformly distributed on $(0,1)$ with respect to Lebesgue measure. For a real number $x$, write $\{x\}=x-\lfloor x\rfloor$ for its fractional part. Let $n\ge 2$ be an integer and use the natural logarithm. The rotation starts at zero and the length $n$ is deterministic.
