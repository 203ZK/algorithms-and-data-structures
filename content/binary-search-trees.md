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

>[!info] Section outline
>This section is a little more complicated; this is the general flow:
>1. We try to derive the intuition for how to implement `Delete` properly.
>2. Some helper functions like `IsLeftChild` and `Connect` are implemented to help with writing `Delete`.
>3. We walk through each of the three cases to see how `Delete` works.
>4. Finally, we examine the `SearchMin` procedure to help us analyse the running time of `Delete`.

However, deleting a node from a tree is much less straightforward—if we simply "remove" the node, what goes in its place? Furthermore, this replacement has to ensure that the BST property is maintained. For example, if we attempted to delete the node with key `15` in the BST above, we should replace it? If we simply took the left subtree's root, we can ensure that all the elements in the right subtree still have keys that are larger than the new root's, but then the maintenance of the BST property is not guaranteed in the now-disrupted left subtree.

![[bst-delete.png]]

Let's think a little more about the correct way to do this:

1. **Case 1: The node to be deleted has no children.** This is the easiest case—we simply "remove" it by setting its parent's child to `NIL`.

2. **Case 2: The node to be deleted has one child, `c`.** This is also an easy case—we set `c`'s parent to its own parent `p`, and set `p`'s child (be it left or right subtree) to point to `c`.

