# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Stauduhar’s Conjecture on the Density of Factorial Residues Modulo Primes (Erdős Problem 478)

## Original statement

    For each prime $p$, let $S_p$ be the set of distinct residues modulo $p$ attained by the factorials $k!$ of integers $k$ with $1\le k<p$. Does the proportion of residue classes in $S_p$ tend to $1-1/e$ as $p$ tends to infinity through the primes?
    
    $$\lim_{\substack{p\to\infty\\p\text{ prime}}}\frac{|S_p|}{p}=1-\frac1e.$$

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and new problems and results in combinatorial number theory, section 9, printed page 96, 1980. Listed as Erdős Problem 478. Cobeli and Zaharescu record the same limit as Stauduhar’s Conjecture.

## Definitions and assumptions

    The modulus $p$ runs through the prime numbers. The factorial index $k$ runs over the integers from $1$ to $p-1$, inclusive. Each residue class is counted once and $e$ is the base of the natural logarithm.

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: Old and new problems and results in combinatorial number theory, section 9, printed p. 96, first full paragraph. Erdős Problem 478.

Paul Erdős and Ronald L. Graham posed the question in the cited monograph. Cobeli and Zaharescu trace the same limit to R. Stauduhar. The Formal Conjectures Authors supplied the Lean statement. Grebennikov, Sagdeev, Semchankau and Vasilevskii, and subsequently Xiyu Hu, established lower bounds.

Previous manuscript commit: `7617060db96921680f2f3e9668c18ffd5a149a8d`

## 中文题名

模素数阶乘剩余类密度的斯陶杜哈尔猜想（Erdős 第 478 题）

## 中文题面

对每个素数 $p$，令 $S_p$ 为整数 $k$ 在 $1\le k<p$ 时，阶乘 $k!$ 在模 $p$ 下取到的不同剩余类组成的集合。当 $p$ 沿素数趋于无穷时，$S_p$ 占全部剩余类的比例是否趋于 $1-1/e$？

$$\lim_{\substack{p\to\infty\\p\text{ 为素数}}}\frac{|S_p|}{p}=1-\frac1e.$$

## 中文假设

模数 $p$ 遍历素数。阶乘下标 $k$ 遍历从 $1$ 到 $p-1$ 的整数，包含两个端点。每个剩余类只计一次，$e$ 为自然对数的底。

## 中文来源说明

Paul Erdős 与 Ronald L. Graham 合著《组合数论中的新旧问题与结果》，1980 年，第 9 节，印本第 96 页。Erdős 问题索引列为第 478 题。Cobeli 与 Zaharescu 将同一极限称为斯陶杜哈尔猜想。
