---
layout: post
title: Finding Articulation Points and Biconnected Components
date: 2025-03-25T15:40:16-04:00
description: An application of using Depth First Search (DFS) to find articulation points and biconnected components of a graph
categories: notes
tags: [algorithm]
thumbnail: assets/img/posts/2025-03-25-DFS.jpg
toc:
  sidebar: left
---

The video below gives a high-level overview of how a single depth-first search can find all articulation points and biconnected components of an undirected graph. This post writes down the same idea in text.

<div class="row mt-3">
    <div class="col-sm mt-3 mt-md-0 d-flex justify-content-center">
        {%
            include video.liquid
            path="https://www.youtube.com/embed/nddmCmp1Bng"
            title="Using DFS to Find Articulation Points and Biconnected Components"
            class="img-fluid rounded z-depth-1"
        %}
    </div>
</div>

<hr style="border: 0; border-top: 2px solid currentColor; opacity: 0.35; margin: 2.5rem 0;" />

## Biconnected Graphs

Let's start with a connected graph. When is it **biconnected**?

The definition is simple: no matter which node we remove, the remaining graph stays connected.

{%
    include figure.liquid
    loading="eager"
    path="assets/img/posts/2025-03-25-DFS.jpg"
    caption="Left: a biconnected graph, where removing any vertex leaves the rest connected. Right: removing the highlighted articulation point splits the graph into two biconnected components."
    class="img-fluid rounded z-depth-1 d-block mx-auto"
    width="85%"
%}

Take the graph on the left. Remove any one node, and the rest of the graph still stays connected. So the left graph is biconnected.

The graph on the right is different. Pick the highlighted middle node and remove it. The upper triangle and the lower cycle are no longer connected. So the right graph is not biconnected.

That node is called an **articulation point**, or **cut vertex**. If we remove all articulation points, the remaining pieces are the **biconnected components**.

As you can tell, finding all biconnected components comes down to finding all articulation points.

## A Naive Solution

How would we find all articulation points without thinking too hard?

One direct way is to test every node one by one. For each node `v`:

1. Remove `v` from the graph.
2. Run a DFS or BFS from any remaining node.
3. If some other node is still unvisited, removing `v` disconnected the graph, so `v` is an articulation point.

Checking connectivity once takes $O(V + E)$ time. Running one check for every node means $V$ depth-first searches, which is $O(V(V + E))$ in total.

Can we do better?

Yes. In fact, we only need **one** depth-first search.

## One DFS Is Enough

Let's first see what a depth-first search actually produces.

<span id="dfs-path"></span>
Suppose we start DFS from node 1. We follow a path and keep exploring until node 3. From node 3, we take the path to node 4, and then to node 5.

_(Back to [the key question](#key-question).)_

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2025-03-25-DFS-exploring.jpg"
    caption="Following the DFS path from node 1 to node 2, node 3, node 4, and node 5. The right side shows the path built so far."
    class="img-fluid rounded z-depth-1"
%}

Now look at node 5. It has edges back to node 3 and node 1, and both of those nodes are still under exploration. Neither edge discovers a new node, so we do not recurse on them. We simply record them and stop here.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2025-03-25-DFS-back-edges.jpg"
    caption="At node 5, both edges point to nodes still under exploration. The two back edges to node 3 and node 1 are recorded, and DFS does not recurse on them."
    class="img-fluid rounded z-depth-1"
%}

At this point, node 5 and node 4 have nothing left to explore, so they can be marked as visited. Node 3 still has an unexplored path, so we come back to node 3. When node 3 is done, node 2 also finishes. Similarly, node 1 still has one path to explore, which is from node 1 to node 5. After that, node 1 is done, and the DFS ends.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2025-03-25-DFS-tree.jpg"
    caption="Running DFS from node 1. On the right is the DFS tree, with the back edges drawn in orange. The brown dashed arrows are only the reverse attempts back to node 5, which we do not need."
    class="img-fluid rounded z-depth-1"
%}

The tree on the right is called a **DFS tree**. The edges that discover a new node form the tree edges. The extra edges, the ones that point back to a proper ancestor still on the current DFS path, are called **back edges**. The brown dashed arrows in the screenshot are just the reverse attempts back to node 5, so we do not need to pay attention to them.

A graph can produce many different DFS trees depending on where we start and in which order we visit neighbors. However, any one DFS tree is enough to tell us whether there are articulation points.

## Reading Articulation Points from a DFS Tree

Here are two DFS trees. We do not even need to see the original graphs. We can already tell something about them.

