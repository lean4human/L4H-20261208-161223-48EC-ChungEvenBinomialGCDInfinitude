# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Chung’s question on infinitely many even central binomial GCD exceptions

## Original statement

    For each integer $n\ge 2$, let $P=p^e$ be the largest prime power at most $n$, with $p$ prime and $e\ge 1$. Define
    \[
    B_1(n)=\left\{\binom{n}{k}: k\in\mathbb Z,\ n-P<k<P,\ \gcd(n,k)=1\right\}.
    \]
    Are there infinitely many even integers $n\ge 2$ that are neither prime powers nor of the form $2^r+2$ for a nonnegative integer $r$, and that satisfy $\gcd B_1(n)\ne np$?

## Source or original work

    Chan-Liang Chung, On the greatest common divisor of central binomial coefficients with coprime lower and upper indices, arXiv:2612.11603v1 (7 December 2026). §5, p. 11, second question of the unnumbered Problem. The definitions are on pp. 2–3.

## Definitions and assumptions

    Both endpoints of the central band are excluded. The gcd of the empty set is $0$. The prime $p$ in $np$ is the base of the largest prime power $P$ at most $n$. The Lean target requires the inequality for every triple $(P,p,e)$ satisfying this maximality condition.
