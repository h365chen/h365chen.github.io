---
layout: post
title: Counting Cache Lines in Matrix Multiplication
date: 2026-09-17
description: About counting cache lines in matrix multiplication, starting with the cache line budget and the naive triple loop
categories: notes
tags: [algorithm, cache-lines]
thumbnail: assets/img/posts/2026-09-17-row-major.png
giscus_comments: true
related_posts: false
pretty_table: false
citation: false
toc:
  sidebar: left
_styles: |
  p.aside {
    font-size: 0.875em;
    font-style: italic;
  }
  table {
    margin-bottom: 2rem;
    font-size: 0.9em;
  }
  @media (max-width: 768px) {
    table {
      display: block;
      overflow-x: auto;
    }
  }
---

## Introduction

Matrix multiplication is a good place to see what a memory hierarchy does to an algorithm. For an
$M \times K$ matrix times a $K \times N$ matrix, there are $MNK$ multiply-accumulate operations (MACs),
or $2MNK$ floating point operations (FLOPs), and only three matrices to read and write. The arithmetic
is the same in every version below. What changes is where the operands live between steps.

This is the first of three posts that count how many cache lines each version moves. This post sets
up the cache line budget and analyzes the textbook triple loop, `i-j-k`.
[Part 2]({% post_url 2026-10-13-Cache-Lines-Reordering %}) reorders the loops to `i-k-j`
and [Part 3]({% post_url 2026-10-30-Cache-Lines-Blocking %}) adds one level of cache blocking. At each
step I keep the cache capacity as an explicit parameter.

The first two steps already show how the same arithmetic can move very different amounts of data:

| Implementation    | Dominant line traffic                               | Reuse mechanism                |
| :---------------- | :-------------------------------------------------- | :----------------------------- |
| Naive `i-j-k`     | $MNK/c$ (or $MNK$ if the column sweep does not fit) | Scalar `C[i][j]` in a register |
| Reordered `i-k-j` | $MNK/c$                                             | Register scalar plus rows      |

Here $c$ is the number of elements in a cache line. The rest of this post derives the first row,
Part 2 derives the second, and Part 3 adds blocking.

## A Cache Line Budget

Let's fix the numbers first. I will use row-major storage and 32-bit floats, so each element takes
$b=4$ bytes. A cache line is $L=64$ bytes, which gives $c=L/b=16$ elements per line. The running example
is $M=N=K=1024$. Each matrix is then $4$ MiB, or $65{,}536$ cache lines, and the product has
$1024^3 = 1{,}073{,}741{,}824$ MACs, or $2{,}147{,}483{,}648$ FLOPs.

Row-major storage lays a matrix out one row after another; column-major storage lays it out one
column after another. The figure below shows a 4×4 matrix on the left and both flat orders in memory
on the right, with color marking the same row throughout:

{%
    include figure.liquid
    loading="eager"
    path="assets/img/posts/2026-09-17-row-major.png"
    caption="A 4×4 matrix in row-major and column-major order: row-major stores rows one after another in memory, while column-major stores columns one after another"
    class="img-fluid rounded z-depth-1"
%}

In row-major storage, for a matrix $X$ with $W$ columns, $X[i][j]$ sits at element offset $iW+j$, so a
step along a row is contiguous in memory while a step down a column is $W$ elements. Column-major
storage swaps the roles: a step down a column is contiguous and a step along a row is $W$ elements.
This post uses row-major storage throughout. For $B$ the row length is $N$; for $A$ it is $K$. That
distinction is what makes `B[k][j]` in the naive loop below jump by a whole row on every $k$ step. The
rest of the post focuses on the large-matrix case, where $c$ is much smaller than the matrix width, so
a cache line lies inside a single row. Small matrices, where a row can be shorter than a line, are
mentioned at the end.

Unless I say otherwise, I will assume that rows start on cache-line boundaries, that $M,N,K$ and all
block sizes are multiples of $c$, and that the cache holds $Q$ lines, or $S=QL$ bytes. The cache is
cold and uses LRU replacement. I will ignore TLBs, hardware prefetchers, associativity, vector width,
thread scheduling, and OS noise. They change constants, and sometimes an extra term, but the line
counts below are the first-order picture.

A block of $B_m \times B_k$ elements occupies $B_mB_k/c$ lines when its rows are aligned. The
contiguous matrices $A$, $B$, and $C$ occupy $MK/c$, $KN/c$, and $MN/c$ lines. I will write $T$ for
line transfers and count $A$, $B$, and $C$ in those units throughout.

### The Lower Bound

With an effectively infinite cache, every element of $A$ and $B$ is read once, and every element of
$C$ is written once. The compulsory traffic is therefore

$$
T_{\min} = \frac{MK}{c} + \frac{KN}{c} + \frac{2MN}{c}
= \frac{MK+KN+2MN}{c}.
$$

_The factor $2$ in $2MN/c$ is because each line of $C$ is transferred twice: once to bring it into the cache before it is written, and once to write the finished line back out._
{: .aside }

