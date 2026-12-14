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

## Source attribution

Authors: Paul Erdős

Location: Problems and results on diophantine approximations, Section II, item 3, printed page 62, Compositio Mathematica 16 (1964).

Paul Erdős posed the fixed-start question. Sangyoon Kwon and Shouqiao Wang gave independent written proofs of the Cauchy limit in 2026. Wang supplied one Lean proof. Kwon, Ibrahim Mian, and Shayaan Siddique supplied another Lean proof following Kwon's approach with Gauss-map infrastructure from Wang.

Previous manuscript commit: `ee38ec338953fbc59f7b0ade6b759dd1cf64a2f1`

## 中文题名

Erdős 第 1002 题的中心化分数部和极限分布

## 中文题面

对每个 $n$，令
$$
F_n(\alpha)=\frac{1}{\log n}\sum_{k=1}^{n}\left(\{k\alpha\}-\frac12\right).
$$

是否存在单调不减函数 $g\colon\mathbb R\to\mathbb R$，满足 $\lim_{c\to-\infty}g(c)=0$ 和 $\lim_{c\to+\infty}g(c)=1$，使得对每个实数阈值 $c$，沿完整整数序列都有
$$
\lim_{n\to\infty}\operatorname{Leb}\{\alpha\in(0,1):F_n(\alpha)\le c\}=g(c) \, ?
$$

形式命题采用反号。对无理数 $\alpha$，有 $F_n(1-\alpha)=-F_n(\alpha)$。反射保持勒贝格测度，有理点集的测度为零，所以两种写法在每个 $n$ 下的分布相同。

## 中文假设

设 $\alpha$ 按勒贝格测度在 $(0,1)$ 上均匀分布。对实数 $x$，记 $\{x\}=x-\lfloor x\rfloor$ 为其分数部。令 $n\ge 2$ 为整数，对数取自然对数。旋转起点固定为零，长度 $n$ 固定。

## 中文来源说明

Paul Erdős，《丢番图逼近中的问题与结果》，Compositio Mathematica 第 16 卷（1964 年），第 52–65 页。原题见第 II 节第 3 项，印本第 62 页。