3. **Case 3: The node to be deleted has two children**. To preserve the BST property, we need to replace the node to be deleted with something whose key is larger than its own, but also smaller than the remaining values in the right subtree. In other words, we need to find its **successor** (i.e., the node whose key is immediately larger than the node's key in the BST).

Let's consider how to find the successor of a node which has two children (we shall consider the problem of finding the successor of any node in a later section). In particular, we know that its right subtree is non-empty, so its successor must be the node with the smallest key in the right subtree, which we can find with `s = SearchMin(d.right)`, where `d` is the node to be deleted. That's one problem solved!

For convenience, we define the following helper functions:
- `IsLeftChild(T)`, which returns `true` if `T` is the left child of its parent, `false` if it's the right child, and `NIL` if `T` is `NIL` or has no parent
- `Connect(parent, child, isLeft)`, which connects the `parent` node and the `child` node as the left subtree if `isLeft` is `true`, and as the right subtree if `isLeft` is `false` (both directions)

```
1  IsLeftChild(T):
2      if T == NIL:
3          return NIL
4      else if T == T.parent.left:
5          return true
6      else:
7          return false

1  Connect(parent, child, isLeft):
2      child.parent = parent
3      if isLeft == true:
4          parent.left = child
5      else if isLeft == false:
6          parent.right = child
```

Let's take a closer look at the implementation of `Connect` so that things are clearer. Consider the following scenario, where bold circles represent parents and hollow circles represent children:

![[connect-1.png|468]]

After line 2 (`c` now sees that `p` is its parent, but `p` doesn't know that `c` is its right child yet):

![[connect-2.png|465]]

After lines 3 and 4 (assuming `isLeft` is `false`):

![[connect-3.png|467]]

Now, `p` also recognises that `c` is its right child.

Finally, we can complete the `Delete` procedure:

```
1  Delete(T):
2      if T.left == NIL and T.right == NIL:             // Case 1: No children
3          isLeft = IsLeftChild(T)
4          if isLeft == true:
5              T.parent.left = NIL
6          else if isLeft == false:
7              T.parent.right = NIL
8
9      else if T.left == NIL or T.right == NIL:         // Case 2: One child
10         tParent = T.parent
11         child = (T.right == NIL) ? T.left : T.right
12         Connect(tParent, child, IsLeftChild(T))
13
14     else:                                            // Case 3: Two children
15         succ = SearchMin(T.right)
16         Delete(succ)
17         Connect(T.parent, succ, IsLeftChild(T))
18         Connect(succ, T.left, true)
19         Connect(succ, T.right, false)
```

We shall use this example once again (except in case 3b where node `17` has a right child):

![[bst-1.png|419]]


**Case 1: Delete node with key `17`**

```
2      if T.left == NIL and T.right == NIL:
3          isLeft = IsLeftChild(T)
4          if isLeft == true:
5              T.parent.left = NIL
6          else if isLeft == false:
7              T.parent.right = NIL
```

Let `T` be the node with key `17`.
- On line 3, `isLeft` is `true`, since it is the left child of its parent (the node with key `20`, call `p`).
- Then, line 5 sets the left child of `p` to `NIL` (i.e., it no longer has a left child).
- Now, there is no longer a pointer from the main tree to `T`, and `T` has been deleted.

![[delete-case-1.png]]

---

**Case 2: Delete node with key `20`**

```
9      else if T.left == NIL or T.right == NIL:
10         tParent = T.parent
11         child = (T.right == NIL) ? T.left : T.right
12         Connect(tParent, child, IsLeftChild(T))
```

Let `T` be the node with key `20`.
- On line 10, `tParent` is the node with key `15`.
- On line 11, `child` is the node with key `17`, which is its left child (since `T.right` is `NIL`).
- On line 12, `IsLeftChild(T)` returns `false` since `T` is the right child of `tParent`.
- The call `Connect(tParent, child, false)` attaches `child` as the right child of `tParent`.
- Now, `tParent.right` points to `child` and `child.parent` points to `tParent`, so there is no longer a pointer from the main tree to `T`, and `T` has been deleted.

![[delete-case-2.png]]

---

**Case 3a (Successor has no children): Delete node with key `7`**

```
14     else:
15         succ = SearchMin(T.right)
16         Delete(succ)
17         Connect(T.parent, succ, IsLeftChild(T))
18         Connect(succ, T.left, true)
19         Connect(succ, T.right, false)
```

Let `T` be the node with key `7`.
- On line 15, `succ` is the node with key `11`.
- On line 16, we delete `succ`.
- On line 17, we set `succ` as `T`'s parent's right child, since `T` was the right child of `T.parent`.
- On lines 18 and 19, we set `T`'s left child (the node with key `6`) as `succ`'s left child, and set `T`'s right child (which is `NIL`, since we already deleted its right child `succ`) as `succ`'s right child.
- Now, `T`'s original parent no longer points to `T`, and `T` has been deleted.

![[delete-case-3a.png]]

**Case 3b (Successor has one child): Delete node with key `15`**

```
14     else:
15         succ = SearchMin(T.right)
16         Delete(succ)
17         Connect(T.parent, succ, IsLeftChild(T))
18         Connect(succ, T.left, true)
19         Connect(succ, T.right, false)
```

Let `T` be the node with key `15`.
- On line 15, `succ` is the node with key `17`.
- On line 16, we delete `succ`, which sets `20`'s left child to `18` thanks to case 1.
- On line 17, `T`'s parent was `NIL` since it was the root of the tree, so `Connect` with `IsLeftChild(T)` returning `NIL` makes this line do nothing.
- On lines 18 and 19, we set `T`'s left child (the node with key `7`) as `succ`'s left child, and set `T`'s right child (the node with key `20`) as `succ`'s right child.
- Now, `T` has nothing that points to it, and `T` has been deleted.


![[delete-case-3b.png]]

Looking at `SearchMin` again, something that you might have noticed is that in case 3, the successor found on line 15 never has two children:

```
1  SearchMin(T):
2      if T == NIL:
3          return NIL
4      else if T.left == NIL:
5          return T
6      else:
7          return SearchMin(T.left)
```

- Remember that in case 3, we look for the successor in `T.right`. Hence, any value found in this subtree has to have a key that is $\geq$ `T.key`.
- From `SearchMin`, if the successor `s` had two children, then in particular, it has a left child.
- Then, by line 7, we would be recursing in the `s.left`, which contradicts the fact that `SearchMin` returns `s` upon termination.
- Hence, `s` cannot have two children. More strictly, either it has no children (as in case 3a), or it has only one child which is a right child (as in case 3a; if its only child were a left child, the same proof by contradiction illustrates that this is not possible). 

So what's the running time of `Delete`? Clearly, `IsLeftChild` and `Connect` both take $O(1)$ time to set the pointers, and `SearchMin` takes $O(h)$ time. Hence, each of the first two cases takes $O(1)$ time, while the third case involves a `SearchMin` in $O(h)$ time followed by a constant number of operations (since we have seen that there are no further calls to `Delete` on `succ`). Thus, `Delete` has a running time of $O(h) + O(1) = O(h)$ as well. 

---
#### `Successor`

Let's turn our attention back to the problem of finding the successor of a node. 