For $n=1024$, this is $4 \times 65{,}536 = 262{,}144$ lines, or $16$ MiB, and the arithmetic intensity
is $2{,}147{,}483{,}648 / (16 \times 2^{20}) = 128$ FLOPs/byte. Every version below is measured against
this bound.

## The Naive Triple Loop

Let's start with the loop that follows the definition directly:

```c
for (int i = 0; i < M; i += 1) {
  for (int j = 0; j < N; j += 1) {
    float acc = 0.0f;
    for (int k = 0; k < K; k += 1) {
      acc += A[i * K + k] * B[k * N + j]; // A[i][k] * B[k][j]
    }
    C[i * N + j] = acc; // C[i][j]
  }
}
```

The three memory streams behave very differently. `A[i][k]` walks a row with stride 1, so one line
serves $c$ consecutive values of $k$. `B[k][j]` walks a column with stride $N$: consecutive values
of $k$ are $N/c$ lines apart, so every $k$ step touches a different line. A line of $B$ does hold $c$
adjacent columns of one row, `B[k][j]` through `B[k][j+c-1]`, but those columns are useful only if
those $K$ lines survive until the next value of $j$. Finally, `C[i][j]` is a scalar accumulator. It
never leaves a register during the inner loop, so each line of $C$ moves in once and out once,
independent of $K$.

The count depends on whether the cache can hold the column working set.

### When the column fits

Suppose $Q$ is large enough to hold one $c$-column strip of $B$ ($K$ lines), the current row of $A$
($K/c$ lines), and the current line of $C$:

$$
Q \ge K + \frac{K}{c} + 1.
$$

{%
    include figure.liquid
    loading="eager"
    path="assets/img/posts/2026-09-17-column-working-set.png"
    caption="The working set for one c-column strip of B: K lines for the strip, K/c lines for the current row of A, and 1 line for C. All three pieces have to fit in the cache at the same time"
    class="img-fluid rounded z-depth-1"
%}

Why those three sizes? For a fixed $i$, the inner $k$ loop sweeps all $K$ elements of one row of $A$,
so it touches $K/c$ lines. The next value of $j$ repeats that sweep, and if all $K/c$ lines stay
resident, each $A$ line is reused across the $c$ columns of the current $B$ strip, and across all $N$
columns over the full $j$ loop. The $B$ strip is different: its $K$ lines serve $c$ consecutive values
of $j$, and after those columns are finished that strip is not needed again for this $i$. The next
strip can replace it. The cache therefore needs only the current $B$ strip, not all $KN/c$ lines of
$B$.

{%
    include figure.liquid
    loading="eager"
    path="assets/img/posts/2026-09-17-working-set-blocks.png"
    caption="The working set highlighted inside the full A, B, and C matrices: one row of A (K/c lines), one c-column strip of B (K lines), and one current line of C. The arrows show one inner loop step reading A[i][k] and B[k][j] to update C[i][j]"
    class="img-fluid rounded z-depth-1"
%}

For $n=1024$ and $c=16$, the working set is about $1024+64+1=1089$ lines, or $68$ KiB. A $32$ KiB L1
does not hold it, but a $256$ KiB L2 does. One row of $A$ is $64$ lines, or $4$ KiB; one $B$ strip is
$1024$ lines, or $64$ KiB; and all of $B$ would be $65{,}536$ lines, or $4$ MiB.

In this regime, the row of $A$ is fetched once per $i$ and reused across all $N$ values of $j$,
which costs $M(K/c)=MK/c$ line loads. For $B$, there are $N/c$ column strips per row of $A$, and
each strip brings $K$ lines, so the total is $M(N/c)K=MNK/c$ line loads. The matrix $C$ costs $MN/c$
lines in and $MN/c$ lines out. Adding the three terms gives

$$
T_{\text{ijk}} = \frac{MNK}{c} + \frac{MK}{c} + \frac{2MN}{c}
\qquad (Q \ge K + K/c + 1).
$$

For $n=1024$, this is $4$ GiB $+ 4$ MiB $+ 8$ MiB $= 4108$ MiB, or $0.498$ FLOPs/byte. The $B$ term
dominates. One cache line of $B$ supports only $c$ MACs, because each row of $A$ forces the whole of
$B$ to be read again from the next level.

### When the column does not fit

If $Q < K$, the cache cannot hold the $K$-line column strip. The inner loop visits lines
$0,1,\ldots,K-1$, and the next value of $j$ visits the same lines again. With LRU replacement, a cyclic
traversal longer than the cache misses on every reference. The cache is shared: while the $k$ loop
streams all $K$ lines of the $B$ strip, it keeps no space reserved for $A$ or $C$, so all three
operands lose their reuse across consecutive values of $j$. Now every access to `B[k][j]` misses,
which is $MNK$ line loads or $64$ GiB in the example. The row of $A$ is evicted between values of $j$
(i.e. from $j=0$ to $j=1$, and so on) even when its $K/c$ lines fit alone, so $A$ contributes
$MNK/c$ line loads (one $K/c$-line for each of the $M$ rows and $N$ values of $j$:
$M \cdot N \cdot K/c = MNK/c$), or another $4$ GiB. Each store to a line of $C$ is separated by a full
sweep of $K$ lines of $B$, so the line of $C$ does not survive either; every store misses, and
write-allocate makes $C$ cost about $2MN$ line transfers, or $128$ MiB. The total is about $68.1$ GiB,
or $0.03$ FLOPs/byte, roughly $17$ times worse
than the previous regime.