For the left DFS tree, remove node 1. The remaining nodes 2, 3, 4, and 5 stay connected. We can check node 2, node 3, and so on in the same way: removing any single node leaves the rest connected. So the underlying graph of the left DFS tree is biconnected.

For the right DFS tree, remove node 3. Now there is no way for nodes 1 and 2 to connect to nodes 4 and 5. So the underlying graph of the right DFS tree is not biconnected.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2025-03-25-DFS-trees.jpg"
    caption="Two DFS trees with the same discovery order. The left underlying graph is biconnected. The right one is not, and node 3 is an articulation point."
    class="img-fluid rounded z-depth-1"
%}

But wait, checking every node still sounds like the naive solution. How can we see this directly from the DFS tree?

Let's write down the discovery order. The discovery order does not have to follow the node numbers; it depends on where we start and in which order we visit neighbors. In this particular DFS, we started from node 1 and followed [the path from node 1 to node 5 that we traced earlier in One DFS Is Enough](#dfs-path), so the nodes happen to be discovered in the order 1, 2, 3, 4, 5. Node 1 is the earliest discovered node, and node 5 is the latest discovered node.

<span id="key-question"></span>
The key question is:

> Can a node discovered later than the current node reach a node discovered earlier than the current node?

Think about a node `u` and one of its DFS children `v`. If the subtree of `v` can reach a proper ancestor of `u`, not `u` itself, through a back edge, then that subtree has a way around `u`. Remove `u`, and the subtree is still connected to the rest of the graph through that ancestor.

If the subtree of `v` cannot reach any proper ancestor of `u`, then every path from that subtree to the rest of the graph passes through `u`. Remove `u`, and the subtree is cut off. In that case, `u` is an articulation point.

Let's try this on the right DFS tree. Node 5 is the latest discovered node, so it is not an articulation point. It can reach node 3, and this finding is propagated to node 4. The subtree of node 4 can reach node 3, but nothing earlier than node 3. This finding is propagated to node 3.

Now compare node 3 and the earliest node its child subtree can reach. The child subtree of node 3 can only reach node 3 itself, not an ancestor above node 3. So removing node 3 separates that subtree from the rest of the graph. Node 3 is an articulation point.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2025-03-25-DFS-propagation.jpg"
    caption="Propagating the earliest reachable node upward on both DFS trees. On the right, the child subtree of node 3 can only reach node 3, so node 3 is an articulation point."
    class="img-fluid rounded z-depth-1"
%}

Each label reads `(low[child], articulation point?, low[u])`, where `u` is the node that the label belongs to.

