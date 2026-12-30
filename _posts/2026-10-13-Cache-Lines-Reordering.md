---
layout: post
title: Reordering the Loops
date: 2026-10-13
description: About counting cache lines in matrix multiplication after reordering the triple loop to i-k-j
categories: notes
tags: [algorithm, cache-lines]
thumbnail: assets/img/posts/2026-10-13-loop-orders.png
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

## Where We Left Off

This is the second of three posts on counting cache lines in matrix multiplication.
[Part 1]({% post_url 2026-09-17-Cache-Lines-in-Matrix-Multiplication %}) set up the cache line budget and analyzed the
naive `i-j-k` loop. To recap the notation, $A$ is $M \times K$, $B$ is $K \times N$, $C$ is $M \times N$,
$c$ is the number of elements in a cache line, and $Q$ is the number of lines the cache holds. This post
keeps the same arithmetic and changes only the order in which the loops visit the matrices.

## Reordering the Loops

The naive triple loop visits the matrices in the order `i`, then `j`, then `k`. The index `i` chooses
a row of $A$ and $C$, the index `j` chooses a column of $B$ and $C$, and the index `k` is the shared
position we use to multiply a row of $A$ by a column of $B$. For one fixed pair $(i,j)$, the inner `k`
loop computes one output number:

$$
C[i][j] = \sum_{k=0}^{K-1} A[i][k] \cdot B[k][j].
$$

Now let's change the order of the visits, without changing any arithmetic. Move `k` out of the inner
loop and put `j` there instead:

```c
for (int i = 0; i < M; i += 1) {
  for (int j = 0; j < N; j += 1) {
    C[i * N + j] = 0.0f; // C[i][j] = 0
  }
  for (int k = 0; k < K; k += 1) {
    float a = A[i * K + k]; // A[i][k]
    for (int j = 0; j < N; j += 1) {
      C[i * N + j] += a * B[k * N + j]; // C[i][j] += a * B[k][j]
    }
  }
}
```

The first small loop fills row $i$ of $C$ with zeros. Then, for a fixed row $i$, the two remaining
loops do the following. Pick one number `a` from row $i$ of $A$. Use it to update **every** entry in
row $i$ of $C$: multiply `a` by each number along row $k$ of $B$, and add the product into the matching
$C[i][j]$. Repeat this for $k=0,1,\ldots,K-1$. By the end, every box $C[i][j]$ has received its $K$
terms and holds the complete sum.

Both versions perform exactly the same $N K$ multiplications for row $i$. In the naive version we
finish one output box before moving to the next one. In the reordered version we handle one row of $B$
at a time and add a little bit into every box in row $i$ of $C$. Addition can be grouped in any order,
so the final answer is the same. The only extra requirement is that $C$ starts at zero, because the
reordered loop adds into existing values instead of overwriting them.

### Why the new inner loop is cache-friendly

In row-major storage, a matrix is laid out as one contiguous sequence of numbers. Neighboring columns
in a row sit next to each other in memory. Neighboring rows in a column do not: in $B$, successive
rows of the same column are $N$ elements apart, and in $A$ they are $K$ elements apart, because the
rest of each row lies between them. A cache line holds a contiguous block of $c$ elements, and memory
transfers a whole line at a time. When the processor first accesses one element of a line, the full
line enters the cache, so the other $c-1$ elements in it are available without another memory
transfer. If the loop uses those elements soon, the remaining accesses hit in the cache. If the loop
jumps to a different row or column before using them, the rest of the line is wasted and another line
must be transferred. This is why the order of the inner loop matters.

In the reordered `i-k-j` loop, the innermost `j` changes by one each step. The accesses `B[k][j]` and
`C[i][j]` therefore walk along a row with stride 1. One line of $B$ supplies $c$ consecutive
inner-loop steps, and one line of $C$ receives $c$ consecutive updates. Meanwhile `a` stays in a
register, a small storage location inside the processor, and is used $N$ times before we move on to
the next $k$. Every element fetched in a line is used before the loop moves to another row.

The naive loop behaves very differently. Its innermost index is `k`, so `B[k][j]` jumps down a column:
from `B[k][j]` to `B[k+1][j]` the address increases by $N$, not by 1. Each `k` step lands in a
different cache line, and the remaining elements of that line belong to other columns that the loop
will not reach until much later. Those elements leave the cache without being used.

### Counting the lines

