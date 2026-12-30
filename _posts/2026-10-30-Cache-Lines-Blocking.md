---
layout: post
title: Blocking the Loops
date: 2026-10-30
description: About counting cache lines in matrix multiplication after adding one level of cache blocking
categories: notes
tags: [algorithm, cache-lines]
thumbnail: assets/img/posts/2026-10-30-blocked-tile-strips.png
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

This is the third and final post on counting cache lines in matrix multiplication.
[Part 1]({% post_url 2026-09-17-Cache-Lines-in-Matrix-Multiplication %}) set up the cache line budget
and analyzed the naive `i-j-k` loop, and
[Part 2]({% post_url 2026-10-13-Cache-Lines-Reordering %}) reordered the loops to `i-k-j`.
This post adds one level of cache blocking so that reused strips of $A$ and $B$ stay in the cache
while a tile of $C$ is completed.

## One Level of Blocking

The next step is to control the working set explicitly, so reused data stays in the cache instead of
relying on the loop order alone. To do this, I process a $B_m \times B_n$ tile of $C$ to completion
while streaming the $K$ dimension in chunks of $B_k$: the tile and chunk sizes set how much of $A$,
$B$, and $C$ must be live at once.

```c
// ii and jj select one C tile: ii is its first row, jj its first column.
// They stay outside kk, so the tile is zeroed once and finished in place.
for (int ii = 0; ii < M; ii += Bm) {
  for (int jj = 0; jj < N; jj += Bn) {
    /* zero the C tile once */
    for (int i = ii; i < ii + Bm; i += 1) {
      for (int j = jj; j < jj + Bn; j += 1) {
        C[i * N + j] = 0.0f; // C[i][j] = 0
      }
    }
    // kk is inside ii, jj: stream k in chunks while this C tile stays in cache.
    for (int kk = 0; kk < K; kk += Bk) {
      for (int i = ii; i < ii + Bm; i += 1) {
        for (int k = kk; k < kk + Bk; k += 1) {
          float a = A[i * K + k]; // A[i][k]
          for (int j = jj; j < jj + Bn; j += 1) {
            C[i * N + j] += a * B[k * N + j]; // C[i][j] += a * B[k][j]
          }
        }
      }
    }
  }
}
```

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-10-30-blocked-tile-strips.png"
    caption="One level of blocking. Each (ii, jj) pair owns a B<sub>m</sub> × B<sub>n</sub> tile of C. Finishing that tile walks the full K dimension of the matching B<sub>m</sub> × K strip of A and K × B<sub>n</sub> strip of B. The strips are read chunk by chunk; they are not held in cache at once."
    class="img-fluid rounded z-depth-1"
%}

The three panels show the same picture for each matrix. The highlighted tiles and strips are all the
data the current tile needs; everything outside them waits for another `(ii, jj)` iteration. The
working set is smaller still: at any moment only the current chunk of each strip and the $C$ tile
need to be live.

### The working set

During each `kk` chunk, three blocks are live at once: the $C$ tile ($B_mB_n/c$ lines), the $A$ block
($B_mB_k/c$ lines), and the $B$ block ($B_kB_n/c$ lines). They have to fit in the cache that holds this
level's tile:

$$
\frac{B_mB_k + B_kB_n + B_mB_n}{c} \le Q.
$$

The `kk` loop sits inside the `ii,jj` loop so that the same $C$ tile stays live across all $K/B_k$
chunks. That placement matters. Each chunk replaces the $A$ and $B$ blocks, while the $C$ tile stays
in place and accumulates the sum. If `kk` were outermost, the $C$ tile would be loaded and stored
$K/B_k$ times, giving $2MN/c \cdot K/B_k$ transfers for $C$, which usually overwhelms the savings on
$A$ and $B$.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-10-30-kk-outermost.png"
    caption="Flow of the C update line, assuming all of C does not fit in cache. Each grid shows C split into 2 × 2 tiles of 2 × 2 elements. Left: with kk inside ii, jj, one C tile stays in cache across all chunks and is loaded and stored once. Right: if kk were outermost, each kk pass sweeps all of C, as the red sweep arrows show, so the highlighted line misses and reloads every tile K/B<sub>k</sub> times."
    class="img-fluid rounded z-depth-1"