To get a rough idea of `low[x]`, look at the left DFS tree in the figure. Take a node `x` together with all of its descendants in the DFS tree. Among all nodes that this subtree can reach through tree edges or back edges, `low[x]` is the discovery time of the earliest one. Discovery times start at 1, and in our example they happen to match the node numbers. In the left tree, node 5 has a back edge to node 3, so `low[5]` is the time when node 3 is discovered, i.e., `low[5] = 3`. Node 4 has a back edge to node 1, so `low[4]` is the time when node 1 is discovered, i.e., `low[4] = 1`. If a subtree has no back edge at all, it can only reach nodes inside itself, so the earliest reachable node is the subtree root itself and `low[x]` is just its own discovery time. We will define this formally in [Low-link Values](#low-link-values).

You can notice that in the left DFS tree, the same propagation values all lead back to node 1. No child subtree is cut off from an earlier ancestor, so the left tree has no articulation point.

In the right DFS tree, the label at node 3 is `3, Y, 1`. Its child subtree, i.e., nodes 4 and 5, can reach only node 3 itself, not any proper ancestor of node 3, so removing node 3 cuts that subtree off. Node 3 itself can still reach node 1, but that does not help its child subtree. This is why the label marks node 3 with `Y`.

## Low-link Values

This "earliest node reachable from a subtree" idea is captured by a **low-link value**. For each node `u` in the graph, we write `low[u]` for the low-link value of `u`. It is the earliest discovery time reachable from the subtree of `u`. It takes the minimum of:

- `disc[u]`, the discovery time of `u` itself,
- `low[v]` for every DFS child `v` of `u`,
- `disc[w]` for every back edge from `u` to a proper ancestor `w`.

Here `disc[u]` records when `u` is first discovered, with discovery times starting at 1. After a child `v` finishes, we update `low[u]` with `low[v]`. If we find a back edge from `u` to a proper ancestor `w`, we update `low[u]` with `disc[w]`.

Because DFS finishes children before parents, a back edge deep in the tree propagates upward to every ancestor that can use it.

Now the articulation point rule is just a comparison. For a non-root node `u` with a DFS child `v`:

- If `low[v] >= disc[u]`, then `u` is an articulation point.
- If `low[v] < disc[u]`, then the subtree of `v` can reach a proper ancestor of `u`, so `u` is not an articulation point.

Note that for the equality case, if `low[v] == disc[u]`, the subtree of `v` can reach `u` itself, but it cannot get past `u`. Once `u` is removed, that path is gone too, so `u` is still an articulation point.

## The Root Is Special

The root has no ancestor, so the low-link rule does not work the same way for it.

To check whether the root is an articulation point, we just count the number of branches it has in the DFS tree, ignoring back edges. If the number of branches is larger than one, the root is an articulation point. Otherwise, it is not.

In the left DFS tree, the root has only one branch, so it is not an articulation point. Removing it leaves one connected subtree.

But what if we chose node 3 as the starting point instead? The DFS tree could look like the right one. Now node 3 is the root, and it has more than one branch. Removing node 3 separates those branches, so node 3 is an articulation point.

{%
    include figure.liquid
    loading="lazy"
    path="assets/img/posts/2025-03-25-DFS-root.jpg"
    caption="An alternative DFS tree rooted at node 3. The root has two branches, so it is an articulation point."
    class="img-fluid rounded z-depth-1"
%}

## Pseudocode

The following pseudocode finds all articulation points. It assumes an undirected simple graph and one connected component. For a disconnected graph, wrap the DFS call in a loop over all nodes.

```python
time = 1
disc = [None] * n  # None means unvisited
low = [0] * n
parent = [None] * n  # None means no parent (root)
articulation = set()


def dfs(u):
    global time
    disc[u] = low[u] = time
    time += 1
    children = 0

    for v in adj[u]:
        if disc[v] is None:
            parent[v] = u
            children += 1
            dfs(v)
            low[u] = min(low[u], low[v])

            if parent[u] is not None and low[v] >= disc[u]:
                articulation.add(u)

        # back edge to an ancestor; both nodes already have disc values
        elif v != parent[u] and disc[v] < disc[u]:
            low[u] = min(low[u], disc[v])

    if parent[u] is None and children > 1:
        articulation.add(u)
```

In the pseudocode, `None` in `disc` means the node has not been visited yet. When the `elif` branch runs, both `disc[u]` and `disc[v]` are already set, because the `if` branch handles the case where `v` has not been discovered yet. The `disc[v] < disc[u]` check then processes each back edge only once, from the descendant toward the ancestor. The `v != parent[u]` check avoids treating the parent edge as a back edge. The root is checked after the loop because it is an articulation point when it has more than one DFS child.

## Finding the Biconnected Components

Now we have all articulation points. How do we collect the biconnected components during the same DFS?

Keep an edge stack. Whenever DFS traverses a tree edge `(u, v)`, push it onto the stack. Whenever DFS finds a back edge `(u, w)`, push that edge as well.

When a DFS child `v` of `u` finishes and `low[v] >= disc[u]`, edge `(u, v)` marks the bottom of one biconnected component. Pop edges from the stack until `(u, v)` has been popped. Those edges, together with `(u, v)`, form one biconnected component.

Why does this work? The condition `low[v] >= disc[u]` is exactly the moment when `u` separates the subtree of `v` from the rest of the graph. All the edges pushed since `(u, v)` belong to that same component.

For a root with several children, each child subtree produces a separate component. An isolated vertex is a special case and forms a component by itself.

The following pseudocode uses the same DFS and adds an edge stack to collect the components.

```python
time = 1
disc = [None] * n  # None means unvisited
low = [0] * n
parent = [None] * n  # None means no parent (root)
edge_stack = []
components = []


def dfs(u):
    global time
    disc[u] = low[u] = time
    time += 1

    for v in adj[u]:
        if disc[v] is None:
            parent[v] = u
            edge_stack.append((u, v))
            dfs(v)
            low[u] = min(low[u], low[v])

            if low[v] >= disc[u]:
                component = []
                while True:
                    edge = edge_stack.pop()
                    component.append(edge)
                    if edge == (u, v):
                        break
                components.append(component)

        # back edge to an ancestor; both nodes already have disc values
        elif v != parent[u] and disc[v] < disc[u]:
            low[u] = min(low[u], disc[v])
            edge_stack.append((u, v))
```

## Complexity

We run one DFS and examine every edge a constant number of times. Each edge is pushed onto and popped from the edge stack at most once. The running time is $O(V + E)$, where $V$ is the number of vertices and $E$ is the number of edges. The arrays and the edge stack use $O(V + E)$ memory.

That replaces the $O(V(V + E))$ work of the naive solution with a single linear-time pass.
