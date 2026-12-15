---
title: "Chapter 8: Binary Search Trees"
---
### Introduction

So far, we have looked at sorting using *arrays*, which are ordered and have a fixed size. While they support fast lookups and insertions (i.e., finding and assigning `A[i]` take $O(1)$ time), they have no other perks: insertions and deletions do not maintain any sorted-ness of the elements; it is difficult to add more elements or remove elements without dynamic resizing, and searching for an element is slow, taking $O(n)$ time.

In most contexts, we would want a data structure that supports these additional features and supports them *better*. In the next few chapters, we turn our attention to **binary search trees** and its variants, and see how they perform with respect to these requirements.

---
### What Is A Binary Search Tree (BST)?

First, let's establish some key definitions:

>[!abstract] Graphs
>A **graph** is a data structure consisting of **nodes** (also known as **vertices**, in a more abstract sense) and **edges**. In general, nodes are referred by their **key**, and can contain other data known as **values**; meanwhile, edges connect nodes (either between two nodes, or from a node to itself). Edges can be **undirected** (i.e., no distinction between going from node $A$ to node $B$ and going from node $B$ to node $A$), or **directed**.

>[!abstract] Binary trees
>A **tree** is a type of directed graph that satisfies the following conditions:
>- It must be **acyclic**
>- It must be **connected**
>
>The node which has no **parent** (i.e., not "pointed to" by any other node in the tree) is known as the **root** of the tree. A node which has no children is known as a **leaf**.
>
>A **binary tree** is a tree where each node has at most two **children** (i.e., each node "points to" at most two other nodes). We call these the **left** and **right subtrees** respectively.
>
>In pseudocode, we can represent a binary tree as an **abstract data structure (ADT)** with the following attributes:
>```
>BST:
>    key = NIL      // Holds the node's key
>    val = {}       // Holds other relevant values
>    left = NIL     // Points to the left subtree, e.g., x.left
>    right = NIL    // Points to the right subtree, e.g., x.right
>```

Now, we can define BSTs:

>[!abstract] Binary search trees
>A **binary search tree (BST)** is binary tree that also satisfies the **binary-search-tree property**, which says that for a particular node in the BST with key `x`:
>- If a node is in the left subtree `x.left`, then its key must be $\leq$ `x`
>- If a node is in the right subtree `x.right`, then its key must be $\geq$ `x`

For example, here's an example of a BST:

![[bst-1.png|419]]

However, this one is not a BST, since the key `12` is smaller than the key of the root (`15`), even though it is in the root's right subtree:

![[bst-2.png|414]]

There is one other important definition to cover:

>[!abstract] Height of a BST
>The **height** of a BST $T$, denoted $h(T)$, is length of the longest path from the root to a leaf. Formally, it is defined as follows:
>- If the BST is `NIL`, $h(T) = -1$.
>- Otherwise, $h(T) = \max\{h(T.left), \ h(T.right)\} + 1$.

In the first BST above, the node with key `11` has a height of $0$, while the root has a height of $2$. The height of a tree will become relevant when we study height-balanced trees in a later section.

---
### Operations on BSTs

Now that we have defined BSTs, we can take a look at the operations that BSTs support.

#### `Search`

For a start, we have the `Search` procedure on a target `key`, which returns the node with that key if it exists, and `NIL` otherwise:

```
1  Search(T, key):
2      if (T == NIL) or (key == T.key):
3          return T
4      else if key < T.key:
5          return Search(T.left, key)
6      else:
7          return Search(T.right, key)
```

Calling `Search(T, 11)` on the BST above with target `key = 11`:

![[bst-1.png|419]]

| `T.key` | `T.key` vs. `key` | Search in? |
| ------- | ----------------- | ---------- |
| `15`    | `key` $<$ `T.key` | `T.left`   |
| `7`     | `key` $>$ `T.key` | `T.right`  |
| `11`    | `key` $=$ `T.key` | (end)      |

If we called `Search(T, 12)` instead:

| `T.key`             | `T.key` vs. `key` | Search in? |
| ------------------- | ----------------- | ---------- |
| `15`                | `key` $<$ `T.key` | `T.left`   |
| `7`                 | `key` $>$ `T.key` | `T.right`  |
| `11`                | `key` $>$ `T.key` | `T.right`  |
| (`T` is `NIL`; end) |                   |            |
This means that `key` does not exist in the BST.

Let the height of `T` be $h$. Then, since each recursive call is on a child node with a height that is $1$ smaller, we get the almost-trivial recurrence:

$$T(h) = T(h - 1) + O(1) = O(h)$$

#### `Insert`

The `Insert` procedure inserts a new `key` with value `val` into the BST if `key` does not already exist:

```
1  Insert(T, key, val):
2      if T == NIL:
3          T = BST(key, val, NIL, NIL)
4      else if key == T.key:
5          return
6      else if key < T.key:
7          if T.left == NIL:
8              T.left = BST(key, val, NIL, NIL)
9          else:
10             Insert(T.left, key, val)
11     else:
12         if T.right == NIL:
13             T.right = BST(key, val, NIL, NIL)
14         else:
15             Insert(T.right, key, val)
```

The first two branches handle the special cases when `T` is empty (in which case we simply set `T` to be the new node itself) and when the `key` already exists in `T` (in which case we do nothing). Otherwise, if `key` $<$ `T.key` (and similarly for the case where `key` $>$ `T.key`), then the new node must belong in `T.left` to preserve the BST property. There are two cases:

- If `T.left` is empty, we set `T`'s left subtree to point to the new node directly.
- If `T.left` is non-empty, we recursively insert the new node into the left subtree.

Calling `Insert(T, 16, _)` on the BST above with target `key = 16` (with some irrelevant `val`):

![[bst-1.png|419]]

| `T.key` | `T.key` vs. `key` | Insert into?                                              |
| ------- | ----------------- | --------------------------------------------------------- |
| `15`    | `key` $>$ `T.key` | `T.right`                                                 |
| `20`    | `key` $<$ `T.key` | `T.left`                                                  |
| `17`    | `key` $<$ `T.key` | `T.left` is `NIL`, so set `T.left = BST(16, _, NIL, NIL)` |
The new BST looks like:

![[bst-insert.png|413]]

As with `Search`, each recursive call inserts into a node with a height that is $1$ smaller, so the running time of `Insert` is also $O(h)$.

#### `Delete`

However, deleting a node from a tree is much less straightforward—if we simply "remove" the node, what goes in its place? Furthermore, this replacement has to ensure that the BST property is maintained. For example, if we attempted to delete the node with key `15` in the BST above, we should replace it? If we simply took the left subtree's root, we can ensure that all the elements in the right subtree still have keys that are larger than the new root's, but then the maintenance of the BST property is not guaranteed in the now-disrupted left subtree.

![[bst-delete.png]]