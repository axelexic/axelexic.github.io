---
layout: post
title: Understanding Spartan's PIOP from first principles
date: 2025-09-13
author : Yogesh Swami
tags: [snark, iop]
mathjax_macros: |
  \[
    \newcommand{\A}{\mathbf{A}}
    \newcommand{\B}{\mathbf{B}}
    \newcommand{\C}{\mathbf{C}}
    \newcommand{\M}{\mathbf{M}}
    \newcommand{\N}{\mathbf{N}}
    \newcommand{\xbb}{\mathbb{x}}
    \newcommand{\P}{\mathcal{P}}
    \newcommand{\V}{\mathcal{V}}
    \newcommand{\Mat}[1]{\mathbf{{#1}}}
    \newcommand{\Fx}[1]{\Fq^{(\preceq {#1})}}
    \newcommand{\mle}[1]{\widetilde{#1}}
    \newcommand{\eq}{\mathsf{eq}}
    \newcommand{\concat}{⧺}
    \newcommand{\unsp}{\mathsf{unsparse}}
    \newcommand{\nz}{\mathsf{nz}}
    \newcommand{\polylog}{\mathsf{polylog}}
  \]
---

Spartan [^S19] is a transparent `SNARK`{: .mathsf} for `R1CS`{: .mathsf}
constraint satisfaction problem. `R1CS`{:.mathsf} is a popular
`NP`{:.mathsf}-complete problem that enjoys extensive tooling support
from the cryptocurrency community. The information-theoretic core of
Spartan is a Polynomial Interactive Oracle Proof (`PIOP`{:.mathsf})
system based on the Sumcheck protocol. The goal of this post is to
describe this information-theoretic part of Spartan from first
principles.

Let $\Fq$ denote a finite field of sufficiently large characteristic.
The _Rank-1 Constraint Satisfaction_ (`R1CS`{:.mathsf}) problem is
formally defined as:

```Problem [<span class="mathsf">R1CS</span> Instance] {#problem--r1cs-instance}

Let $\A$, $\B$, $\C$ $\highlight{\in}$ $\Fq^{n\highlight{\times} m}$ be
three matrices. The `R1CS`{:.mathsf} problem is to decide if there exists
a _non-zero_ witness $\vec{w}$ $\highlight{\in}$ $\Fq^m$, such that
$$
    \begin{equation}
    (\A\cdot \vec{w}) \highlight{\circ}
    (\B\cdot \vec{w}) \highlight{=}
    (\C\cdot \vec{w})
    \label{r1cs-problem-instance}
    \end{equation}
$$
where $\highlight{\circ}$ represents the [Hadamard
product](https://en.wikipedia.org/wiki/Hadamard_product_(matrices)){:
target="_blank"} (i.e., the element-wise product) of two vectors.

`Note`{:.bul}: $\vec{w} = \vec{0}$ vacuously satisfies all $\A$, $\B$,
$\C$ and _is not_ a valid witness. Sometimes in literature, $\vec{w}$ is
artificially required to contain $1$ as one of its coordinates, but this
post does not make that assumption.

```

Recall that an Interactive Oracle Proof (`IOP`{: .mathsf}) [^BCS16]
allows a prover ($\P$) to convince a verifier ($\V$) about the veracity
of a statement using only sublinear (overall) communication overhead (or
more precisely, using only a sublinear number of oracle queries).
The goal of Spartan's `PIOP`{: .mathsf} is to create an `IOP`{: .mathsf}
for `R1CS`{: .mathsf} instances where the oracles are (multivariate)
polynomials and the queries are evaluation points on those polynomials.

While the theoretical definition of an `IOP`{: .mathsf} makes no demands
on the prover's time complexity, from a practical perspective, it's
important that it's no worse than _quasi-linear_ in the _witness_ size.
In case of `R1CS`{: .mathsf}, however, even reading the entire problem
instance $\xbb := (\A, \B, \C)$ requires quadratic time in the witness
size. Fortunately, real-world `R1CS`{:.mathsf} instances that are
encodings of arithmetic circuits tend to have very few non-zero entries.
Spartan makes heavy use of this fact. To make this precise, the notion
of sparsity is defined next.

```Definition [Sparse <span class="mathsf">R1CS</span> Instance] {#definition--sparse-r1cs-instance}

Sparse Matrix
  : Let $\M \highlight{\in} \Fq^{n \highlight{\times} m}$ be a matrix, and
    let $\nz(\M) \highlight{\in} \ZZ$ denote the number of _non-zero_
    entries in $\M$. Then, $\M$ is called sparse if $\nz(M)
    \highlight{\in} O(\max(m, n))$. When $n = m$, sparse
    matrices have roughly as many non-zero entries as rows, up to a
    multiplicative factor.

Sparse <span class="mathsf" style="font-size:smaller;">R1CS</span><br/>Instance
  : Given an `R1CS`{: .mathsf} instance $\xbb$ $:=$ $(\A,\B,\C)$
    $\highlight{\in}$ $(\Fq^{n\highlight{\times} m})^3$, then $\xbb$ is
    sparse if $\A$, $\B$, and $\C$ are each sparse, i.e.,
    $$
        \nz(\A), \nz(\B), \nz(\C) \highlight{\in} O(\max(m,n)).
    $$

```

```Notation {#notation--of-sparse-value open}

In the rest of this document, $\ell$ denotes the maximum number of
non-zero elements in $\A$, $\B$ and $\C$, i.e.,
$$
    \ell \highlight{:=} \max\left(\lrbraces{\nz(\A),\; \nz(\B),\; \nz(\C)}\right)
$$

```

What makes Spartan remarkable is that:

* The prover's time complexity is _strictly linear_ in $\ell$,
* The verifier's query-complexity is poly-logarithmic in $\ell$, and
* the verifier's running time is sublinear in $\ell$.

For a typical use case (e.g. Google's
[zk-longfellow](https://github.com/google/longfellow-zk.git){:
target="_blank" .mathtt } `ECDSA`{:.mathsf} circuit), the value of
$\ell$ ranges from $2^{20}$ to $2^{24}$. For such values of $\ell$,
unless the prover's time is linear (or at worst quasi-linear) in $\ell$,
it will not be computationally feasible to implement practical `SNARK`{:
.mathsf} _provers_ on existing hardware (e.g., an iPhone or Mac).

Note that the Spartan's `PIOP`{:.mathsf}, as described here, only
includes the interactive information-theoretic part of a modern
`SNARK`{: .mathsf} compiler pipeline [^BCIOP13]. To build a real-world
`SNARK`{: .mathsf} (e.g.,
[ProveKit](https://github.com/worldfnd/provekit){: target="_blank"} by
World Foundation, whose `PIOP`{:.mathsf} is indeed based on Spartan), it
further requires a polynomial commitment scheme like `WHIR`{:.mathsf }
[^ACFY24] and Fiat-Shamir/BCS transform [^BCS16] to make it
non-interactive. These additional transformations add significantly to
the prover's time complexity and must fit within the overall time budget
on existing hardware.

```Remark

Without loss of generality, we assume that $m = n$ in the rest of this
post. If $m\neq n$, then $\A$, $\B$, and $\C$ can be padded
appropriately to turn them into square matrices. This does not affect
the validity of the original `R1CS`{: .mathsf} instance because each row
of \eqref{r1cs-problem-instance} needs to be satisfied independently of
others. Adding new rows or columns adds additional constraints to the
original `R1CS`{: .mathsf} instance, but they cannot turn an
unsatisfiable instance into a satisfiable one. (That being said, the
verification procedure must validate that the padding was done
correctly.)

```

## Sumcheck: A protocol for reducing many checks into one

Given a `true`{: .lowercap } `R1CS`{:.mathsf} instance $\xbb$ $:=$
$(\A,\B, \C)$, the goal of the prover is to convince a verifier that
it _knows_ a witness $\vec{w}$ $\highlight{\in}$ $\Fq^m$, such that _for all_ rows:
$(\A\cdot\vec{w})_i$ $\highlight{\circ}$ $(\B\cdot \vec{w})_i$
$\highlight{=}$ $(\C\cdot \vec{w})_i$  holds. However, succinctness
prevents a verifier from checking each row individually! Therefore, the
first design choice in building any `R1CS`{: .mathsf} based `SNARK`{:
.mathsf} is to decide how to transform a _logical claim_ about "**for
all rows**" into a claim about "**only a few rows**", without sacrificing
the soundness of the protocol.

The simplest strategy one could think of is for the verifier to _randomly_
check a `polylog`{: .mathsf} number of rows, say $\log(m)^{\kappa}$
rows. With this strategy, the probability that a malicious prover can cheat (i.e., evade detection) is $1$ $-$ $\frac{\log(m)^\kappa}{m}$.
For large values of $m$ (e.g., $m$ $\highlight{\approx}$ $2^{20}$), this
allows the prover to cheat with almost certainty!

Sumcheck [^LFKN92] is an interactive protocol for _reducing_ a prover's
claim about the _sum_ of **all** evaluations of a multivariate
polynomial over a predefined set (typically the boolean hypercube), to
a claim about **one** random evaluation of the same polynomial specified
by the verifier. In particular, if
$$
f(\vec{x}) \highlight{\in} \Fq^{(\preceq d)}[x_1,\cdots, x_s]
$$
is an $s$-variate polynomial with maximal individual degree $d$, then
Sumcheck is an _interactive protocol_ that transforms a prover's
original claim of the form
$$
F \highlight{\stackrel{?}{=}} \sum_{\vec{b} \highlight{\in} \{0,1\}^s} f(\vec{b})
$$
into a new claim of the form
$$
G \highlight{\stackrel{?}{=}}
    f(\vec{r}_\Sigma)\quad\mbox{where}\quad \vec{r}_\Sigma
  \highlight{:=} (r_1,\cdots, r_s) \highlight{\xleftarrow{\;\$\;}} \Fq^s.
$$
The soundness loss (i.e., prover's cheating probability) in the above
reduction is
$$
1 - \left(1 - \frac{d}{|\Fq|} \right)^s \highlight{\approx} s \cdot \frac{d}{|\Fq|}.
$$
(This post assumes familiarity with Sumcheck, but see
[below](#aside--sumcheck-protocol) for a quick overview, or my previous
post on Sumcheck for an in-depth analysis.)

Spartan's meta strategy is to reduce an `R1CS`{: .mathsf} claim to a
Sumcheck claim with $s \highlight{=} O(\log |m|)$ and $d$
$\highlight{\leq}$ $3$. Unlike the random row selection strategy,
Sumcheck provides much better soundness guarantees.

```Aside [Sumcheck Protocol] {#aside--sumcheck-protocol }

Let $f(\vec{x}) \highlight{\in} \Fx{d}[x_1,\cdots,x_s]$ be a _witness_
 polynomial known to a prover $\P$. Let $\V$ be a verifier with
_one-time oracle access_ to $f$. Suppose the prover has a claim of the
form
$$
\begin{equation}
F \highlight{=} \sum_{\;\vec{b}\;\highlight{\in}\;\braces{0,1}^s} f(\vec{b}).
\label{sumcheckSumEquation}
\end{equation}
$$
Through interaction, the Sumcheck protocol _reduces_ the prover's claim
about the sum of $2^s$ evaluations of $f(\vec{x})$, into a claim about a
single (honest) evaluation of $f(\vec{x})$ at a random point
$\vec{r}_\Sigma$, chosen by the verifier. In other words, the Sumcheck
protocol allows a verifier to systematically transform $F \in \Fq$ into
a new value $G \in \Fq$ (based on verifier's randomness
$\vec{r}_\Sigma$), such that

Completeness
  : If \eqref{sumcheckSumEquation} holds, then
   $$
        \Pr{\vec{r}_\Sigma \highlight{\xleftarrow{\;\$\;}} \Fq^s}
        {G = f(\vec{r}_\Sigma)} \highlight{=} 1.
   $$

Soundness
  : If $\eqref{sumcheckSumEquation}$ _does not_ hold, then for all
    (even computationally unbounded) malicious provers
    $$
        \Pr{\vec{r}_\Sigma \highlight{\xleftarrow{\;\$\;}} \Fq^s}
        {G = f(\vec{r}_\Sigma)}
        \highlight{\le}
        1 - \left(1-\frac{d}{|\Fq|}\right)^s
        \highlight{\approx} s\cdot\frac{d}{|\Fq|}.
    $$
    {: .details}

`Note`{:.bul}: This interpretation in terms of a reduction is
nonstandard; however, it better captures the mechanics of Sumcheck.

The detailed Sumcheck protocol is described below.

<div markdown="1" class="details claim-end">
At the start of the protocol, the verifier $\V$ knows the claimed sum
$F$ $\highlight{:=}$ $\sum_{\vec{b} \highlight{\in} \braces{0,1}^s} f(\vec{b})$.
The verifier initializes its state with
$$
    G_0 \highlight{:=} F
$$
and the prover initiates the protocol as follows:

> `Initial Round`{: .larger-font .lowercap .math-accent #aside--sumcheck-initial-round}
> {: style="margin-bottom:0px;"}
> <hr style="margin-top:0px"/>
> $\P \althighlight{\longrightarrow} \V$
>   : The prover computes
      $$
        f_1(X) \highlight{:=} \sum_{\;\vec{b}_i\;\highlight{\in}\;\braces{0,1}^{s - \highlight{1}}} f(X, \vec{b})\quad \highlight{\in}\;\Fx{d}[X]
      $$
      and sends the $d+1$ coefficients of $f_1(X)$ to the verifier.
>
{: .details style="margin-left:15px;" }

After the prover sends $f_1(X)$, $\V$ and $\P$ interact for $i$
$\highlight{:=}$ $\braces{1,\cdots, \highlight{s-1}}$ rounds as follows:

> `Intermediate Rounds`{: .larger-font .lowercap .math-accent #aside--sumcheck-intermediate-rounds}
> {: style="margin-bottom:0px;"}
> <hr style="margin-top:0px"/>
> $\V \althighlight{\longrightarrow} \P$
>   : On receiving $f_i(X)$, the verifier checks if
      $$
        G_{i-1} \highlight{\stackrel{?}{=}} f_{i}(0) + f_{i}(1)
        \quad \highlight{\mbox{and}} \quad
        \operatorname{degree}_X(f_i) \highlight{\stackrel{?}{\le}} d.
      $$
      If either check fails, the verifier outputs
      `false`{: .lowercap} to indicate that the prover's claim is incorrect.
>   : If the check succeeds, then the verifier samples
      $$r_i \highlight{\xleftarrow{\;\$\;}} \Fq$$
      and updates its state to
      $$
        G_i \highlight{:=} f_i(r_i)
      $$
>   : The verifier then sends $r_i$ to the prover.
>
> $\P \althighlight{\longrightarrow} \V$
>   : On receiving $\highlight{r_i}$, the prover computes the following univariate
      polynomial
      $$
        f_{i+1}(\highlight{X}) \highlight{:=} \sum_{\,\vec{b}_i\; \highlight{\in}\; \braces{0,1}^{s - \highlight{i} - \highlight{1}}} f(r_1,\cdots, r_{i-1}, \highlight{r_i}, \highlight{X}, \vec{b})
        \quad \highlight{\in}\; \Fx{d}[\highlight{X}]
      $$
>    : The prover then sends the $d+1$ coefficients of $f_{i+1}(X)$ to
       the verifier.
>
{: .details style="margin-left:15px;" }

At the end of $s{-}1$-th iteration, the verifier would have received
$f_s(r_1,\cdots, r_{s-1}, X)$ from the prover. For the final
judgement call, the verifier performs the following steps:

> `Final Round`{: .larger-font .lowercap .math-accent #aside--sumcheck-final-round }
> {: style="margin-bottom:0px;"}
> <hr style="margin-top:0px"/>
>
> $\V \althighlight{\longrightarrow} \odot $
>   : On receiving $f_s(X)$, the verifier checks if
      $$
        G_{s-1} \highlight{\stackrel{?}{=}} f_{s}(0) + f_{s}(1).
      $$
>   : If the check fails, the verifier aborts and outputs `false`{: .lowercap}
      to indicate that the prover's claim is incorrect.
>   : If the check succeeds, then the verifier samples
      $r_s \highlight{\xleftarrow{\;\$\;}} \Fq$ and updates its final
      state to
      $$
        \cssId{sumcheck-oracle-claim-value}{G} \highlight{:=} G_s = f_s(r_s).
      $$
      The verifier then makes an **oracle query** to $f(\vec{x})$ at
      $(r_1,\cdots, r_{s-1}, \highlight{r_{s}})$ and checks if
      $$
        G \highlight{\stackrel{?}{=}} f(r_1,\cdots, r_{s-1}, \highlight{r_{s}}).
      $$
      If values match, the verifier outputs `true`{:.lowercap} otherwise
      `false`{: .lowercap}.
>
{:.details }
</div>

```

```Notation [Sumcheck] {#notation--sumcheck open }

Let $\vec{r}_\Sigma$ $\highlight{:=}$ $(r_1,\cdots, r_s)$
$\highlight{\in}$ $\Fq^s$ be the verifier's random challenge sent to the
prover during the Sumcheck [protocol
execution](#aside--sumcheck-final-round). Let
$\href{#sumcheck-oracle-claim-value}{G}$ $\highlight{\in}$ $\Fq$ be the
verifier's _expected response_ from the oracle, and let
$f(\vec{r}_\Sigma)$ be the _actual response_. Then the following
notation captures this information symbolically:

$$
    F \highlight{\stackrel{?}{=}} \sum_{\vec{b} \in \{0,1\}^s} f(\vec{b})
\stackrel{\vec{r}_\Sigma}{\highlight{\implies}}
    G \highlight{\stackrel{?}{=}} f(\vec{r}_\Sigma)
$$

```

## From <span class="mathsf">R1CS</span> to Polynomials {#section--r1cs-to-polynomials}

There are two challenges in reducing an `R1CS`{: .mathsf} instance into
a Sumcheck instance: One for the prover and one for the verifier-

>
> Prover
>   : How to arithmetize an `R1CS`{: .mathsf} instance $\xbb$
      $\highlight{:=}$ $(\A$, $\B$, $\C)$ $\highlight{\in}$
      $(\Fq^{m\times m})^3$ such that the _cost_ of arithmetization is
      linear in the witness size $m$ (not $m^2$, which is the actual
      size of $\A$, $\B$, and $\C$)? (Recall that arithmetizing $\xbb$
      means turning  $\A$, $\B$, $\C$ and the witness $\vec{w}$ (in case
      of satisfying assignment) into a set of multivariate polynomials
      such that $\xbb$ is satisfied _if and only if_ some equivalent
      relation on the multivariate polynomials and the witness is
      satisfied.)
>
> Verifier
>   : Given an arithmetization $f_\xbb(\vec{x})$ $\highlight{\in}$
      $\Fx{d}[x_1,\cdots,x_s]$ of $\xbb$, how to implement the [last
      round](#aside--sumcheck-final-round) Sumcheck oracle call $G$
      $\stackrel{?}{=}$ $f_\xbb(r_1,\cdots, r_s)$ in $\polylog(m)$ time.
      Note that if $s$ $=$ $\lceil\log m \rceil$, then $f_\xbb(\vec{x})$
      has $O(2^s) = O(m)$ coefficients and directly evaluating $f$
      requires at least reading all the coefficients of $f$, which can't
      be made sublinear in $m$.
>
{: .details }

As indicated before, Spartan addresses the prover's challenge by
exploiting the sparse nature of `R1CS`{: .mathsf} matrices. In
particular, if matrices $\A, \B,$ and $\C$ have $O(m)$ non-zero
coefficients, then Spartan specifies an arithmetization procedure with
time complexity $O(m)$ instead of $O(m^2)$. For the verifier, Spartan
relies on a Polynomial Commitment Scheme (`PCS`{:.mathsf }), such as `WHIR`{:.mathsf },
to bring down the verifier's cost to sublinear query as well as its time
complexity.

The next few subsections describe the process of `R1CS`{:.mathsf}
arithmetization in Spartan.

### Matrix Vector Arithmetization {#subsection--matrix-vector-arithmetization}

```Notation [Bit decomposition] {#notation--bit-decomposition }

* Let $m \in \ZZ_{>0}$ be a positive integer, then
  $$
   s \highlight{:=} \ceil{\log (m+1)}
  $$
  denotes the number of bits needed to represent any non-negative
  integer less than $m$.

* The set of all non-negative integers strictly less than $m$ is
  denoted by
  $$
    \cssId{notation--integer-bracket}{\href{#notation--integer-bracket}{[m]}} \highlight{:=} \braces{0, \cdots, m-1} \highlight{\subseteq} \ZZ_{\ge 0}.
  $$

* Given an index $k$ $\highlight{\in}$ $\href{#notation--integer-bracket}{[m]}$ then
  $$
    \vec{k} \highlight{:=} \mathsf{bit\_decomposition}(k) \highlight{\in} \{0,1\}^s \subseteq \Fq^s
  $$
  denotes the binary decomposition of $k$ according to some
  fixed convention, e.g., MSB first, and treated as a vector of
  field element .

  `Note`{:.bul}: Here $\vec{k} \in \Fq^s$ is an ordered tuple of _field
  elements_, while $k$ (without arrow on head) is just a non-negative
  integer less than $m$.

```

Let $\Mat{M}$ $\highlight{\in}$ $\Fq^{m\times m}$ be a square matrix and
let $s$ $\highlight{=}$ $\floor{\log m} + 1$ be the number of _bits_
needed to represent the _row-index_ or _column-index_ of $\M$. Let
$\mathcal{B}_s \highlight{:=} \{0,1\}^{s} \subseteq \Fq^s$ denote the
$s$-dimensional boolean hypercube.

To arithmetize $\Mat{M}$, the $\Mat{M}[i,j]$ entry of $\Mat{M}$ can
be treated as the interpolated value of a _multilinear_ polynomial
$$
\mle{M}(\vec{x}, \vec{y})
    \highlight{\in}
    \Fx{1}[x_1,\cdots, x_s\highlight{;}\;y_1,\cdots, y_s]
$$
such that
$$
\forall (\vec{i}, \vec{j})
    \highlight{\in}
    \mathcal{B}_{s}\highlight{\times}\mathcal{B}_{s}\highlight{:}\quad

\mle{M}(\vec{i},\vec{j}) \highlight{=} \left \{
    \begin{array}{ll}
        \Mat{M}[i,j] & \mbox{if } (i,j) \highlight{\in} \href{#notation--integer-bracket}{[m]}\highlight{\times}\href{#notation--integer-bracket}{[m]}\\
        0 & \mbox{otherwise}
    \end{array}
    \right .
$$

This unique multilinear polynomial (henceforth, the MLE) can be expressed as
$$
\begin{equation}
\mle{M}(\vec{x},\vec{y})
    \highlight{:=}
\sum_{i \in [m]}
    \sum_{j \in [m]}
        \Mat{M}[i,j]\cdot\eq(\vec{x}, \vec{i})\cdot \eq(\vec{y}, \vec{j})
\label{matrix-arithmetization}
\end{equation}
$$
where $\eq(\vec{x}, \vec{a}) \highlight{\in} \Fx{1}[x_1,\cdots,x_s]$ is
the Lagrange basis
$$
\eq(\vec{x}, \vec{a})
    :=
\prod_{i \highlight{\in} \{1,\cdots, s\}}
    \left[
        x_i\cdot a_i + (1-x_i)\cdot(1-a_i)
    \right]
    =
    \begin{cases} 1 & \text{if}\; (\vec{x} \highlight{=} \vec{a}) \highlight{\wedge} (\vec{a} \highlight{\in} \{0,1\}^s)  \\
                  0 & \text{if}\; (\vec{x} \highlight{\neq} \vec{a}) \highlight{\wedge} (\vec{x} \mbox{ and } \vec{a} \highlight{\in} \{0,1\}^s) \\
                  \highlight{\in} \Fq& \text{otherwise} \end{cases}
$$

Similarly, given the witness vector $\vec{w} \highlight{\in} \Fq^m$, its
MLE can be expressed as

$$
\begin{equation}
\mle{w}(\vec{y})
    \highlight{=}
        \sum_{i \highlight{\in} [m]}
            \vec{w}[i]\cdot \eq(\vec{y}, \vec{i})
        \highlight{\in} \Fx{1}[y_1,\cdots,y_s]
\label{vector-arithmetization}
\end{equation}
$$

Given this arithmetization, notice that $\forall (i,j) \highlight{\in} \href{#notation--integer-bracket}{[m]}\highlight{\times}\href{#notation--integer-bracket}{[m]}$:

$$
 \Mat{M}[i,j]\cdot \vec{w}[j] = \mle{M}(\vec{i}, \vec{j})\cdot \mle{w}(\vec{j})
$$

### <span class="mathsf">R1CS</span> Arithmetization {#subsection--r1cs-arithmetization}

```Theorem [Multivariate <span class="mathsf">R1CS</span> Arithmetization] {#theorem--r1cs-arithmetization}

Let $\xbb$ $\highlight{:=}$ $(\A, \B, \C)$ $\highlight{\in}$
$(\Fq^{m\highlight{\times} m})^3$ be an `R1CS`{:.mathsf} instance, and
let $\vec{w}$ $\highlight{\in}$ $\Fq^{m}$ be a vector of dimension $m$.
Let $\mathcal{B}_s$ $\highlight{:=}$ $\{0,1\}^s$ denote the boolean
hypercube where $s$ $\highlight{=}$ $\floor{\log m} + 1$ and
let
$$
    \begin{array}{rrrllr}
    \mle{A}(\vec{x},\vec{y}),
    &\mle{B}(\vec{x},\vec{y}),
    &\mle{C}(\vec{x},\vec{y})
        &\highlight{\in}
    &\Fx{1}[x_1,\cdots,x_s;\;y_1,\cdots, y_s] & \mbox{and}\\
    & & \mle{w}(\vec{y}) &\highlight{\in} & \Fx{1}[y_1,\cdots, y_s] &
    \end{array}
$$
denote the arithmetization of $\A$, $\B$, $\C$ and $\vec{w}$
as described in \eqref{matrix-arithmetization} and
\eqref{vector-arithmetization}, respectively.

Let the **arithmetized `R1CS`{: .mathsf} instance** be defined as
$$
\cssId{theorem--arithmetized-r1cs-instance}{\widehat{f}(\vec{x})} \highlight{:=}
    \left(
        \sum_{y \in \href{#notation--integer-bracket}{[m]}}
            \mle{A}(\vec{x}, \vec{y})\cdot \mle{w}(\vec{y})
    \right )
    \highlight{\cdot}
    \left(
        \sum_{y \in \href{#notation--integer-bracket}{[m]}}
            \mle{B}(\vec{x}, \vec{y})\cdot \mle{w}(\vec{y})
    \right )
    \highlight{-}
    \left(
        \sum_{y \in \href{#notation--integer-bracket}{[m]}}
            \mle{C}(\vec{x}, \vec{y})\cdot \mle{w}(\vec{y})
    \right ) \highlight{\in} \Fx{2}[x_1,\cdots,x_s]
$$
Then $\vec{w}$ is a valid witness of $\xbb$, _if and only if_,
$\widehat{f}(\vec{x}) = 0$ for all values of $\vec{x} \in \mathcal{B}_s$,
that is
$$
    (\A\cdot \vec{w})\highlight{\circ}(\B\cdot \vec{w}) = \C\cdot \vec{w}
    \highlight{\iff}
    \widehat{f}(\vec{x}) = 0\; \forall \vec{x} \highlight{\in} \mathcal{B}_s.
$$

 `Note`{:.bul}: $\widehat{f}(\vec{x})$ as a polynomial function is only
 required to be zero on $\mathcal{B}_s$, not _identically_ zero on the
 entire $\Fq^s$. Also note that $\vec{w}=0$ satisfies all
 `R1CS`{: .mathsf} instances.

```

```Proof {#proof--r1cs-arithmetization}
>
> $(\Rightarrow)$
>    : If the `R1CS`{: .mathsf} instance is satisfiable, then by
       definition
        $$
            \forall i \highlight{\in} \href{#notation--integer-bracket}{[m]}:
                \quad
                \left(
                    \sum_{j \highlight{\in} \href{#notation--integer-bracket}{[m]}}
                        \A[i,j]\cdot \vec{w}[j]
                \right)
                \cdot
                \left(
                    \sum_{j \highlight{\in} \href{#notation--integer-bracket}{[m]}}
                        \B[i,j]\cdot \vec{w}[j]
                \right)
                -
                \left(
                    \sum_{j \highlight{\in} \href{#notation--integer-bracket}{[m]}}
                        \C[i,j]\cdot \vec{w}[j]
                    \right)
                = 0
        $$
>
>       By definition in \eqref{matrix-arithmetization} and
        \eqref{vector-arithmetization} for all $(i,j)$ $\highlight{\in}$
        $[m]\highlight{\times}[m]$:
>       $$
                \begin{array}{rcl}
            \mle{M}(\vec{i}, \vec{j})\cdot \mle{w}(\vec{j})
                &=& \left(\sum_{a \in [m]} \sum_{b \in [m]}
        \Mat{M}[a,b]\cdot\eq(\vec{i}, \vec{a})\cdot \eq(\vec{j}, \vec{b}))\right)
                    \cdot
        \left(\sum_{c \in [m]} \vec{v}[c]\cdot\eq(\vec{j}, \vec{c})\right)
         \\
                &=& \Mat{M}[i,j]\cdot \vec{w}[j]
                \end{array}

        $$
        Therefore, $\forall i \highlight{\in} \href{#notation--integer-bracket}{[m]}$:
        $$
        \begin{array}{rll}
            \widehat{f}(\vec{i})
        &=&
            \left(
                \sum_{j \highlight{\in} [m]} \mle{A}(\vec{i}, \vec{j})
                \cdot \mle{w}(\vec{j})
            \right )
            \cdot
            \left(
                \sum_{j \highlight{\in} [m]} \mle{B}(\vec{i}, \vec{j})
                \cdot \mle{w}(\vec{j})
            \right )
            -
            \left(
                \sum_{j \highlight{\in} [m]} \mle{C}(\vec{i}, \vec{j})
                \cdot \mle{w}(\vec{i}) \right ) \\
        &=&
            \left(
                \sum_{j \highlight{\in} [m]}\A[i,j]
                \cdot \vec{w}[j]
            \right)
            \cdot
            \left(\sum_{j \highlight{\in} [m]}\B[i,j]
                \cdot \vec{w}[j]
            \right)
            -
            \left(
                \sum_{j \highlight{\in} [m]}\C[i,j]
                    \cdot \vec{w}[j]
            \right) \\
        &=& 0
        \end{array}
        $$
>
{: .details .claim-end}

> $(\Leftarrow)$
>    : Conversely, given four _multilinear_ polynomials
        $(\mle{A}$, $\mle{B}$, $\mle{C}$, $\mle{w})$ with
        $\mle{w} \neq 0$ and $\widehat{f}$ defined as before, if
        $\widehat{f}(\vec{i}) = 0$ for all $i$ $\highlight{\in}$ $\href{#notation--integer-bracket}{[m]}$, our goal is to prove that
        there exists a satisfiable `R1CS`{: .mathsf} instance
        $(\A, \B, \C, \vec{w})$ such that $(\A\cdot\vec{w})$
        $\highlight{\circ}$ $(\B\cdot \vec{w})$ $\highlight{=}$
        $(\C\cdot\vec{w})$.
>
>       Since $f(\vec{i})$ $\highlight{=}$ $0$ for all
        $i \highlight{\in} [m]$, there exist $m$ equations of the form:
        $$
            0 = \left(
                    \sum_{j \highlight{\in} [m]}
                        \mle{A}(\vec{i},\vec{j})
                        \cdot
                        \mle{w}(\vec{j})
                \right)
                \cdot
                \left(
                    \sum_{j \highlight{\in} [m]}
                        \mle{B}(\vec{i},\vec{j})
                        \cdot
                        \mle{w}(\vec{j})
                \right)
                -
                \left(
                    \sum_{j \highlight{\in} [m]}
                        \mle{C}(\vec{i},\vec{j})
                        \cdot
                        \mle{w}(\vec{j})
                \right)
        $$
>       These $m$ equations can be interpreted as a satisfiable
        `R1CS`{:.mathsf} instance $\xbb$ $\highlight{:=}$ $(\A, \B, C)$
        and non-zero witness $\vec{w}$ where
        $$
            \forall (i,j) \highlight{\in} [m]\highlight{\times}[m]:\;
            \left \{
            \begin{array}{cll}
            \Mat{A}[i,j] &\highlight{:=}& \mle{A}(\vec{i}, \vec{j}) \\
            \Mat{B}[i,j] &\highlight{:=}& \mle{B}(\vec{i}, \vec{j}) \\
            \Mat{C}[i,j] &\highlight{:=}& \mle{C}(\vec{i}, \vec{j}) \\
            \vec{w}[j] &\highlight{:=}& \mle{w}(\vec{j})
            \end{array}
            \right .
        $$
>
{: .details .claim-end}

```

```Notation {#notation--abc-bar open }

For notational convenience, define the following intermediate polynomials:

$$
\left .
\begin{array}{rll}
    \overline{A}(\vec{x})
        & \highlight{:=}
        & \sum_{\vec{j} \in \{0,1\}^s}
                \mle{A}(\vec{x}, \vec{j})
                \cdot
                \mle{w}(\vec{j}) \\
    \overline{B}(\vec{x})
        & \highlight{:=}
        & \sum_{\vec{j} \in \{0,1\}^s}
                \mle{B}(\vec{x}, \vec{j})
                \cdot
                \mle{w}(\vec{j}) \\
    \overline{C}(\vec{x})
        & \highlight{:=}
        & \sum_{\vec{j} \in \{0,1\}^s}
                \mle{C}(\vec{x}, \vec{j})
                \cdot
                \mle{w}(\vec{j})
\end{array}
\quad \right \}  \highlight{\in}  \Fx{1}[x_1,\cdots, x_s].
$$

With the new notation, the arithmetized `R1CS`{: .mathsf} instance can
be written as:
$$
    \widehat{f}(\vec{x})
        \highlight{=}
        \overline{A}(\vec{x})
        \cdot
        \overline{B}(\vec{x})
        -
        \overline{C}(\vec{x}) \quad \highlight{\in} \Fx{2}[x_1,\cdots, x_s]
$$

```

```Remark

Since $(\overline{A}, \overline{B}, \overline{C})$ is a collection of multilinear polynomials, the individual degree of each $x_i$ in $\widehat{f}(x_1,\cdots, x_s)$ can be at most $2$. Furthermore, unless $\overline{A}$ or $\overline{B}$ is a constant polynomial, $\widehat{f}(\vec{x})$ will not be an identically zero polynomial since $\overline{A}(\vec{x})\cdot\overline{B}(\vec{x})$ is multi-quadratic while $\overline{C}(\vec{x})$ is multilinear.

```

In summary, with overwhelming probability, $\widehat{f}$ is not an identically zero polynomial for a randomly selected `R1CS`{: .mathsf} instance.

## Naïve Spartan {#section--naïve-spartan}

Given an [arithmetized <span class="mathsf">R1CS</span>
instance](#theorem--arithmetized-r1cs-instance) $\widehat{f}$, it's tempting
to think that the verifier can directly invoke
[Schwartz-Zippel](https://en.wikipedia.org/wiki/Schwartz%E2%80%93Zippel_lemma){:
target="_blank" } lemma by sampling $\vec{r} \xleftarrow{\$}
\Fq^s$ and validating that

$$
\widehat{f}(\vec{r})
    \highlight{:=}
        \overline{A}(\vec{r})\cdot \overline{B}(\vec{r})
        -
        \overline{C}(\vec{r}) \stackrel{?}{=} 0
$$

To do that, since $\overline{A}, \overline{B},$ and $\overline{C}$ are
defined as a sum over the boolean hypercube, the prover $\mathcal{P}$
and the verifier $\mathcal{V}$ could check the validity of the claim
above as follows:

### Failed Attempt {#section--naïve-spartan-failed-attempt}

<div class="details" markdown="1" id="section--naïve-spartan-failed-attempt-setup">
`Setup`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

Both the prover and the verifier get access to the `R1CS`{:.mathsf} instance
$$
    \xbb \highlight{:=} (\A, \B, \C) \highlight{\in} (\Fq^{m\highlight{\times} m})^3
$$
and an honest prover also gets access to the witness vector
$\vec{w} \highlight{\in} \Fq^m$.

Honest prover computes:

* The arithmetizations $\mle{A}(\vec{x}, \vec{y})$,
  $\mle{B}(\vec{x}, \vec{y})$, $\mle{C}(\vec{x}, \vec{y})$ and
  $\mle{w}(\vec{y})$ of $\A$, $\B$, $\C$ and $\vec{w}$.

* Polynomial commitments $[ \mle{A} ]$, $[\mle{B}]$, $[\mle{C}]$, and $[\mle{w}]$.

Verifier computes nothing.

</div>

<div class="details" markdown="1"
    id="section--naïve-spartan-failed-attempt-protocol-execution">
`Protocol Execution`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

$\mathcal{P} \althighlight{\longrightarrow} \mathcal{V}$
  : Honest prover sends the polynomial commitments $[ \mle{A} ]$,
    $[\mle{B}]$, $[\mle{C}]$, and $[\mle{w}]$ to the verifier.
    Throughout the protocol, a dishonest prover can send whatever it
    wants at any step.

$\mathcal{V} \althighlight{\longrightarrow} \mathcal{P}$
  : The verifier samples a random challenge $\vec{r}$
    $\highlight{\xleftarrow{\$}}$ $\Fq^s$ and sends $\vec{r}$ to the
    prover.

$\mathcal{P} \althighlight{\longrightarrow} \mathcal{V}$
  : Honest prover evaluates
    $$ \begin{aligned} v_A &\;\highlight{:=}\; \overline{A}(\vec{r})\\
            v_B &\; \highlight{:=}\; \overline{B}(\vec{r})\\
            v_C &\; \highlight{:=}\; \overline{C}(\vec{r})
        \end{aligned}
    $$
    and sends $(v_a, v_b, v_c)$ $\highlight{\in}$ $\Fq^3$ to the
    verifier.

$\mathcal{V} \althighlight{\longrightarrow} \mathcal{P}$
  : The verifier checks if
    $$
       v_A\cdot v_B \highlight{\stackrel{?}{=}} v_C
    $$
    and returns `false`{:.lowercap} if the check fails.

    If the check succeeds, and _assuming_ the prover followed the
    protocol exactly as specified (i.e., the prover is semi-honest),
    then the probability of $\xbb$ still being unsatisfiable is
    $s\cdot \frac{2}{|\Fq|}$ by
    [Schwartz-Zippel](https://en.wikipedia.org/wiki/Schwartz%E2%80%93Zippel_lemma){:
    target="_blank" } lemma. Of course, the prover is Darth Vader
    malicious, and the verifier has no assurance that $(v_A, v_B, v_C)$
    corresponds to the evaluation of $\overline{A}(\vec{x})$,
    $\overline{B}(\vec{x})$, and $\overline{C}(\vec{x})$ at $\vec{r}$.

    To validate these secondary claims, $\mathcal{P}$ and $\mathcal{V}$
    can use Sumcheck. Recall that $\overline{A}(\vec{x})$,
    $\overline{B}(\vec{x})$, $\overline{C}(\vec{x})$ are
    [defined](#notation--abc-bar) as the _sum of evaluations of
    polynomials_, which is the perfect setup for the Sumcheck protocol.

$\mathcal{P} \althighlight{\leftleftarrows} \Sigma \althighlight{\rightrightarrows} \mathcal{V}$
  : $\mathcal{P}$ and $\mathcal{V}$ run three independent copies
    of Sumcheck protocol with verifier randomness
    $(\vec{r}_\Sigma^A, \vec{r}_\Sigma^B, \vec{r}_\Sigma^C)$ to reduce
    a claim about
    $(\overline{A}(\vec{r}), \overline{B}(\vec{r}), \overline{C}(\vec{r}))$,
    to a claim about the polynomial evaluation of _committed multilinear
    polynomials_ $\mle{A}$, $\mle{B}$, $\mle{C}$ and $\mle{w}$ with values
    $(\hat{v}_A, \hat{v}_B, \hat{v}_C)$, i.e.,
    $$
    \begin{aligned}
        v_A &\stackrel{?}{=}
            \sum_{\vec{b} \in \mathcal{B}_s}
                \mle{A}(\vec{r}, \vec{b})\cdot \mle{w}(\vec{b})
            \href{#notation--sumcheck}{\stackrel{\vec{r}_\Sigma^A}{\highlight{\implies}}}
                \hat{v}_A \stackrel{?}{=}
                    \mle{A}(\vec{r}, \vec{r}_\Sigma^A)
                        \cdot
                    \mle{w}(\vec{r}_\Sigma^A)\\
        v_B &\stackrel{?}{=}
            \sum_{\vec{b} \in \mathcal{B}_s}
                \mle{B}(\vec{r}, \vec{b})\cdot \mle{w}(\vec{b})
            \href{#notation--sumcheck}{\stackrel{\vec{r}_\Sigma^B}{\highlight{\implies}}}
                \hat{v}_B \stackrel{?}{=}
                    \mle{B}(\vec{r}, \vec{r}_\Sigma^B)
                        \cdot
                    \mle{w}(\vec{r}_\Sigma^B) \\
        v_C &\stackrel{?}{=}
            \sum_{\vec{b} \in \mathcal{B}_s}
                \mle{C}(\vec{r}, \vec{b})\cdot \mle{w}(\vec{b})
            \href{#notation--sumcheck}{\stackrel{\vec{r}_\Sigma^C}{\highlight{\implies}}}
                \hat{v}_C \stackrel{?}{=}
                    \mle{C}(\vec{r}, \vec{r}_\Sigma^C)
                        \cdot
                    \mle{w}(\vec{r}_\Sigma^C)
    \end{aligned}
    $$
    where the [notation $\stackrel{\vec{r}_\Sigma^{Z}}{\highlight{\implies}}$](#notation--sumcheck) means Sumcheck _reduction_ using verifier
    randomness $\vec{r}_\Sigma^Z$.
</div>

<div class="details claim-end" markdown="1"
     id="section--naïve-spartan-failed-attempt-final-validation">
`Final Validation`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

At the end of the three Sumcheck rounds, the verifier's expected value
of
$\mle{A}(\vec{r}, \highlight{\vec{y}}) \cdot \mle{w}(\highlight{\vec{y}})$,
$\mle{B}(\vec{r}, \highlight{\vec{y}}) \cdot \mle{w}(\highlight{\vec{y}})$,
and
$\mle{C}(\vec{r}, \highlight{\vec{y}}) \cdot \mle{w}(\highlight{\vec{y}})$
for the value of $\highlight{\vec{y}}$ at
$\vec{r}_\Sigma^A$, $\vec{r}_\Sigma^B$, and $\vec{r}_\Sigma^C$
respectively are $\hat{v}_A$, $\hat{v}_B$ and $\hat{v}_C$. The verifier
needs to validate the following equalities:

$$
\begin{array}{rcl}
\hat{v}_A
    & \highlight{\stackrel{?}{=}}
    & \mle{A}(\vec{r}, \vec{r}_\Sigma^A) \cdot \mle{w}(\vec{r}_\Sigma^A)\\
\hat{v}_B
    & \highlight{\stackrel{?}{=}}
    & \mle{B}(\vec{r}, \vec{r}_\Sigma^B) \cdot \mle{w}(\vec{r}_\Sigma^B)\\
\hat{v}_C
    & \highlight{\stackrel{?}{=}}
    & \mle{C}(\vec{r}, \vec{r}_\Sigma^B) \cdot \mle{w}(\vec{r}_\Sigma^C)\\
\end{array}
$$

Since the prover had sent commitments to $[\mle{A}]$, $[\mle{B}]$,
$[\mle{C}]$ and $[\mle{w}]$ at the start of the protocol, the verifier
can make the following $6$ `PCS`{:.mathsf } opening requests
$$
    \left \{\mle{A}(\vec{r}, \highlight{\vec{r}_\Sigma^A}),
            \mle{B}(\vec{r}, \highlight{\vec{r}_\Sigma^B}),
            \mle{C}(\vec{r}, \highlight{\vec{r}_\Sigma^C}),
            \mle{w}(\highlight{\vec{r}_\Sigma^A}),
            \mle{w}(\highlight{\vec{r}_\Sigma^B}),
            \mle{w}(\highlight{\vec{r}_\Sigma^C})
    \right\}
$$
and directly check the equalities above.
</div>

Alas, **this scheme does not work** because of a technicality! The claim
that $\widehat{f}(\vec{x}) = 0$, is only valid over the boolean hypercube
$\{0,1\}^s$, not for any randomly sampled point $\vec{r}$ from the
entire domain $\Fq^s$.

Spartan solves this problem by multi-linearizing $\widehat{f}(\vec{x})$.
Given, $\widehat{f} \highlight{\in} \Fx{2}[x_1,\cdots,x_s]$ consider another
polynomial $\mathcal{Q}(\vec{\tau})$ with the following properties:

1. $\mathcal{Q}(\vec{\tau})$ is multilinear, i.e.,
   $\mathcal{Q}(\vec{\tau}) \highlight{\in} \Fx{1}[\tau_1,\cdots,
   \tau_s]$, and

2. The value of $\widehat{f}$ and $\mathcal{Q}$ match exactly on the boolean
   hypercube, i.e.,
   $\forall \vec{b} \highlight{\in} \{0,1\}^s\highlight{:}\quad \mathcal{Q}(\vec{b}) = \widehat{f}(\vec{b})$

Since $\mathcal{Q}$ is multilinear, it's easy to efficiently compute
$\mathcal{Q}$ from $\widehat{f}$ using Lagrange interpolation as follows:

$$
\mathcal{Q}(\vec{\tau})
    \highlight{:=}
\sum_{\vec{x} \in \{0,1\}^s}
    \widehat{f}(\vec{x})
    \cdot
    \eq(\vec{b}, \vec{\tau})
\quad
    \highlight{\in}
\quad
    \Fx{1}[\tau_1,\cdots, \tau_s]
$$

[Recall](#theorem--r1cs-arithmetization) that an `R1CS`{: .mathsf}
instance is satisfiable _if and only if_ $\widehat{f}(\vec{x})$ is
**identically zero** over the boolean hypercube $\{0,1\}^s$. Extending
this fact to $\mathcal{Q}(\vec{\tau})$, it's easy to see that
$\mathcal{Q}(\vec{\tau})$ is an arithmetization of a satisfying R1CS
instance, _if and only if_ $\mathcal{Q}(\vec{\tau})$ is the
**identically zero** polynomial
$$
\mathcal{Q}(\vec{\tau}) = 0 \in \Fx{1}[\tau_1,\cdots,\tau_s]
$$
(Recall that a multilinear polynomial is uniquely determined by the values
it takes on its basis polynomials.)

Based on this observation, the following subsection describes a correct,
but still naïve, instantiation of Spartan `PIOP`{: .mathsf }.

### Successful Attempt {#section--naïve-spartan-successful-attempt}

``` Notation {#notation--r1cs-sumcheck-poly open }

Based on the discussion in the last section, the following notation is
used in the rest of the document:

$$
    \begin{array}{rlll}
        \cssId{notation--r1cs-sumcheck-poly-g}{\mathcal{G}(\vec{x}, \vec{\tau})}
            & \highlight{:=}
            & \widehat{f}(\vec{x})\cdot \eq(\vec{x}, \vec{\tau})
            & \highlight{\in}
            & \Fx{3}[x_1,\cdots,x_s;\;\tau_1,\cdots, \tau_s] \\
        \cssId{notation--r1cs-sumcheck-poly-q}{\mathcal{Q}(\vec{\tau})}
            & \highlight{:=}
            & \sum_{\vec{x} \highlight{\in} \{0,1\}^s} \mathcal{G}(\vec{x}, \vec{\tau})
            & \highlight{\in}
            & \Fx{1}[\tau_1,\cdots, \tau_s]
    \end{array}
$$

```

<figure id="figure--naïve-spartan-successful-attempt">
    <img id="spartan-naive-image" src="/Diagrams/2025-09-13/final/SpartanNaive.svg" style="margin-left:auto; margin-right:auto"/>
    <figurecaption id="figurecaption--naïve-spartan-successful-attempt">
    Naïve Spartan.
    </figurecaption>
</figure>


The protocol below shows a functionally correct instantiation of
Spartan, assuming that the prover and the verifier have access to an
_arbitrary-degree_ multivariate polynomial commitment scheme (`PCS`{:.mathsf }). The
goal of the prover $\mathcal{P}$ is to convince the verifier
$\mathcal{V}$ that $\mathcal{Q}(\vec{\tau})$ is an identically zero
polynomial. (Note that the maximum individual degree of $\widehat{f}$ is
$2$, so a multilinear polynomial commitment scheme such as `WHIR`{:.mathsf } will not
work in this naïve instantiation.)

The details of the protocol are summarized below (See <a
href="#figure--naïve-spartan-successful-attempt">Fig. 1</a> for a
pictorial description):

<div class="details" markdown="1" id="section--naive-spartan-successful-attempt-setup">
`Setup`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

`Goal`{: .bul #section--naive-spartan-successful-attempt-setup-goal }: The prover $\mathcal{P}$ wants to convince the verifier
$\mathcal{V}$ that $\mathcal{Q}(\vec{\tau})$ is identically zero on the
entire domain $\Fq^s$.

Honest prover computes:

* The arithmetized `R1CS`{:.mathsf} polynomial $\widehat{f}$
  $\highlight{\in}$ $\Fx{2}[x_1,\cdots,x_s]$, and

* Using a suitable Polynomial Commitment Scheme (`PCS`{:.mathsf }), the prover
  computes the polynomial commitment $[\widehat{f}]$ of
  $\widehat{f}(\vec{x})$.

Verifier computes nothing.

</div>

<div class="details" markdown="1" id="section--naïve-spartan-successful-attempt-exec">
`Protocol Execution`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

$\mathcal{P} \althighlight{\longrightarrow} \mathcal{V}$
  : Honest prover sends its polynomial commitment $[\widehat{f}]$ to the
    verifier

$\mathcal{V} \althighlight{\longrightarrow} \mathcal{P}$
  : The verifier samples $\vec{r}_\tau$ $\highlight{\xleftarrow{\$}}$
    $\Fq^s$ uniformly at random and sends it to the prover.
    The verifier expects the prover to use Sumcheck to prove the claim:
    $$
        0
        \highlight{\stackrel{?}{=}}
        \sum_{\vec{b}\in \{0,1\}^s} \widehat{f}(\vec{b})\cdot \eq(\vec{b}, \vec{r}_\tau)
    $$

 $\mathcal{P} \althighlight{\leftleftarrows} \Sigma \althighlight{\rightrightarrows} \mathcal{V}$
   : The prover and the verifier exchange Sumcheck messages as usual.
     Let $\vec{r}_\Sigma \highlight{\in} \Fq^s$ be the random challenge
     sent by the verifier to the prover. Then, at the end of the
     Sumcheck protocol, the verifier needs to validate a claim of the
     form
     $$
        \href{#sumcheck-oracle-claim-value}{G}
        \highlight{\stackrel{?}{=}}
        \widehat{f}(\vec{r}_\Sigma)\cdot \eq(\vec{r}_\Sigma, \vec{r}_\tau).
     $$
</div>

 In order to validate the last round of Sumcheck, the verifier needs to
 compute $\widehat{f}(\vec{r}_\Sigma)$ $\cdot$
 $\eq(\vec{r}_\Sigma,\vec{r}_\tau)$ "on its own." Since
 $\eq(\vec{x},\vec{\tau})$ is public, the verifier can locally (and
 efficiently, i.e., in $O(s)$ time) compute
 $\eq(\vec{r}_\Sigma,\vec{r}_\tau)$ because of its multiplicative
 nature. However, it cannot compute $\widehat{f}(\vec{r}_\Sigma)$ directly
 since it only has oracle access to $\widehat{f}$, via the commitment
 $[\widehat{f}]$. To compute $\widehat{f}(\vec{r}_\Sigma)$, the verifier will
 uses the polynomial commitment scheme as follows:

<div class="details" markdown="1" id="section--naïve-spartan-successful-attempt-final">
`Final Validation`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

$\mathcal{V} \althighlight{\longrightarrow} \mathcal{P}$
  : The verifier instructs the prover to evaluate $\widehat{f}(\vec{r}_\Sigma)$ and
     provide a proof $\pi$ of correct evaluation.

$\mathcal{P} \althighlight{\longrightarrow} \mathcal{V}$
  : The prover evaluates $F \highlight{=} \widehat{f}(\vec{r}_\Sigma)$
    and follows the `PCS`{:.mathsf} opening proof protocol to generate
    a proof $\pi$ of correct evaluation. Note that $\widehat{f}$ was
    committed by the prover _before_ the verifier had picked its
    Sumcheck randomness $\vec{r}_\Sigma$. Therefore, assuming the `PCS`{:.mathsf }
    commitment is binding, the prover cannot open
    $\widehat{f}(\vec{r}_\Sigma)$ in two different ways with more than
    non-negligible probability.

    The prover then sends $(F,\pi)$ to the verifier.

$\V \althighlight{\longrightarrow} \odot $
  : On receiving $(F,\pi)$, the verifier validates that
    $\left([\widehat{f}],\vec{r}_\Sigma,F,\pi\right)$ constitutes a valid
    evaluation proof of
    $$
        F
            \highlight{\stackrel{?}{=}}
        \widehat{f}(\vec{r}_\Sigma).
    $$
    If the check fails, the verifier returns `false`{: .lowercap}.
  : If the check succeeds, the verifier locally computes
    $\cssId{eqComputationSpartanNaive}{E} \highlight{=} \eq(\vec{r}_\Sigma, \vec{r}_\tau)$ and returns the
    output of the following check as the final result:
    $$
       G  \highlight{\stackrel{?}{=}} F \cdot E
    $$
</div>


```Remark

Over the boolean hypercube, by definition: $\vec{x}$ $\neq$ $\vec{y}$
$\highlight{\implies}$ $\eq(\vec{x},\vec{y})$ $=$ $0$. However, outside
the boolean hypercube, this is not the case, i.e., if $\vec{x}$,
$\vec{y}$ $\highlight{\in}$ $\Fq^s \highlight{\setminus \{0,1\}^s}$ then
$\vec{x}$ $\neq$ $\vec{y}$ $\highlight{\centernot\implies}$
$\eq(\vec{x},\vec{y})$ $=$ $0$.

When computing $\href{#eqComputationSpartanNaive}{E}$ $\highlight{=}$
$\eq(\vec{r}_\Sigma,\vec{r}_\tau)$ in the last round of Sumcheck
validation [above](#eqComputationSpartanNaive), since $\vec{r}_\Sigma$
and $\vec{r}_\tau$ are sampled uniformly from the entire domain $\Fq^s$
--- not just the boolean hypercube --- the value of $E$ will not be
identically zero, even though $\vec{r}_\Sigma \neq \vec{r}_\tau$. This
ensures that the prover cannot predict the value of $G$ to be $0$ with
non-negligible probability, which would lead to complete soundness loss.

```

### Soundness

The scheme described above has two sources of soundness loss (a.k.a.
cheating probability): First during the Sumcheck protocol and second
during `PCS`{:.mathsf } opening. The maximum individual degree of
$\mathcal{G}(\vec{x},\vec{r}_\tau)$ is $3$, therefore, the soundness
loss due to first Sumcheck is
$$
    s\cdot\frac{3}{|\Fq|}
$$

Assuming the `PCS`{:.mathsf } scheme has soundness loss of $\delta$, by union bound
the total cheating probability of the prover is limited to
$$
    s\cdot \frac{3}{|\Fq|} + \delta
$$

### Time complexity

Prover
  : For the Prover, the naïve arithmetization of
    $\overline{A}(\vec{x},\vec{y})$, $\overline{B}(\vec{x},\vec{y})$,
    and $\overline{C}(\vec{x},\vec{y})$ needed for the polynomial
    commitment is at least $O(m^2)$ and dominates the overall time
    complexity of the prover.

Verifier
  : For the Verifier, the time complexity is dominated by `PCS`{:.mathsf } opening
    proof verification. Even though the verifier locally computes
    $\eq(\vec{r}_\Sigma, \vec{r}_\tau)$, because of the multiplicative
    nature of $\eq$, it can be computed efficiently in $O(s)=O(\log m)$
    time.

## Spartan Full {#section--spartan-full}

Spartan `PIOP`{: .mathsf} pursues the same
[goal](#section--naive-spartan-successful-attempt-setup-goal) as naïve
Spartan but instead of committing to a single $\widehat{f}$, it commits
to $(\mle{A},\mle{B},\mle{C})$ and $\vec{w}$ individually and follows
the strategy of [failed attempt](#section--naïve-spartan-failed-attempt)
to achieve the same result. (See [Fig. 2](#figure--spartan-full) for a
pictorial representation of the protocol.)

The protocol runs in two stages. In the first stage the prover attempts
to convince the verifier that

$$
\forall \vec{\tau}\highlight{\in}\Fq^s\highlight{:}\quad
    \mathcal{Q}(\vec{\tau})
        \highlight{:=}
    \sum_{\vec{x}\in \{0,1\}^s} \mathcal{G}(\vec{x},\vec{\tau})
        \highlight{=} 0.
$$

However, unlike in naïve Spartan, the prover cannot validate the final
Sumcheck claims directly using a PCS. Instead, the prover and verifier
run a second, _batched_ Sumcheck, followed by _four_ `PCS`{:.mathsf } openings, to
complete the validation. (If the `PCS`{:.mathsf } supports
efficient batching, the four opening proofs can be batched too).

The following protocol describes the message exchange between an honest
prover $\mathcal{P}$ and a verifier $\mathcal{V}$ in more detail. (If
the prover is dishonest, it's allowed to send whatever it wants,
including maliciously chosen field elements as well as malformed
messages. The verifier should validate that (a) field elements are
encoded as expected and (b) the message flow follows the description
below.)


<div class="details" markdown="1" id="section--spartan-full-setup">
`Setup`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

As before, let
$$
    \begin{array}{rlll}
        \href{#notation--r1cs-sumcheck-poly-g}{\mathcal{G}(\vec{x}, \vec{\tau})}
            & \highlight{:=}
            & \widehat{f}(\vec{x})\cdot \eq(\vec{x}, \vec{\tau})
            & \highlight{\in}
            & \Fx{3}[x_1,\cdots,x_s;\;\tau_1,\cdots, \tau_s],\;\mbox{and} \\
        \href{#notation--r1cs-sumcheck-poly-q}{\mathcal{Q}(\vec{\tau})}
            & \highlight{:=}
            & \sum_{\vec{x} \highlight{\in} \{0,1\}^s} \mathcal{G}(\vec{x}, \vec{\tau})
            & \highlight{\in}
            & \Fx{1}[\tau_1,\cdots, \tau_s]
    \end{array}
$$

The goal of the prover $\mathcal{P}$ is to convince the verifier
$\mathcal{V}$ that $\mathcal{Q}(\vec{\tau})$ is identically zero on the
_entire domain_ $\Fq^s$.

$\mathcal{P}$ Setup
  : Computes the arithmetized `R1CS`{:.mathsf} polynomials
      $\mle{A}, \mle{B}, \mle{C} \highlight{\in} \Fx{1}[\vec{x}\highlight{;}\;\vec{y}]$
      and $\mle{w} \highlight{\in} \Fx{1}[\vec{y}]$.
  : Computes polynomial commitments $[\mle{A}]$, $[\mle{B}]$,
    $[\mle{C}]$ and $[\mle{w}]$ using a suitable _multilinear_ polynomial
    commitment scheme such as `WHIR`{:.mathsf } [^ACFY24].

$\mathcal{V}$ Setup
  : None.

</div>

### Sumcheck-1 {#subsection--spartan-full-sumcheck-1}

The goal of the first Sumcheck round is to obtain a set of claims similar to
the [failed attempt](#section--naïve-spartan-failed-attempt) of naïve
Spartan. The protocol between the prover and verifier is listed below:

<div class="details" markdown="1" id="subsection--spartan-full-sumcheck-1-exec">
`Sumcheck-1`{:.lowercap .math-accent .larger-font .bolder-font}:
`Protocol Execution`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

$\mathcal{P} \althighlight{\longrightarrow} \mathcal{V}$
  : An honest prover sends the commitments $[\mle{A}]$, $[\mle{B}]$, $[\mle{C}]$
    and $[\mle{w}]$ to the verifier.

$\mathcal{V} \althighlight{\longrightarrow} \mathcal{P}$
  : The verifier sends a uniformly random challenge
    $\highlight{\vec{r}_\tau}\highlight{\xleftarrow{\;\$\;}}\Fq^s$ to
    the prover, and expects the prover to prove the following claim
    using Sumcheck:
    $$
        0
            \highlight{=}
        \sum_{\vec{x}\in \{0,1\}^s}\mathcal{G}(\vec{x},\highlight{\vec{r}_\tau})
    $$

    <div class="details" markdown="1" style="margin-left:0px;">
     `SL-1`{: .bul .math-accent #soundness-loss-1}: This step uses Schwartz-Zippel to conclude that
     $$
      \vec{r}_\tau \xleftarrow{\$} \Fq^s\highlight{:}\; \mathcal{Q}(\vec{r}_\tau) = 0 \highlight{\implies} \forall \vec{\tau}\in\Fq^s\highlight{:}\; \mathcal{Q}(\tau) = 0
     $$
     and incurs a soundness loss of $O(\frac{1}{|\Fq|})$.
    </div>

$\mathcal{P} \althighlight{\leftleftarrows} \Sigma \althighlight{\rightrightarrows} \mathcal{V}$
  : The prover and the verifier exchange Sumcheck messages as usual.
    Let $\highlight{\vec{r}_\Sigma}$ $\highlight{\in}$ $\Fq^s$ be the random challenge
    sent by the verifier to the prover. Then, at the end of the
    Sumcheck protocol, the verifier needs to validate a claim of the
    form
    $$
        \href{#sumcheck-oracle-claim-value}{G}
        \highlight{\stackrel{?}{=}}
        \mathcal{G}(\highlight{\vec{r}_\Sigma}, \vec{r}_\tau)
    $$
    or in Sumcheck notation:
    $$
        0
            \stackrel{?}{=}
        \sum_{\vec{x} \in \{0,1\}^s} \mathcal{G}(\vec{x}, \vec{r}_\tau)
            \highlight{\stackrel{\vec{r}_\Sigma}{\implies}}
        \href{#sumcheck-oracle-claim-value}{G}
            \stackrel{?}{=}
        \mathcal{G}(\highlight{\vec{r}_\Sigma}, \vec{r}_\tau)
    $$
</div>

The verifier needs to independently evaluate
$\mathcal{G}(\vec{r}_\Sigma,\vec{r}_\tau)$ to compare it with its
locally computed claim $\href{#sumcheck-oracle-claim-value}{G}$.
Therefore, the final validation of Sumcheck-1 proceeds as follows:

<div class="details" markdown="1"
     id="subsection--spartan-full-sumcheck-1-final-validation">
`Sumcheck-1`{:.lowercap .math-accent .larger-font .bolder-font}:
`Final Validation`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

$\mathcal{P} \althighlight{\longrightarrow} \mathcal{V}$
  : To facilitate the computation of
    $\mathcal{G}(\vec{r}_\Sigma, \vec{r}_\tau)$ an honest prover
    computes
    $$
    \begin{equation}
        \begin{aligned}
        v_A &\highlight{=}
            \overline{A}(\vec{r}_\Sigma)
                \highlight{:=} \sum_{j \in [m]}
                    \mle{A}(\vec{r}_\Sigma,\vec{j})\cdot\mle{w}(\vec{j}) \\
        v_B &\highlight{=}
            \overline{B}(\vec{r}_\Sigma)
                \highlight{:=} \sum_{j \in [m]}
                    \mle{B}(\vec{r}_\Sigma,\vec{j})\cdot\mle{w}(\vec{j}) \\
        v_C &\highlight{=}
            \overline{C}(\vec{r}_\Sigma)
                \highlight{:=} \sum_{j \in [m]}
                    \mle{C}(\vec{r}_\Sigma,\vec{j})\cdot\mle{w}(\vec{j})
        \end{aligned}
    \label{sumcheck-one-uncheck-eval}
    \end{equation}
    $$
    and sends $(v_A,v_B,v_C) \highlight{\in} \Fq^3$ to the verifier.

$\V \althighlight{\longrightarrow} \odot $
  : Given $(v_A,v_B,v_C)$, the verifier can compute
    $\mathcal{G}(\vec{r}_\Sigma,\vec{r}_\tau)$ locally using the
    following relation:
    $$
        \begin{array}{rllr}
            \mathcal{G}(\vec{x},\vec{\tau})
                & \highlight{:=}
                & \widehat{f}(\vec{x})\cdot\eq(\vec{x},\vec{\tau})
                & \mbox{where}\\
            \widehat{f}(\vec{x})
                & \highlight{:=}
                & \overline{A}(\vec{x})\cdot\overline{B}(\vec{x})
                   - \overline{C}(\vec{x})
                &
        \end{array}
    $$
    Concretely, the verifier locally computes
    $$
    E = \eq(\vec{r}_\Sigma,\vec{r}_\tau)
    $$
    and validates that the prover's final round Sumcheck claim
    $\href{#sumcheck-oracle-claim-value}{G}$
    satisfies
    $$
        \href{#sumcheck-oracle-claim-value}{G}
        \stackrel{?}{=}
        (v_A\cdot v_B - v_C)\cdot E.
    $$
    <div class="details" markdown="1" style="margin-left:0px;">
    `SL-2`{: .bul .math-accent #soundness-loss-2}: Assuming the validation above succeeds, the Sumcheck rounds over
    $s$-variate polynomials of maximum individual
    degree $3$ will incur a soundness loss of
    $$
        O(s \cdot \frac{3}{\Fq}).
    $$
    </div>

The protocol continues to
[Sumcheck-2](#subsection--spartan-full-sumcheck-2-exec) ...
</div>

After performing the above validation, the prover's claim about
$(v_A,v_B,v_C)$ is still unverified. To address this, Spartan uses
batched Sumcheck to validate these claims described next.

### Sumcheck-2 {#subsection--spartan-full-sumcheck-2}

To validate the claims about $(v_A,v_B,v_C)$, a second Sumcheck
execution is performed on the following _batched_ polynomial:

$$
M_{\vec{r}_\Sigma}(\vec{y}, \highlight{\alpha}, \highlight{\beta}, \highlight{\gamma})
    \highlight{:=}
    \left[
        \highlight{\alpha}\cdot \mle{A}(\vec{r}_\Sigma, \vec{y})
        +
        \highlight{\beta}\cdot \mle{B}(\vec{r}_\Sigma, \vec{y})
        +
        \highlight{\gamma}\cdot \mle{A}(\vec{r}_\Sigma, \vec{y})
    \right]\cdot
    \althighlight{\mle{w}(\vec{y})}
    \quad
    \highlight{\in}
    \Fx{2}[\highlight{\alpha},\highlight{\beta},\highlight{\gamma};\;y_1,\cdots,y_s].
$$

The verifier expects the prover to prove the following claim:

$$
    \forall \alpha,\beta,\gamma \highlight{\in} \Fq\highlight{:}\quad
    \widehat{V}(\alpha,\beta, \gamma)
        \highlight{:=}
    \alpha\cdot v_A + \beta\cdot v_B + \gamma\cdot v_C
        \highlight{\stackrel{?}{=}}
    \sum_{\vec{y} \in \{0,1\}^s} M_{\vec{r}_\Sigma}(\vec{y}, \alpha, \beta, \gamma)
$$

Notice that $\widehat{V}(\alpha,\beta,\gamma)$ is linear, and the above
equation can only be satisfied for _all values_ of $\alpha, \beta$, and
$\gamma$, if $v_A, v_B$, and $v_C$ satisfy
\eqref{sumcheck-one-uncheck-eval}. In other words, the verifier can
rely on the Schwartz–Zippel lemma for the linear polynomial
$\widehat{V}(\alpha,\beta,\gamma)$ to validate the above claim at the
soundness loss of $\frac{3}{|\Fq|}$.

The following protocol describes the details of the rest of the protocol:

<div class="details" markdown="1" id="subsection--spartan-full-sumcheck-2-exec">
`Sumcheck-2`{:.lowercap .math-accent .larger-font .bolder-font}:
`Protocol Execution`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

$\mathcal{V} \althighlight{\longrightarrow} \mathcal{P}$
  : The verifier uniformly samples three random field elements
    $r_A, r_B, r_C \highlight{\xleftarrow{\;\$\;}} \Fq$ and sends them
    to the prover.

    The verifier _locally_ computes
    $$
        V \highlight{:=} \widehat{V}(r_A,r_B, r_C)
          \highlight{=} r_A\cdot v_A + r_B\cdot v_B + r_C\cdot v_C
    $$
    and expects the prover to prove the following claim
    using Sumcheck:
    $$
        V
        \highlight{\stackrel{?}{=}}
            \sum_{\vec{y} \in \{0,1\}^s}
                M_{\vec{r}_\Sigma}(\vec{y}, r_A,r_B, r_C).
    $$

    <div class="details" markdown="1" style="margin-left:0px;">
    `SL-3`{: .bul .math-accent #soundness-loss-3}: As mentioned before,
     this step uses Schwartz-Zippel to conclude that
     $$
      (r_A,r_B, r_C) \xleftarrow{\$} \Fq^3\highlight{:}\; \widehat{V}(r_A,r_B, r_C) = V \highlight{\implies} \widehat{V}(\alpha,\beta, \gamma) = \alpha\cdot v_A + \beta\cdot v_B + \gamma\cdot v_C
     $$
     and incurs a soundness loss of $O(\frac{3}{|\Fq|})$.
    </div>

$\mathcal{P} \althighlight{\leftleftarrows} \Sigma \althighlight{\rightrightarrows} \mathcal{V}$
  : The prover and the verifier exchange Sumcheck messages as usual.
    Let $\highlight{\vec{r}_y}$ $\highlight{\in}$ $\Fq^s$ be the random challenge
    sent by the verifier to the prover. Then, at the end of the
    Sumcheck protocol, the verifier needs to validate a claim of the
    form
    $$
        \begin{equation}
        \href{#sumcheck-oracle-claim-value}{G'}
        \highlight{\stackrel{?}{=}}
        M_{\vec{r}_\Sigma}(\highlight{\vec{r}_y}, r_A, r_B, r_C)
        \label{spartan-full-sumcheck-2-final-g-check}
        \end{equation}
    $$
    or in Sumcheck notation
    $$
        V
    \stackrel{?}{=}
        \sum_{\vec{y} \in \{0,1\}^s} M_{\vec{r}_\Sigma}(\vec{y}, r_A,r_B, r_C)
    \highlight{\stackrel{\vec{r}_y}{\implies}}
        \href{#sumcheck-oracle-claim-value}{G'}
            \stackrel{?}{=} M_{\vec{r}_\Sigma}(\highlight{\vec{r}_y}, r_A, r_B, r_C)
    $$

</div>

The verifier needs to independently evaluate
$M_{\vec{r}_\Sigma}(\vec{r}_y, r_A, r_B, r_C)$ to validate the prover's
claim. To do that, it uses the polynomial commitments it sent at the
beginning of the protocol to compute
$M_{\vec{r}_\Sigma}(\vec{r}_y,r_A,r_B,r_C)$.

### <span class="mathsf">PCS</span> Opening and Final Validation {#subsection--spartan-full-final-validation}

<div class="details claim-end" markdown="1"
     id="subsection--spartan-full-sumcheck-2-final-validation">
`Sumcheck-2`{:.lowercap .math-accent .larger-font .bolder-font}:
`Final Validation`{: .lowercap .larger-font .math-accent}
{: style="margin-bottom:0px" }
<hr style="margin-top:0px;">

$\mathcal{V} \althighlight{\longrightarrow} \mathcal{P}$
  : The verifier instructs the prover to open the commitment for
    $(\mle{w},\mle{A},\mle{B},\mle{C})$ at points
    $(\vec{x}\highlight{:=}\vec{r}_\Sigma,\vec{y}\highlight{:=}\vec{r}_y)$.

$\mathcal{P} \althighlight{\longrightarrow} \mathcal{V}$
  : The prover computes the following
    $$
    \begin{aligned}
      \widehat{v}_w &\highlight{=} \mle{w}(\vec{r}_y) \\
      \widehat{v}_A &\highlight{=} \mle{A}(\vec{r}_\Sigma, \vec{r}_y) \\
      \widehat{v}_B &\highlight{=} \mle{B}(\vec{r}_\Sigma, \vec{r}_y) \\
      \widehat{v}_C &\highlight{=} \mle{C}(\vec{r}_\Sigma, \vec{r}_y) \\
    \end{aligned}
    $$
    and sends
    $(\widehat{v}_w,\widehat{v}_A,\widehat{v}_B,\widehat{v}_C)$
    $\highlight{\in}$ $\Fq^4$ to the verifier.

$\mathcal{P} \althighlight{\leftleftarrows} \prod \althighlight{\rightrightarrows} \mathcal{V}$
  : The prover and the verifier use the `PCS`{:.mathsf} opening protocol
    to validate that $(\hat{v}_w,\hat{v}_A,\hat{v}_B,\hat{v}_C)$ is
    indeed a valid evaluation of the polynomials committed at the start
    of the protocol.

    <div class="details" markdown="1" style="margin-left:0px;">
    `SL-4`{: .bul .math-accent #soundness-loss-4}: assuming that the
    `PCS`{:.mathsf} opening proofs have a soundness loss of
    $\delta_\lambda(\nu)$ for a $\nu$-variate polynomial with security
    parameter $\lambda$, then by union bound, the four opening proofs
    above incur a soundness loss of
    $$
        3\cdot \delta_\lambda(\highlight{2}\cdot s) + \delta_\lambda(s).
    $$
    </div>

$\V \althighlight{\longrightarrow} \odot $
  : Finally, to complete the final validation in
    \eqref{spartan-full-sumcheck-2-final-g-check}, the verifier checks
    if
    $$
        \begin{array}{rll}
        G'
        &\highlight{\stackrel{?}{=}}& M_{\vec{r}_\Sigma}(\highlight{\vec{r}_y}, r_A, r_B, r_C) \\
        &\highlight{=}&
          \mle{w}(\highlight{\vec{r}_y})
          \cdot
          \left[
            r_A\cdot \mle{A}(\vec{r}_\Sigma, \highlight{\vec{r}_y})
            +
            r_B\cdot \mle{B}(\vec{r}_\Sigma, \highlight{\vec{r}_y})
            +
            r_C\cdot \mle{A}(\vec{r}_\Sigma, \highlight{\vec{r}_y})
          \right]\\
        &\highlight{=}&
          \hat{v}_w\cdot \left[ r_A\cdot \hat{v}_A + r_B\cdot\hat{v}_B + r_C\cdot \hat{v}_C\right]
        \end{array}
    $$
    and returns `true`{:.lowercap} if the values match and
    `false`{:.lowercap} otherwise.

    <div class="details" markdown="1" style="margin-left:0px;">
    `SL-5`{: .bul .math-accent #soundness-loss-5}: This step incurs
    the usual Sumcheck soundness loss of
    $O(s\cdot \frac{3}{|\Fq|})$.
    </div>
</div>

The following figure summarizes the protocol pictorially:

<figure id="figure--spartan-full" >
    <img id="image--spartan-full" src="/Diagrams/2025-09-13/final/Spartan.svg" style="margin-left:auto; margin-right:auto"/>
    <figurecaption id="figurecaption--spartan-full">
    Full Spartan
    </figurecaption>
</figure>


### Soundness of Full Spartan {#subsection--soundness}

The soundness losses during the different steps of the protocol are described
in [SL-1](#soundness-loss-1), [SL-2](#soundness-loss-2),
[SL-3](#soundness-loss-3), [SL-4](#soundness-loss-4) and
[SL-5](#soundness-loss-5). Using the union bound, this leads to a total
soundness loss of

$$
O\left(\frac{s}{|\Fq|} \right )
+ 3\cdot \delta_\lambda(2\cdot s)
+ \delta_\lambda(s)
$$

and a constraint on the field size (for security parameter $\lambda$) of

$$
|\Fq|
\highlight{>}
\Omega
    \left(
        \max
            \left\{
                s\cdot 2^\lambda,\;
                \frac{1}
                  {3\cdot\delta_\lambda(2\cdot s) + \delta_\lambda(s)}
            \right\}
    \right)
$$

Note that the polynomial commitments for $\mle{A}, \mle{B}, \mle{C}$ are
defined over $2s$-variate multilinear polynomials. Even though the two
Sumcheck executions always run over an $s$-variate polynomial, the scheme described above still requires $2s$-variate PCS. This is addressed
using memory checking arguments in Spark, which is a topic for another
post.


[^LFKN92]: **C. Lund**, **L. Fortnow**, **H. Karloff** and **N. Nisan**,
    "Algebraic methods for interactive proof systems," in Journal of the
    ACM (JACM), Volume 39, Issue 4, Pages 859 - 868. Available online
    [<span class="pdf-icon"
    />](https://dl.acm.org/doi/epdf/10.1145/146585.146605){:
    target="_blank" }

[^S19]: **S. Setty**, "Spartan: Efficient and general-purpose zkSNARKs
    without trusted setup," Crypto 2020, August 17–21, 2020. Available
    online: [<span
    class="pdf-icon"/>](https://eprint.iacr.org/2019/550.pdf){:
    target="_blank" }

[^Fs24]: **M. Frigo** and **a. shelat**, "Anonymous Credentials from
    ECDSA." Pre-print available online: [ePrint 2024/2010 <span
    class="pdf-icon"/>](https://eprint.iacr.org/2024/2010.pdf){:
    target="_blank" }

[^ACFY24]: **G. Arnon**, **A. Chiesa**, **G. Fenzi**, and **E. Yogev**,
    "🌪️ WHIR: Reed–Solomon Proximity Testing with Super-Fast
    Verification," in Eurocrypt 2025, May 4–8, 2025, Available online:
    [ePrint 2024/1586 <span
    class="pdf-icon"/>](https://eprint.iacr.org/2024/1586.pdf){:
    target="_blank" }

[^BCS16]: **E. Ben-Sasson**, **A. Chiesa**, and **N. Spooner**,
    "Interactive Oracle Proofs," in Theory of Cryptography (TCC 2016),
    21 October 2016, pp 31–60. Available online: [ePrint 2016/116 <span
    class="pdf-icon"/>](https://eprint.iacr.org/2016/116.pdf){:
    target="_blank" }

[^BCIOP13]: **N. Bitansky**, **A. Chiesa**, **Y. Ishai**, **Rafail
    Ostrovsky**, and **Omer Paneth**, "Succinct non-interactive
    arguments via linear interactive proofs," In TCC, pages 315–333,
    2013. Available online: [ePrint 2012/718 <span
    class="pdf-icon"/>](https://eprint.iacr.org/2012/718.pdf){:
    target="_blank" }