%}

To see where the reload happens in the code, put `kk` around the tile loops and leave the
inner loops unchanged. The zeroing pass runs once before this loop:

```c
/* zero all of C once */
for (int kk = 0; kk < K; kk += Bk) { // one pass over all C tiles
  for (int ii = 0; ii < M; ii += Bm) {
    for (int jj = 0; jj < N; jj += Bn) {
      for (int i = ii; i < ii + Bm; i += 1) {
        for (int k = kk; k < kk + Bk; k += 1) {
          float a = A[i * K + k]; // A[i][k]
          for (int j = jj; j < jj + Bn; j += 1) {
            // The C line needed here was evicted while the earlier ii, jj
            // iterations swept the rest of C, so this access reloads it.
            C[i * N + j] += a * B[k * N + j]; // C[i][j] += a * B[k][j]
          }
        }
      }
    }
  }
}
```

The reload happens at `C[i * N + j] += a * B[k * N + j]`. On the first `kk` pass, that line
loads each C tile when it reaches it. As the `ii, jj` loops continue, they touch every other tile,
and because all of C does not fit in the cache, the earlier tile is evicted and written back. When
the next `kk` pass returns to that tile, the same line misses and reloads it. Repeating this for all
$K/B_k$ passes gives $2MN/c \cdot K/B_k$ transfers for C.

### The line count

This count is for the `ii-jj-kk` loop order (outermost to innermost among the tile and chunk
loops): `ii` and `jj` fix one C tile, and `kk` inside them streams all $K/B_k$ chunks before the
loops move to the next tile.

For one output tile $(ii,jj)$, the tile loop runs all $K/B_k$ chunks, so it reads a $B_m \times K$
strip of $A$ across them, which is $B_mK/c$ lines, and a $K \times B_n$ strip of $B$, which is
$KB_n/c$ lines. It loads the $C$ tile
once and writes it back once, for $2B_mB_n/c$ lines. There are $(M/B_m)(N/B_n)$ output tiles.
The next figure shows the count for each matrix; the totals follow.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2026-10-30-blocked-line-count.png"
    caption="Counting the line traffic tile by tile. The A strip is re-read once for every tile column, and the B strip is re-read once for every tile row. Each C tile is loaded and stored only once."
    class="img-fluid rounded z-depth-1"
%}

$$
\begin{aligned}
L_A &= \frac{M}{B_m}\frac{N}{B_n}\frac{B_mK}{c} = \frac{MNK}{cB_n},\\
L_B &= \frac{M}{B_m}\frac{N}{B_n}\frac{KB_n}{c} = \frac{MNK}{cB_m},\\
L_C &= \frac{M}{B_m}\frac{N}{B_n}\frac{B_mB_n}{c} = \frac{MN}{c},\\
S_C &= \frac{M}{B_m}\frac{N}{B_n}\frac{B_mB_n}{c} = \frac{MN}{c}.
\end{aligned}
$$

Here $L_A$ and $L_B$ are the total cache lines loaded from $A$ and $B$, while $L_C$ and $S_C$ are
the lines loaded from and stored to $C$.

The total is

$$
\begin{aligned}
L_{\text{tiled}}
&= L_A + L_B + L_C + S_C \\
&= \frac{MNK}{c}\left(\frac{1}{B_m}+\frac{1}{B_n}\right) + \frac{2MN}{c}.
\end{aligned}
$$

Each element of $A$ is now reused across $B_n$ columns of $C$, and each element of $B$ across $B_m$
rows of $C$. In the symmetric case $B_m=B_n=B_t$, where $B_t$ is the tile side length, the leading
term becomes $\frac{MNK/c}{B_t/2}$. Compared with the unblocked loop's leading term $MNK/c$, this is a
reduction by roughly a factor of $B_t/2$: the unblocked loop pays $MNK/c$ for the matrix $B$ alone,
while a tile pays $MNK/(cB_t)$ for each of $A$ and $B$.

Arithmetic intensity is FLOPs divided by bytes moved between memory and the processor: here $2MNK$
FLOPs over $\ell \cdot L_{\text{tiled}}$ bytes, where $\ell$ is the line size in bytes. Ignoring the
$2MN/c$ traffic term for $C$, it becomes

