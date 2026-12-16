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
>    parent = NIL   // Points to the parent; the root has parent = NIL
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

### `SearchMin`

This simple procedure simply returns the node with the smallest key:

```
1  SearchMin(T):
2      if T == NIL:
3          return NIL
4      else if T.left == NIL:
5          return T
6      else:
7          return SearchMin(T.left)
```

If `T` is empty, then there is nothing to be returned. If `T` has no left subtree, then there are no elements whose key is smaller than its own, so we return `T` itself. Otherwise, the smallest key must belong to a node in its left subtree, so we recursively call `SearchMin` on the left subtree.

Let the height of `T` be $h$. Then, since each recursive call is on a child node with a height that is $1$ smaller, we get the almost-trivial recurrence:

$$T(h) = T(h - 1) + O(1) = O(h)$$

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

A similar mechanism to `SearchMin` means that the running time of `Search` is $O(h)$ as well.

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
8              T.left = BST(key=key, val=val, parent=T)
9          else:
10             Insert(T.left, key, val)
11     else:
12         if T.right == NIL:
13             T.right = BST(key=key, val=val, parent=T)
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

Let's think a little more about the correct way to do this:

1. **Case 1: The node to be deleted has no children.** This is the easiest case—we simply "remove" it by setting its parent's child to `NIL`.

2. **Case 2: The node to be deleted has one child, `c`.** This is also an easy case—we set `c`'s parent to its own parent `p`, and set `p`'s child (be it left or right subtree) to point to `c`.

3. **Case 3: The node to be deleted has two children**. To preserve the BST property, we need to replace the node to be deleted with something whose key is larger than its own, but also smaller than the smallest value in the right subtree. In other words, we need to find its **successor** (i.e., the node whose key is immediately larger than the node's key in the BST).

Let's consider how to find the successor of a node which has two children (we shall consider the problem of finding the successor of any node in a later section). In particular, we know that its right subtree is non-empty, so its successor must be the node with the smallest key in the right subtree, which we can find with `s = SearchMin(d.right)`, where `d` is the node to be deleted. That's one problem solved!

Now, how do we perform the replacement? There are actually two cases here:

![[bst-delete-case-1.png]]

In case 3A, `s` is `d`'s immediate right subtree. Then, we can simply replace `d`'s right subtree with `s`'s right subtree, since all elements in `s.right` have keys larger than `s.key`, which is in turn larger than `d.key`, so this preserves the BST property.

![[bst-delete-case-2.png]]

In case 3B, `s` is somewhere in `d.right`'s left subtree. Then, we replace `d` with `s`. This also preserves the BST property in two places:

1. Between `s` and `d.right`: Since `s` was originally in `d.right`'s left subtree, `s.key` $<$ `d.right.key`, so after the replacement, setting `s.right = d.right` maintains the BST property.

2. Between `d.right` and `s.right`: Since `s.right` is a child of `s`, and `s` is in `d.right`'s left subtree, all elements in `s.right` have keys that are $\leq$ `d.right.key`, so setting `d.right.left = s.right` maintains the BST property.

Before that, let's define the `Transplant(u, v)` procedure to make things easier. This procedure changes `v`'s parent to be `u`'s parent.

![[transplant.png]]

```
1  Transplant(u, v):
2      if u.parent == NIL:
3          u = v
4      else if u == u.parent.left:
5          u.parent.left = v
6      else if u == u.parent.right:
7          u.parent.right = v
8
9      if v.parent != NIL:
10         v.parent = u.parent
```

Finally, we can complete the `Delete` procedure:

```
1  Delete(T, key):
2      d = Search(T, key)
3      
4      if d.left == NIL:                // Cases 1 & 2: No child or 1 child
5          Transplant(d, d.right)
6      
7      else if d.right == NIL:
8          Transplant(d, d.left)
9
10     else:                            // Case 3: 2 children
11         s = SearchMin(d.right)
12
13         if s.parent != d:
14             Transplant(s, s.right)   // Attach s.right to s's parent
15             s.right = d.right
16             s.right.parent = s
17
18         Transplant(d, s)             // Attach s's new tree to d's parent
19         s.left = d.left
20         s.left.parent = s
```

Line 11 finds the successor of `d`. If `s.parent` is not `d` itself (case 3B), we need to sort out the tree rooted at `d.right`: line 14 sets `s.right` to be `s`'s original parent; lines 15 and 16 handle the parent-child relationship between `s` and `d.right`. At this point, we have `s` and its newly arranged right subtree settled, so in both cases, line 18 sets `s`'s new parent to be `d`'s parent (thereby removing all access to `d`, i.e., "deleting" it), then lines 19 and 20 handle the parent-child relationship between `s` and `d.left`.

A simple analysis of `Transplant` shows that its running time $O(1)$, so the first two branches take $O(1)$ time. In the third branch, `SearchMin` takes $O(h)$ time, and lines 13 onwards take $O(1)$ once again. Therefore, the running time of `Delete` is $O(h)$.