This regime also covers $Q < K/c$, where not even one row of $A$ fits by itself. No separate count is
needed. Once $Q < K$, a sweep of the $K$ lines of $B$ evicts the whole cache once per $j$, so the row of
$A$ loses its reuse across $j$ whether or not its $K/c$ lines would fit on their own. Inside one $j$,
though, a line of $A$ is still reused across its $c$ consecutive values of $k$: between two such uses
the loop touches only one new line of $B$, so the line of $A$ survives as long as $Q \ge 2$. Each pair
$(i,j)$ therefore loads the row of $A$ once, which is $K/c$ lines, and the total over all $M$ rows and
$N$ columns is $MN(K/c)=MNK/c$ in both sub-cases. A degenerate $Q=1$ cache, which cannot hold two lines
at once, does not normally occur.

The range $K \le Q < K + K/c + 1$ is an intermediate case. The $B$ strip alone fits, but the $B$ strip,
the row of $A$, and the line of $C$ do not fit together, so only part of the working set survives. The
exact line count then depends on which line is evicted and what is accessed next, so I do not derive a
formula for it here.

In the $n=1024$ example, $K=1024$ lines is $64$ KiB, so this is what happens inside a $32$ KiB L1.
The L1 holds $Q=512$ lines: more than the $K/c=64$ lines needed for one row of $A$ (about $4$ KiB),
but less than the $K=1024$ lines needed for the $B$ strip. The row of $A$ fits by itself, but each
sweep of the $B$ strip evicts it before the next $j$ needs it again, so it still misses once per $j$.
That threshold is the first reminder that the line count depends on the cache capacity, not just on
the loop nest.

A step-by-step LRU walkthrough for a toy cache is in the appendix.

## Next in the Series

[Part 2: Reordering the Loops]({% post_url 2026-10-13-Cache-Lines-Reordering %}) moves the
inner loop from `k` to `j` and explains why the new access pattern uses each cache line fully.
[Part 3: Blocking the Loops]({% post_url 2026-10-30-Cache-Lines-Blocking %}) adds one level of cache
blocking so that a tile of $C$ stays in cache while reused strips of $A$ and $B$ stream through it.

## Appendix: LRU Walkthrough

This appendix traces the replacement step by step with a toy cache: $Q=6$ slots, $K=8$, and $c=4$.
Take $N=c=4$, so each row of $C$ is a single cache line and $j$ runs from $0$ to $3$, and take two rows
$i=0,1$. Keep the same naive loop order and let the cache start empty at $i=0, j=0$. Row 0 of $A$ has
two cache lines, `A0` (line #1) and `A1` (line #2); row 1 has `A2` and `A3`. The current $B$ strip has
$K=8$ lines, `B0` to `B7`, shared by both rows. The current line of $C$ is `C0` for row 0 and `C1` for
row 1. From that empty state at $i=0, j=0$, the code reads `A0` then `B0` at $k=0$, hits `A0` and reads
`B1` at $k=1$, and so on. The line `C0` enters only at the store after the $k$ loop. `A0` enters first,
`C0` enters last, and the $11$ distinct lines do not fit in $6$ slots. Because the $K=8$ lines of the
$B$ strip exceed $Q=6$, a sweep over $k$ cycles through more lines than the cache holds: by the time
the next $j$ reads `B0` again, `B0` has been evicted. Every read of any element of $B$ is therefore a
cache miss. In the figures below, the slots are kept in LRU order: `LRU 1` on the left is evicted next,
and the rightmost filled slot is the latest used line.

The accumulator `acc` is a scalar local variable, not a matrix cache line. It stays in a register
during the $k$ loop, so it does not take one of the six slots; only $A$, $B$, and the matrix line of
$C$ compete for the cache. The line of $C$ is touched at the store after the loop.

{%
    include figure.liquid
    loading="eager"
    path="assets/img/posts/2026-09-17-lru-row-01.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-02.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-03.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-04.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-05.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-06.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-07.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-08.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-09.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-10.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-11.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-12.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-13.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-14.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-15.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-16.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-17.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-18.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-19.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-20.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-21.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-22.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-23.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-24.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-25.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-26.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-27.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-28.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-29.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-30.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-31.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-32.png"
    class="img-fluid rounded z-depth-1"
%}

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-09-17-lru-row-33.png"
    class="img-fluid rounded z-depth-1"
%}