$$
\begin{aligned}
\frac{2MNK}{\ell \cdot L_{\text{tiled}}}
&\approx \frac{2}{b\left(1/B_m + 1/B_n\right)} \\
&= \frac{2B_mB_n}{b(B_m+B_n)}.
\end{aligned}
$$

The $C$ term is small when $K$ is much larger than the tile dimensions. Its ratio to the $A$ and $B$
terms is

$$
\begin{aligned}
\frac{2MN/c}{(MNK/c)(1/B_m+1/B_n)}
&= \frac{2B_mB_n}{K(B_m+B_n)} \\
&= \frac{B_t}{K}
\qquad (B_m=B_n=B_t).
\end{aligned}
$$

For a $64 \times 64$ tile with $K=1024$, the $C$ term is
$1/16 \approx 6\%$ of the $A$ and $B$ traffic, so dropping it changes the estimate only slightly.

For $B_m=B_n=B_t$ and fp32, this is $B_t/b = B_t/4$ FLOPs/byte. A $64 \times 64$ tile gives about
$16$ FLOPs/byte.

Compare this with the unblocked `i-k-j` loop, whose working set fits when $Q \ge 2N/c+1$. Its
traffic is $T_{\text{ikj}} = MNK/c + MK/c + 2MN/c$, the same count as the naive loop in
[Part 1]({% post_url 2026-09-17-Cache-Lines-in-Matrix-Multiplication %}#when-the-column-fits)
when the $K$-line column strip fits. For $M=N=K=1024$ that is about $4108$ MiB of traffic, or about $0.5$
FLOPs/byte. A $64 \times 64$ tile gives about $15.1$ FLOPs/byte once $C$ is included, roughly
$30\times$ higher.

### A concrete L1 tile

Let's take a $32$ KiB L1, so $Q=512$ lines and $c=16$. Choose $B_m=B_n=64$ and $B_k=16$. The working
set is

$$
\begin{aligned}
\frac{B_mB_k + B_kB_n + B_mB_n}{c}
&= \frac{64\cdot 16 + 16\cdot 64 + 64\cdot 64}{16} \\
&= \frac{1024+1024+4096}{16} \\
&= 384 \text{ lines} = 24 \text{ KiB},
\end{aligned}
$$

which leaves room in the $32$ KiB cache. Two conditions pick the tile dimensions.

**Condition 1 (alignment).** $B_k$ must be a multiple of $c$, so each row segment of the tile
occupies a whole number of cache lines; the smallest such $B_k$ is $c$ itself.

**Condition 2 (capacity).** For a symmetric tile with $B_m=B_n=B$ and $B_k=c$, substituting into
the working set gives $(Bc+cB+B^2)/c \le Q$, which rearranges to

$$
\begin{aligned}
B^2+2Bc &\le cQ, \\
B &\le \sqrt{c^2+cQ}-c \\
&\approx \sqrt{cQ} \qquad (\text{large } Q).
\end{aligned}
$$

With $Q=512$ and $c=16$, this gives $B \le \sqrt{16^2+16\cdot512}-16 \approx 75.9$, and the largest
multiple of $16$ is $64$.

The line count at the L1 boundary is

$$
\begin{aligned}
L_{\text{tiled}}
&= \frac{MNK}{c}\left(\frac{1}{B_m}+\frac{1}{B_n}\right) + \frac{2MN}{c} \\
&= \frac{1024^3}{16}\left(\frac{1}{64}+\frac{1}{64}\right) + \frac{2\cdot 1024^2}{16} \\
&= \frac{2\cdot 1024^3}{16\cdot 64} + \frac{2\cdot 1024^2}{16} \\
&= 2{,}097{,}152 + 131{,}072 \\
&= 2{,}228{,}224 \text{ lines} = 136 \text{ MiB}.
\end{aligned}
$$

That is a $30.2\times$ reduction from the $4108$ MiB of the unblocked `i-k-j` loop and about a
$513\times$ reduction from the thrashing naive loop, at $15.1$ FLOPs/byte. The tile size came only
from capacity. A real kernel also has to consider associativity and the register tile inside the
microkernel.