Let's count the line transfers for the `i-k-j` loop one matrix at a time. The key question for each
matrix is: how many times does this loop order force us to fetch the same line again?

- **$A$**: for each row $i$, the loop reads `A[i][k]` once for every $k$, in order along the row. That
  is $K$ numbers, or $K/c$ lines, per row of $A$. The $M$ rows therefore cost $M K/c$ line loads in
  total. The scalar `a` is reused across all $N$ values of $j$, so `A[i][k]` is not fetched again
  inside the `j` loop.
- **$B$**: for a fixed element $A[i][k]$ (fixed $i$ and $k$), the inner `j` loop walks along the whole
  row $k$ of $B$. That row has $N$ numbers, or $N/c$ lines. For one row of $A$ we do this for all $K$
  rows of $B$, and then the next row of $A$ starts the same sweep again. The total is
  $M \cdot K \cdot (N/c) = MNK/c$ line loads. $B$ is still reloaded for every row $i$ of $A$, because
  keeping all of $B$ around would require $KN/c$ lines, far too many for the cache.
- **$C$**: row $i$ of $C$ has $N/c$ lines. The loop touches this same row for every $k$, so each C
  line is updated $K$ times, but it stays in the cache during those updates. It moves into the cache
  once and back out once, giving $MN/c$ lines in and $MN/c$ lines out over all $M$ rows, or $2MN/c$
  transfers in total. All of these lines sit in cache, and none of the intermediate `+=` updates goes
  to memory.

The working set during the inner loop is now small. We need to keep the current row of $B$ ($N/c$
lines) and the current row of $C$ ($N/c$ lines) while we walk along them, plus the scalar `a` in a
register. That is about $2N/c$ lines, plus one extra line for the current line of $A$. For $n=1024$ and
$c=16$, one row is $64$ lines, so the two rows need $128$ lines, or $8$ KiB. A $32$ KiB L1 cache holds
$512$ lines and can keep both rows comfortably. The current row of $A$ is simply streamed from start
to end once for each $i$.

The line count is

$$
T_{\text{ikj}} = \frac{MNK}{c} + \frac{MK}{c} + \frac{2MN}{c}
\qquad (Q \ge 2N/c+1).
$$

This is the same line-count formula as the naive loop when its column working set fits. The
improvement in the example is entirely in the working set: `i-k-j` reaches $4.01$ GiB at L1 instead of
$68.1$ GiB. The naive loop needs a much larger cache to reach the same count, because its B strip and
A row together are much larger than the two rows needed here. The wall is now visible. Every line of
$B$ contains $c$ numbers, and each number is multiplied by one scalar `a` before the loop moves on. A
line of $B$ is therefore used for only $c$ MACs before $B$ is reloaded for the next row of $A$. To get past $MNK/c$,
a row of $B$ has to be reused for several values of $i$ while it is still in cache, and that means
blocking both $i$ and $j$.

If $Q < 2N/c+1$, the two rows do not both fit alongside the current line of $A$. The cache then keeps
only part of the working set, and the exact line count depends on which line is evicted next. I do not
analyze that range here.

### What happens with the other loop orders

There are six ways to arrange the three loops. Here an order such as `i-j-k` is written from outermost
loop to innermost loop. The innermost index changes on every inner step, so it decides whether the
inner loop walks along a row or jumps down a column.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-10-13-loop-orders.png"
    caption="Six subplots, one for each loop order, grouped by inner index. Green arrows show contiguous accesses that reuse a cache line; red arrows show strided accesses that need a new line at each inner step. The box at the bottom of each subplot shows what the outer loop reloads."
    class="img-fluid rounded z-depth-1"
%}

The figure already carries the per-order details. The one case worth flagging is `k-i-j`: with `k`
outermost, every pass reloads and writes back all of $C$, doubling the leading term to $2MNK/c$.
Inner `i` has no contiguous stream at all, which is why `i-k-j` is the usual starting point for a
blocked kernel.

These counts assume only each order's working set fits in cache, not all three matrices. If all of
$A$, $B$, and $C$ fit, every order pays only the compulsory lower bound $T_{\min}$.

## Next in the Series

[Part 3: Blocking the Loops]({% post_url 2026-10-30-Cache-Lines-Blocking %}) adds one level of cache
blocking so that a tile of $C$ stays in cache while reused strips of $A$ and $B$ stream through it.
